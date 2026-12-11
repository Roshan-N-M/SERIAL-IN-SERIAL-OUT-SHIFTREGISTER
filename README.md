# SERIAL-IN-SERIAL-OUT-SHIFTREGISTER

**AIM:**

To implement  SISO Shift Register using verilog and validating their functionality using their functional tables

**SOFTWARE REQUIRED:**

Quartus prime

**THEORY**

**SISO shift Register**

A Serial-In Serial-Out shift register is a sequential logic circuit that allows data to be shifted in and out one bit at a time in a serial manner. It consists of a cascade of flip-flops connected in series, forming a chain. The input data is applied to the first flip-flop in the chain, and as the clock pulses, the data propagates through the flip-flops, ultimately appearing at the output.

The logic circuit provided below demonstrates a serial-in serial-out (SISO) shift register. It comprises four D flip-flops that are interconnected in a sequential manner. These flip-flops operate synchronously with one another, as they all receive the same clock signal.

![image](https://github.com/naavaneetha/SERIAL-IN-SERIAL-OUT-SHIFTREGISTER/assets/154305477/e81c4072-37f9-46c6-8145-566764b74c3a)

Figure 01 4 Bit SISO Register

The synchronous nature of the flip-flops ensures that the shifting of data occurs in a coordinated manner. When the clock signal rises, the input data is sampled and stored in the first flip-flop. On subsequent clock pulses, the stored data propagates through the flip-flops, moving from one flip-flop to the next.
Each D flip-flop in the circuit has a Data (D) input, a Clock (CLK) input, and an output (Q). The D input represents the data to be loaded into the flip-flop, while the CLK input is connected to the common clock signal. The output (Q) of each flip-flop is connected to the D input of the next flip-flop, forming a cascade.

**Procedure**

1.Create a new project in Quartus Prime.

2.Enter the 4-bit Ripple Counter Verilog code.

3.Save the Verilog file.

4.Compile the program. 5.Check and correct any compilation errors.

6.Generate the RTL schematic. 7.Perform the functional simulation.

8.Apply clock and reset inputs.

9.Observe the counter outputs Q0, Q1, Q2, and Q3.

10.Verify the output sequence with the functional table.

**PROGRAM**

/* Program for flipflops and verify its truth table in quartus using Verilog programming.

Developed by:NAVEEN M RegisterNumber:212225230197

*/
```
module exp12(q, clk, reset);

output [3:0] q;
input clk, reset;

T_FF tff0(q[0], clk, reset);
T_FF tff1(q[1], q[0], reset);
T_FF tff2(q[2], q[1], reset);
T_FF tff3(q[3], q[2], reset);

endmodule


module T_FF(q, clk, reset);

output q;
input clk, reset;

wire d;

D_FF dff0(q, d, clk, reset);

not n1(d, q);

endmodule


module D_FF(q, d, clk, reset);

output q;
input d, clk, reset;

reg q;

always @(negedge clk or posedge reset)
begin
   if (reset)
       q = 1'b0;
   else
       q = d;
end

endmodule
```
**RTL LOGIC FOR SISO Shift Register**

<img width="1233" height="311" alt="image" src="https://github.com/user-attachments/assets/d0fa69df-c6eb-4a0d-a8e2-ff5334246d17" />


**TIMING DIGRAMS FOR SISO Shift Register**

<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/43657a37-f93f-41d6-891b-1fc5e03a739c" />


**RESULTS**

The 4-bit Ripple Counter was successfully designed and its counting operation was verified.
