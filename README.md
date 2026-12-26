# Digital-Controller-using-Verilog
Digital Controller (Simulated) 🔌

Project Overview:-

This project is focused on the design and simulation of a simple digital controller using Verilog HDL.

The controller takes digital inputs, processes them according to predefined logical conditions, and generates an output. The project demonstrates basic digital logic design, Verilog coding, and functional verification through simulation.

Objectives:-

- Understand and specify digital controller logic.
- Develop a truth table based on the required conditions.
- Implement the logic using Verilog HDL.
- Create a testbench for functional verification.
- Validate the output through simulation.
- Document simulation results and timing behaviour.

Logic Specification:-

Inputs and output:

Signal| Description
"clk"| Clock input
"reset"| Active-high reset
"enable"| Enables the controller
"input_a"| First data input
"input_b"| Second data input
"output_y"| Controller output


The output logic is:-

"Y = ~reset & enable & input_a & input_b"

The output becomes HIGH when:

- Reset is LOW.
- Enable is HIGH.
- Input A is HIGH.
- Input B is HIGH.

Otherwise, the output remains LOW.

Note: The controller uses synchronous, active-high reset. The output updates on the positive edge of the clock.

Truth Table:-

Reset| Enable| A| B| Expected Output
0| 0| 0| 0| 0
0| 0| 0| 1| 0
0| 0| 1| 0| 0
0| 0| 1| 1| 0
0| 1| 0| 0| 0
0| 1| 0| 1| 0
0| 1| 1| 0| 0
0| 1| 1| 1| 1
1| 0| 0| 0| 0
1| 0| 0| 1| 0
1| 0| 1| 0| 0
1| 0| 1| 1| 0
1| 1| 0| 0| 0
1| 1| 0| 1| 0
1| 1| 1| 0| 0
1| 1| 1| 1| 0

Tools & Technologies:-

- Hardware Description Language: Verilog HDL
- Simulation: Icarus Verilog
- Waveform Analysis: GTKWave

Project Structure:-

Digital-Controller-Project/
│
├── README.md
│
├── design/
│   └── controller.v
│
├── testbench/
│   └── testbench.v
│
├── documentation/
│   ├── truth_table.png
│   ├── logic_specification.md
│   └── timing_analysis.md
│
└── simulation/
    └── waveform.png

Verification & Validation:-

The design is verified using a Verilog testbench.

The testbench checks different input combinations, including:

1. Normal operating condition.
2. Reset condition.
3. Enable disabled condition.
4. Different combinations of input signals.

The simulated output is compared with the expected output obtained from the truth table.

Validation criteria:-

- PASS: Actual output matches expected output.
- FAIL: Actual output differs from expected output.

Simulation screenshots and waveform evidence will be documented here.

Timing Analysis:-

The controller uses a positive-edge-triggered clock.

The output is updated at the rising edge of the clock according to the input conditions and reset signal.

Detailed simulation timing observations will be added after verification.


Learning Outcomes:-

Through this project, I aim to develop practical knowledge of:

- Digital logic design.
- Verilog HDL programming.
- Synchronous digital circuits.
- Testbench development.
- Functional verification.
- Simulation and waveform analysis 