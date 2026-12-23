
# EXP-3-Adder-sub

## EXPERIMENT 3
### DESIGN AND VERIFICATION OF HALF ADDER AND HALF SUBTRACTOR

## Aim

To construct one-bit Half Adder and Half Subtractor circuits using Verilog HDL and examine their operation through simulation.

## Theory / Overview

A Half Adder is a combinational circuit used to perform the addition of two binary inputs, A and B. It generates two outputs: Sum and Carry.

A Half Subtractor performs the subtraction of input B from input A. Its outputs are Difference and Borrow.

These circuits are fundamental components of digital arithmetic systems and are used in designing more advanced circuits such as Full Adders and Full Subtractors.

## Boolean Expressions

**Half Adder**

- Sum = A ⊕ B
- Carry = A · B

**Half Subtractor**

- Difference = A ⊕ B
- Borrow = A' · B

## Files Used

| File Name | Description |
|---|---|
| half_add_sub.v | Contains the Half Adder and Half Subtractor design |
| half_add_sub_tb.v | Provides input combinations and generates waveform data |
| half_add_sub.vcd | Stores simulation waveform information |

## Verilog Program

```verilog
```

## Testbench Program

```verilog
```

## Truth Table

The truth table illustrates the output values of both arithmetic circuits for every possible combination of the two inputs.

<img width="645" height="87" alt="Truth Table" src="https://github.com/user-attachments/assets/37e33bb3-d647-45d5-b610-c255d7e41b8b" />

## Simulation Procedure

### STEP 1 – Launch Terminal

Open the Linux terminal and navigate to the directory containing the Verilog source files.

### STEP 2 – Configure Synopsys Environment

Run the following command:

```bash
source /synopsys/start.sh
```

### STEP 3 – Compile the Design

Use the VCS compiler to compile both files:

```bash
vcs half_add_sub.v half_add_sub_tb.v -full64
```

On successful compilation, the executable named `simv` will be created.

### STEP 4 – Execute the Simulation

Start the simulation with:

```bash
./simv
```

The terminal displays the input values along with Sum, Carry, Difference and Borrow outputs.

The simulation also produces the waveform file:

`half_add_sub.vcd`

### STEP 5 – Start DVE

Launch the Synopsys waveform viewer:

```bash
dve -full64 &
```

The graphical waveform interface will open.

## Waveform Analysis Using DVE

Follow these steps in DVE:

1. Expand the testbench hierarchy.
2. Find the signals A, B, Sum, Carry, Diff and Borrow.
3. Add the selected signals to the waveform window.
4. Run the simulation and examine the output transitions.
5. Check that Sum and Difference become HIGH when the two inputs are unequal.
6. Confirm that Carry becomes HIGH only when both inputs are HIGH.
7. Verify that Borrow becomes HIGH when A is LOW and B is HIGH.
8. Compare the observed outputs with the expected truth table.

The waveform must demonstrate the correct functioning of both circuits.

## Expected Result

The Half Adder and Half Subtractor circuits are implemented with the following Boolean expressions:

- Half Adder: Sum = A ⊕ B, Carry = A · B
- Half Subtractor: Difference = A ⊕ B, Borrow = A' · B

Both circuits are expected to produce the correct outputs for all possible input combinations. Their operation is verified through VCS simulation and DVE waveform inspection.

## OUTPUT

## Viva-Voce Questions

1. Why is a Half Adder classified as a combinational circuit?
2. What happens when two binary 1s are added together?
3. What is the significance of the Carry output?
4. How is a Borrow condition represented in binary subtraction?
5. Why does a Half Adder not require a previous Carry input?
6. What is the role of an XOR gate in arithmetic circuits?
7. How many input combinations are possible in a one-bit arithmetic circuit?
8. What is the difference between binary addition and binary subtraction?
9. Why are Half Adders used in the construction of Full Adders?
10. What is the function of a combinational logic circuit?

## Result

Thus, the Half Adder and Half Subtractor circuits were designed and implemented using Verilog HDL. Their outputs were successfully simulated using Synopsys VCS and examined through Synopsys DVE waveform analysis.




