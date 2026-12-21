# Introduction #
This laboratory book follows one processor from its description to its use. It is written for students of computer architecture and digital design who want to understand a processor not only on paper, but by building one, running real software on it and measuring what happens inside.

Part A starts from a single parametrized description in Chisel that generates nine RISC-V processors: the RV32I, RV32IM and RV32IMF instruction sets, each with a 1-, 2- or 5-stage pipeline. You simulate them, check them instruction by instruction against a reference model, synthesize them for the Lattice ECP5 FPGA of the iCESugar-Pro board, and compare what each design choice costs in logic and gains in speed.

Part B takes the most capable of the nine, the 5-stage RV32IMF, and turns it into a real microcontroller running MicroPython from the board’s SDRAM. Lab by lab it grows: temperature, humidity and air-quality sensors, a colour LCD and an HDMI screen, an encrypted LoRa radio link with acknowledgements, Wi-Fi through an ESP32-C3, network time, MQTT and a cloud channel, and finally an IoT gateway that relays radio packets to the Internet. 

The last two labs return to the pipeline: hardware performance counters show where the cycles of Python code go, and a matrix multiplication compares Python with C on the same core.
What makes it different
One thread from start to finish. The pipeline you design in Part A is the one that runs every application in Part B, and whose stalls and flushes you measure at the end.
Everything is open. The RISC-V instruction set, the Chisel source, the simulators and the whole FPGA flow, from Yosys and nextpnr to the bitstream, are open source. No step is a black box.
Real hardware, low cost. One small FPGA board, a few sensor and radio modules and an ESP32-C3 are all you need.
Measured, not assumed. Each lab ends with measurements and questions that link what you observe to how the hardware works.

How the book is organised
An introduction sets out the learning outcomes, the prerequisites, the tools and the project files. Each of the fifteen labs, A0 to A4 and B0 to B9, then follows the same structure: the goal and the duration, the hardware and its wiring, the background you need, step-by-step instructions on the board, the measurements to record, exercises, and the questions for the report. The labs come with reference projects, so you can always compare your work with a version that runs.

Who it is for
The book suits a one- or two-semester laboratory course at bachelor or master level, and readers who want to learn on their own. You should know the basics of digital design, a little Scala and enough Python to read a short program; the RISC-V instruction set, Chisel, MicroPython and the FPGA tools are introduced as they are needed.

# On Amazon #

<img src="images/From.Gates.to.Gateway.png" width="600">
