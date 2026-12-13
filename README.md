# SPI Slave + RAM – Verilog

SPI slave interface (FSM-based) connected to a single-port RAM through a wrapper, written in Verilog.

## Structure
- `spi.v` – SPI slave
- `ram.v` – single-port RAM
- `spi_wrapper.v` – top-level wrapper connecting SPI and RAM
- `testbench.v` – testbench
