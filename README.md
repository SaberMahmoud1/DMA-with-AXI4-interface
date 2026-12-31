# 32-Channel DMA Controller with an AXI4 Master Interface

A DMA controller that moves data between two memory regions without CPU involvement. A CPU programs up to 32 channels through an AXI4 slave port; the controller then issues the transfers itself over an AXI4 master port, sharing the bus between active channels by priority.

Written in SystemVerilog, 29 files, about 5,700 lines. Built during my digital design internship at Si-Vision (July to October 2024).

## What it does

- **32 independent channels**, each with its own source address, destination address, transfer count and priority.
- **Control plane:** an AXI4 slave interface writes into a register file. The CPU sets a bitmask of active channels, then programs each channel's four registers.
- **Data plane:** an AXI4 master interface with separate read and write channel FSMs, a 256-deep FIFO between them, and response-error capture.
- **Arbitration:** each frame of 256 beats is divided between the active channels in proportion to their priority, and each channel's share becomes one or more AXI bursts.
- **Interrupts:** the controller raises an interrupt when a channel completes and one when the whole programmed set is done.

Everything is parameterised at the top: address and data width, channel count, frame size, FIFO depth, register-file geometry.

## Block diagram

```mermaid
graph TD
    TB[tb_top_wrapper] --> TOP[top_wrapper]

    TOP --> RF[register_file<br/>512 x 32, 1 write port, 3 read ports]
    TOP --> ASC[AXI_slave_controller]
    TOP --> MF[main_FSM]
    TOP --> ARB[arbiter]
    TOP --> FIFO[FIFO<br/>depth 256]
    TOP --> MUX[mux / demux]
    TOP --> AMC[AXI_master_controller]

    ASC --> SWF[slave_controller_write_fsm]
    ASC --> SRF[slave_controller_read_fsm]
    SWF --> AG1[address_generator]
    SWF --> AW[AlignedWrite]
    SRF --> AG2[address_generator]

    MF --> CCF[ch_CFG_FSM]
    MF --> CHF[channel_FSM]
    MF --> CUF[control_unit_FSM]
    MF --> M2M[MUX2to1 / DMUX1to2<br/>register-file port steering]
    CCF --> WRC[wr_ch_CFG]
    CCF --> RDC[rd_ch_CFG_FSM]
    CHF --> RCH[readChannel_FSM]
    CHF --> WCH[writeChannel_FSM]

    ARB --> CBB[calculate_beats_and_bursts<br/>one for read, one for write]
    ARB --> CHC[channel_controller<br/>one for read, one for write]

    AMC --> AXI[(AXI4 master: AW / W / B / AR / R)]
    ASC --> SX[(AXI4 slave: AW / W / B / AR / R)]
```

## Register map

The AXI slave port addresses 32-bit registers, so the byte address is four times the register index.

| Register | Contents |
| --- | --- |
| 0 | Active-channel bitmask. Bit *n* enables channel *n*, channels 0 to 31. |
| 5 + 4·(n−1) + 0 | Channel *n* configuration word. The channel's arbitration priority is in bits [2:0]. |
| 5 + 4·(n−1) + 1 | Channel *n* transaction count, in beats. |
| 5 + 4·(n−1) + 2 | Channel *n* source address. |
| 5 + 4·(n−1) + 3 | Channel *n* destination address. |

Channel 0 starts at register 5, channel 1 at 9, and so on, so channel 7 sits at register 29 (byte address 116). The testbench writes exactly this layout.

## Which part of AXI4 it implements

- **Write channel:** AW, W and B, with `awid`, `awaddr`, `awlen`, `awsize`, `awburst`, `awlock`, `awcache`, `awprot`, `awqos`, `awuser`, then `wdata`, `wstrb`, `wlast`, and `bresp`.
- **Read channel:** AR and R, with the same address-side attributes plus `rdata`, `rresp` and `rlast`.
- **Burst types:** INCR and FIXED. WRAP is not implemented.
- **Burst length:** up to 256 beats per burst, the AXI4 maximum, because `awlen` and `arlen` are 8 bits.
- **Responses:** `bresp[1]` and `rresp[1]` are captured into `write_resp_error` and `read_resp_error` inside the master controller.
- **Not implemented:** exclusive access, atomics, cache maintenance, and more than one outstanding ID (the thread-ID width is 1).

## How bursts and beats are decided

`calculate_beats_and_bursts` runs once per active channel at the start of each frame:

```
total_priority = sum of the priorities of the active channels
base_beats     = C_FRAME_SIZE / total_priority
beats[ch]      = min(base_beats * priority[ch], 256)
bursts[ch]     = transaction_size[ch] / beats[ch]
last_burst_beats[ch] = transaction_size[ch] - bursts[ch] * beats[ch]
```

With the default `C_FRAME_SIZE` of 256, a frame is divided so that a channel with twice the priority gets twice the beats, and the 256-beat cap keeps every burst inside the AXI4 limit. The arbiter instantiates this block twice, once for the read side and once for the write side, and pairs each with its own `channel_controller`.

## The FSMs

**AXI master controller** (`AXI_M_C.sv`) drives the protocol:

- Read: `RIDLE` → `READ_ADDR` → `READ_DATA` → `RWAIT_ACK`
- Write: `WIDLE` → `WRITE_ADDR` → `WRITE_DATA` → `WRITE_DATAA` → `WWAIT_RESP`

**main_FSM** reads the active-channel mask from register 0, then walks the channels. For each one it reads the configuration through `ch_CFG_FSM`, hands `src_addr`, `dst_addr`, burst type, burst size and beat count to the master controller, pulses `start_read` or `start_write`, and waits for `read_transaction_completed` or `write_transaction_completed`. It raises `CPU_interrupt_ch_done` per channel and `CPU_interrupt_end` when the set is finished.

**ch_CFG_FSM** fetches one channel's four registers through `rd_ch_CFG_FSM` and `wr_ch_CFG`, extracts the priority from bits [2:0] and converts the transfer size into beats.

**channel_FSM** holds `readChannel_FSM` and `writeChannel_FSM`, which count the beats of the burst in flight and signal channel completion.

**control_unit_FSM** selects which internal path owns the register-file read ports on a given cycle, through `muxSel1` and `muxSel2`, so the arbitration path and the channel path can share the two read ports without a stall.

## What the testbench does

`SystemBlocks/TestBench/tb_Wrapper.sv` is a directed bring-up test, not a self-checking one:

1. Writes register 0 with `0b1000_0110`, activating channels 1, 2 and 7.
2. Programs channel 1 and channel 2 in a single 8-beat burst starting at byte address 20 (registers 5 to 12), and channel 7 in a 4-beat burst at byte address 116 (register 29). Priorities 1, 2 and 3, transfer count 1200 beats, source and destination addresses `0xDEADDEAD`, `0xBEEFBEEF` and `0xDEADBEEF`.
3. Holds the slave-side handshake lines (`m_axi_awready`, `wready`, `arready`, `bvalid`, `rvalid`) high so the master never stalls, and drives `m_axi_rdata` with `$random` continuously, so the read path returns changing data.
4. Pulses `CPU_interrupt_start` to release the controller.
5. After 9000 time units, reads channels 1 and 2 back through the AXI slave read port to inspect the register file.

It defines a `AXITransaction` class with constrained-random fields (`awsize` fixed to 4 bytes, `wstrb` full, burst INCR or FIXED) and a `send_write` task, though the main sequence above is hand-written rather than randomised. A second half covering a FIFO-full case and further channel sequences is present but commented out.

**There are no assertions and no scoreboard.** Correctness was judged from the waveform: `wave.do` sets up the signals to watch in Questa.

## How to run it

Questa or ModelSim, from the repository root:

```tcl
vlib work
vlog -sv SystemBlocks/*/*.sv
vsim -voptargs=+acc work.tb_top_wrapper
do SystemBlocks/TestBench/wave.do
run -all
```

All 29 source files live exactly one directory below `SystemBlocks`, so `SystemBlocks/*/*.sv` compiles the whole design. There are no packages, so compilation order does not matter.

## Evidence and limitations

- 29 SystemVerilog files, about 5,700 lines, plus a 737-line testbench.
- The design is parameterised to 32 channels, 32-bit addresses and data, 256-beat frames and a 256-deep FIFO.
- What is proven today: the write and read paths bring up and transfer under a permissive slave model, and the register file reads back what was programmed. That is a bring-up result, not a verified one.
- What is missing, and what I would add next: a self-checking testbench with a memory model that holds data and compares it on read-back, assertions on the AXI handshake rules, and functional coverage of the register map and the arbitration cases.

## My part in this project

I wrote the AXI4 master controller (`SystemBlocks/AXI_Master_Controller/AXI_M_C.sv`), the priority-weighted arbiter (`SystemBlocks/Arbiter/`), the FIFO (`SystemBlocks/FIFOs/FIFO.sv`), and the small helper modules used inside them, such as the counters, the shift registers and the mux/demux blocks.

The rest of the subsystem, the AXI slave controller with its address and data generators, the register file and the main FSM chain, was built with the rest of my internship team. The repository is the subsystem as a whole.

## Repository layout

```
SystemBlocks/
├── AXI_Master_Controller/AXI_M_C.sv
├── AXI_Slave_Controller/
│   ├── AXI_slave_controller.sv
│   ├── AXI_slave_controller_read_fsm.sv
│   ├── AXI_slave_controller_write_fsm.sv
│   ├── address_generator.sv
│   └── data_generator.sv        (module AlignedWrite)
├── Arbiter/
│   ├── AXI_arbiter.sv           (module arbiter)
│   ├── arbiter_calculate_beats_and_bursts.sv
│   └── arbiter_channel_controller.sv
├── FIFOs/FIFO.sv
├── Main_FSM/
│   ├── main_FSM.sv
│   ├── ch_CFG_FSM.sv
│   ├── channel_fsm.sv           (module channel_FSM)
│   ├── read_channel_fsm.sv
│   ├── write_channel_fsm.sv
│   ├── rd_ch_CFG.sv             (module rd_ch_CFG_FSM)
│   ├── wr_ch_CFG.sv
│   ├── control_unit_FSM.sv
│   ├── counter.sv
│   ├── priority_encoder.sv
│   ├── MUX.sv                   (module MUX2to1)
│   ├── DMUX.sv                  (module DMUX1to2)
│   └── arbitration_FSM.sv       (not instantiated - superseded by rd_ch_CFG_FSM)
├── Register_File/register_file.sv
├── Wrapper/Wrapper.sv           (module top_wrapper)
├── mux/                         (mux.sv, muxs.sv)
├── demux/demux.sv
└── TestBench/
    ├── tb_Wrapper.sv            (module tb_top_wrapper)
    └── wave.do
```

`arbitration_FSM.sv` is in the tree but is not instantiated anywhere in the design; `rd_ch_CFG_FSM` carries the same priority-encoder and counter logic and is the version in use.
