To modify this project entails either adding a multiplier of multiplication size different to 8x8, 16x16 and 32x32 or changing the evaluation method. Note that doing either requires a deep understanding of the code in this repository.

# Adding a new multiplication size ARCWM
To add a new multiplication size ARCWM you need to follow these steps:
1. create the VHDL version of the RCWM for your multiplication size, in a similar manner as the existing [VHDL files](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/tcl_work_dir/vhdl), the required new files are:
> * in_reg_X (where X is your multiplication size) a simple register for all the input sizes you need.
> * out_reg_X same as in_reg_X but with the required amount of bits that the output has.
> * axc_wallace_X the wallace multiplier model.
> * main_X this file contains the high level structure of the input/output registers the wallace multiplier and an adder.
2. verify your VHDL code.
3. 

# Adding a new AFA

# Changing the evaluation method

## Generate new test input vectors for evaluator:
Modify \code generation tools\input_gen.py accordingly, then run:
```
cd code\ generation\ tools 
```
```
python input_gen.py
```
```
mv inp.bin ../cppsim
```