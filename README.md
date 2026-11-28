# RISC-V CPU

A SystemVerilog RISC-V (RV32I) system built around a 5-stage in-order 32-bit pipeline. The repo includes the processor core, local instruction and data memories, a small L1 data cache, UART memory-mapped I/O, and a UART boot loader.

## Core design

The pipeline is Fetch -> Decode -> Execute -> Memory -> Writeback.

`riscv_core` is the CPU plus its instruction and data-memory interfaces. `riscv_soc` wraps that core with on-chip BRAM, the data cache, and UART support.

The register file has two combinational read ports, a synchronous write port, x0 fixed at zero, and same-cycle write-through behavior. Data dependencies are handled conservatively (the hazard unit stalls fetch and decode for an immediate RAW dependency and inserts a bubble, while cache backpressure freezes the pipeline).

Branches resolve in execute. The default predictor is a 64-entry direct-mapped BTB with stored tags and targets. Conditional branches use two-bit saturating counters, while a learned jump is predicted taken. On a wrong prediction, fetch is redirected and the younger pipeline work is flushed.

## Instruction support

The decoder recognizes these instruction groups:

- Register ALU: `ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND`
- Immediate ALU: `ADDI`, `SLTI`, `SLTIU`, `XORI`, `ORI`, `ANDI`, `SLLI`, `SRLI`, `SRAI`
- Loads and stores: `LB`, `LH`, `LW`, `LBU`, `LHU`, `SB`, `SH`, `SW`
- Control flow: `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `JAL`, `JALR`
- Upper immediates: `LUI`, `AUIPC`

Illegal encodings are carried through the pipeline without register or memory side effects. System and CSR instructions, `FENCE`, multiply/divide, compressed instructions, and interrupt handling are not implemented (yet).

## Memory and cache

Instruction memory is a synchronous BRAM. It can be initialized from a hex file with `$readmemh`, and it also has a write port used by the UART loader.

The default data path is a local BRAM behind a direct-mapped, write-back, write-allocate L1 cache. The default cache has 64 lines with 4 words per line, for 1 KiB of data. A dirty line is written back before a conflicting line is refilled. The cache also has an uncached request path, although the current SoC I implemented ties that option low.

The default memory map is:

| Address | Device | Notes |
| --- | --- | --- |
| `0x0000_0000` to `0x0000_3FFF` | Data RAM | Default 4096-word, 16 KiB RAM. The range follows `DMEM_DEPTH`. |
| `0x8000_0000` | UART TX | Store the low byte to transmit it. |
| `0x8000_0004` | UART RX | Read the low byte. A read clears the receive-pending flag. |
| `0x8000_0008` | UART status | Bit 0 is TX-ready. Bit 1 is RX-pending. |

UART accesses bypass the cache. The core uses byte enables for byte and halfword stores, and writeback handles load extraction and sign or zero extension.

## UART program loader

`riscv_soc` starts with the CPU held in reset by the loader. This lets a host fill instruction memory before execution begins. `WRITE_IMEM` is only accepted while the CPU is halted, and the address must be word-aligned and inside instruction memory.

The UART uses 8N1 framing. The default clock and baud-rate parameters are 100 MHz and 115200 baud (though post-synthesis and post-PnR, the design can run ~115 MHz).

Request packets are sent as:

```
A5 | command | address (4 bytes, MSB first) | data (4 bytes, MSB first) | crc8
```

Responses are sent as:

```
5A | status | command | address (4 bytes, MSB first) | data (4 bytes, MSB first) | crc8
```

Multi-byte fields are big-endian. The CRC is CRC-8 with polynomial `0x07`, starting from zero and including the sync byte.

| Command | Value | Meaning |
| --- | --- | --- |
| `WRITE_IMEM` | `0x01` | Write one 32-bit instruction word. |
| `RUN` | `0x02` | Release the CPU from reset. |
| `HALT` | `0x03` | Hold the CPU in reset. |
| `PING` | `0x04` | Return a protocol response without changing the run state. |

There is no host-side uploader in the repo yet, so a loader script would need to generate these packets and wait for the response after each request.

## Testing

The `sim/` directory has standalone SystemVerilog testbenches for the ALU, register file, fetch, decode, execute, memory, writeback, hazard unit, branch predictor, L1 cache, and the integrated core. The core bench builds short programs to check ALU operations, load/store behavior, dependency stalls, branches, jumps, illegal instructions, cache backpressure, and randomized R-type cases.

I did not share my Makefile and Tcl scripts as it is built around my specific workflow but you can bring this RTL into your workflow and do with it as you please! If you use Icarus Verilog for instance, a direct core test can be built with:

```sh
mkdir -p build
iverilog -g2012 -s riscv_core_TB -o build/core_tb \
  rtl/pkg/common_pkg.sv \
  rtl/core/*.sv \
  rtl/soc/riscv_core.sv \
  sim/riscv_core_TB.sv
vvp build/core_tb
```

## Layout

```
rtl/core/   Pipeline stages, ALU, register file, hazards, and prediction
rtl/mem/    Instruction memory, data memory, address decoder, and L1 cache
rtl/pkg/    Shared RISC-V and UART types and constants
rtl/soc/    Core and full SoC top levels
rtl/uart/   UART PHY, packet protocol, loader, and MMIO block
sim/        Unit and integrated testbenches
```


