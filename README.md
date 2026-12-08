# Packet Encoder (FSM-based) using Verilog HDL

FSM-based packet encoder in Verilog HDL that buffers a payload and outputs a structured packet (destination address, payload size, payload bytes, CRC-8), verified by waveform simulation in Xilinx Vivado.

## Overview
This project implements a packet encoder in Verilog HDL. It accepts a destination address, a payload size and the payload data bytes, stores the payload in an internal memory, calculates a CRC-8 checksum, and then transmits the complete packet one byte at a time on `packet_out` with `packet_valid` asserted.

## Packet Format
| Order | Field | Size |
|---|---|---|
| 1 | Destination address | 1 byte |
| 2 | Payload size | 1 byte |
| 3 | Payload data | `payload_size` bytes |
| 4 | CRC-8 | 1 byte |

**CRC-8:** polynomial x^8 + x^2 + x + 1 (0x07), initial value 0x00, calculated over the destination address, payload size and all payload bytes.

## Ports
| Port | Direction | Description |
|---|---|---|
| `clk` | input | Clock |
| `rst_n` | input | Active-low synchronous reset |
| `ip_valid` | input | Input valid, high while the header and payload are being supplied |
| `payload_data_in[7:0]` | input | Payload data byte |
| `destination_addr[7:0]` | input | Destination address |
| `payload_size[7:0]` | input | Number of payload bytes |
| `packet_valid` | output | High while a packet byte is being output |
| `packet_out[7:0]` | output | Encoded packet byte stream |

A parameter `payload_max_size` (default 256) sets the size of the internal payload memory.

## FSM States
| State | Function |
|---|---|
| `header` | Waits for `ip_valid`; captures the destination address and payload size and starts the CRC |
| `payload` | Stores each payload byte in memory and updates the CRC until all bytes are received |
| `out_addr` | Outputs the destination address |
| `out_size` | Outputs the payload size |
| `out_payload` | Outputs the stored payload bytes one by one |
| `out_crc` | Outputs the CRC byte and returns to `header` |

## Repository Structure
```
PACKET_ENCODER_RTL_DESIGN/
├── RTL_CODE/                      # Packet encoder design
├── TEST_BECH/                     # Testbench
├── PACKET_ENCODER_WAVE FORM.png   # Simulation waveform
└── README.md
```

## Verification
The testbench applies reset, then sends destination address `8'hbb`, payload size `8'h0a` (10 bytes) and the payload `11, 22, 33, 44, 55, 66, 77, 88, 99, aa`.

**Result:** After the payload is received, `packet_valid` goes high and `packet_out` shows the packet in this order: `bb` (address), `0a` (size), `11 22 33 44 55 66 77 88 99 aa` (payload) and `05` (CRC-8). The CRC value `05` matches the CRC-8 calculated independently for these bytes.

![Packet Encoder Waveform](PACKET_ENCODER_WAVE%20FORM.png)

## Tools
- Verilog HDL
- Xilinx Vivado (simulation)

## Future Improvements
- Add a self-checking testbench that compares the output with expected bytes
- Test multiple packets back to back and different payload sizes
- Add a ready/backpressure interface
- Add a packet-start/packet-end marker signal

## Author
**Doradla Venkata Kedaar Kumar**
B.Tech in Electronics and Communication Engineering
RTL Design and Verification
[LinkedIn](https://www.linkedin.com/in/doradla-venkata-kedaar-kumar)
