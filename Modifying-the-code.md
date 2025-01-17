To modify this project entails either adding a multiplier of multiplication size different to 8x8, 16x16 and 32x32, changing the GA parameters or changing the evaluation method. Note that adding a new multiplication size ARCWM or changing the evaluation method requires a deep understanding of the code in this repository.

# Changing the GA parameters

Changing the parameters for the GA to work with 8x8, 16x16 or 32x32 multiplication sizes is really simple. You can do that by altering the constant values inside [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py). These values are:

* random.seed() : seed for random, set it to get the same results every time (line 3)
* POP_N : number of individuals in population (line 10)
* BST_N : number of best individuals to select (line 11)
* CLD_N : number of children to make (line 12)
* GEN_N : max number of generations allowed (line 13)
* MUT_P : probability of mutation (line 14)
* MAX_PROC : max number of processes to run, keep in mind your tool might not allow too many process instances to run at the same time, you want this numuber to be less or equal to that (line 150)
* PROC_TIM : max seconds to wait for a process, remember the more processes you allow the slower they are going to run (system dependent) this can cause this program to crash because it can't distinguish between it's children running slow or having gotten stuck (line 154)
* TCL_DEBUG : set to true if you want TCL script output (line 158)
* EVL_DEBUG : set to true if you want evolution debug output (line 159)

---

# Adding a new multiplication size ARCWM

For this section X represents the new multiplication size. X could be NxN where N is an integer in the range [2,32], or NxM where M is an integer in the range [2,32] different to M. In the case where you want to make an NxM multiplier you need to be careful in the design of the RCWM and of the c++ evaluator. The rest of the pipeline should work fine just like in the NxN case. Also keep in mind that for ARCWMs the NxM multiplier is not equivalent to the MxN. To add a new multiplication size ARCWM you need to follow these steps:

1. create the VHDL version of the RCWM for your multiplication size, in a similar manner as the existing [VHDL files](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/tcl_work_dir/vhdl), the required new files are:

> * in_reg_X (where X is your multiplication size) a simple register for all the input sizes you need.
> * out_reg_X same as in_reg_X but with the required amount of bits that the output has.
> * axc_wallace_X the wallace multiplier model.
> * main_X this file contains the high level structure of the input/output registers the wallace multiplier and an adder.

2. verify your VHDL code.
3. add the new files into the [VHDL directory](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/tcl_work_dir/vhdl).
4. create a new TCL file main_X.tcl under [tcl_work_dir](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/tcl_work_dir), for this you mainly need to copy [main_8.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_8.tcl) and change:

> * the read_hdl command to include the new VHDL files instead of the existing axc_wallace_8.vhd, in_reg_8.vhd, main_8.vhd and out_reg_8.vhd 
> * the vcd design command to contain the top module of your main_X.vhd (for example "vcd design:main_X")
> * the create_clock command to set a period close but smaller than the RCWM of size X, to get that period initially set the -period to 1 (nanoseconds) and synthesize the RCWM using this TCL script. The total slack you get from the timing report needs to be subtracted from 1000 (picoseconds) and divided by 1000 (to get nanoseconds) this way you are going to get the optimal clock for the RCWM, set the create_clock -period argument to that or a slightly smaller value (-4 ns for example).

5. create the evaluator c++ code as described in [Cpp functional simulator](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/wiki/6.-Cpp-functional-simulator#creating-your-own-evaluator). The new files you will need are:

> * evaluatorX.cpp similar to [evaluator16.cpp](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/cppsim/evaluator16.cpp) but alter the function that is called for approximate multiplication.
> * evaluatorX.h similar to [evaluator8.h](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/cppsim/evaluator8.h) but alter the VAR_NUM_X TEST_INP_X and include mulX.h.
> * mulX.cpp this file contains code for your approximate multiplication function, use [cpp_gen.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/code%20generation%20tools/cpp_gen.py)
> * mulX.h similar to [mul8.h](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/cppsim/mul8.h) but alter the function definition.

6. as you use [cpp_gen.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/code%20generation%20tools/cpp_gen.py) to make mulX.cpp, copy the printed output ADDER_MAP into [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py) as ADDER_MAP_X.
7. edit [Makefile](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/cppsim/Makefile) to add the compile command for your evaluator.
8. in [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py) set the following constants:

> * VAR_N_X : it's value should be the number of Full Adders inside your axc_wallace_X.vhd.
> * MAIN_SCR_X : "main_X.tcl"
> * MAIN_RTL_X : "axc_wallace_X.vhd"
> * MAIN_EVAL_X : "evaluatorX"
> * CLOCK_X : the create_clock -period argument multiplied by 1000.

9. You can either add the above as preconfigured constants and also add elif blocks that set those to the corresponding parameter constants or set the parameter constants dierectly:

> * VAR_N = VAR_N_X 
> * MAIN_SCR = MAIN_SCR_X 
> * MAIN_RTL = MAIN_RTL_X 
> * MAIN_EVAL = MAIN_EVAL_X 
> * CLOCK = CLOCK_X 

10. Using your new TCL file and VHDL code you can start with evaluating the minimum and maximum values for the NSGA-II to do that you need to run [search.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/search.py) with the following main:

```
if __name__ == '__main__':
   TREE_ROOT = load_tree()
   IUT = [individual([0 for x in range(VAR_NUM)], "exact_X"),
          individual([14 for x in range(VAR_NUM)], "min_1_X"),
          individual([23 for x in range(VAR_NUM)], "min_2_X")]
   run_static(IUT, TREE_ROOT)
```

This will produce the two min ARCWMs and the RCWM and evaluate them. The min ARCWMs are the smallest because approximate full adders 14 and 23 are just wires, thus they take up the least amount of resources. After finishing search.py will have produced highscores.json with just these three ARCWMs inside.

11. using the values from highscores.json set the following constants in [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py):

> * EXACT_X : exact multiplier results a dictionary with keys 'mae', 'area', 'time', 'power' and values the values from highscores.json for exact_X.
> * MAE_LIM_X : crowding distance MAE limits set to the min("min_1_X"."mae", "min_2_X"."mae")
> * AREA_LIM_X : crowding distance area limits set to the min("min_1_X"."area", "min_2_X"."area")
> * TIME_LIM_X : crowding distance time limits set to the min("min_1_X"."time", "min_2_X"."time")
> * POW_LIM_X : crowding distance power limits set to the min("min_1_X"."power", "min_2_X"."power")

12. Finally also set the parameter constants to their corresponding preconfigured constants, optionally with the elif block:

> * EXACT = EXACT_X
> * MAE_LIM = MAE_LIM_X
> * AREA_LIM = AREA_LIM_X
> * TIME_LIM = TIME_LIM_X
> * POW_LIM = POW_LIM_X

After completing the steps above you are ready to run [search.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/search.py) (using the initially given main). Allow the program to run for 100 generations and get your results from pareto.json. In case of errors you can set the *TCL_DEBUG* and *EVL_DEBUG* (lines [158 and 159](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/c2450b331c77e3ba3942966093e65b35e40f5ad2/config.py#L158) of **config.py**) to true in order to debug. Also you could set *MAX_PROC* to 1 in order to get clearer messages from Genus. For example:

```
TCL_DEBUG = True
EVL_DEBUG = True
```

---

# Changing the evaluation method

Changing the evaluation method entails changing how an ARCWM is evaluated, this is done either by changing how accuracy is calculated or by changing the area, delay and power calculation with a different synthesis program and/or a different synthesis library.

## Changing the synthesis program

Changing the synthesis program should be a simple process as long as that program is callable via the command line and supports TCL scripts or some form of automated scripting of the synthesis process. What you need is:

1. a TCL script, that in runtime will be placed in the directory tcl_work_dir/temp/name/ (where name is the name of the individual), or some other way to tell the program to:

> * read the VHDL files from tcl_work_dir/temp/name/vhdl 
> * load the synthesis library from tcl_work_dir/gf180mcu.lib (if you need to use a different library see below)
> * elaborate the RTL
> * set a clock constraint (for the period see [main_8.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_8.tcl), [main_16.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_16.tcl) or [main_32.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_32.tcl) depending on the multiplication size)
> * synthesize, optimize and route the design with as high effort as you desire
> * report area, timing and power for the synthesized design in three files at tcl_work_dir/tcl_out/name/

The synthesis program should have the capability to be automated such that it does all of the above unattended without user input, otherwise it is not suitable for this pipeline. See [main_8.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_8.tcl), [main_16.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_16.tcl) and [main_32.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_32.tcl) to get the exact flow that the script must have.

2. if you have a TCL or other script in [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py) set the following constants:

> * MAIN_SCR_8 : "your_main_8.tcl"
> * MAIN_SCR_16 : "your_main_16.tcl"
> * MAIN_SCR_32 : "your_main_32.tcl"

3. modify [tcl_helper.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_helper.py) such that the program can run the synthesis and read the results, specifically:

> * modify run_tcl(name, out, main_src) such that the command variable has the correct command for your synthesis program. If you have a script you set in config.py then the main_src variable of this method will reference that and you can use it, if not you don't need to use it.
> * also modify get_scores(name) such that it parses the area, timing and power reports from tcl_work_dir/tcl_out/name/, it collects the correct values for area, timing and power and returns them in the units area:μm^2, time:ps, power:mW. If you wish to change the units for this program you can do so in [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py) line 67.

After completing the steps above you should be able to run this pipeline using a different synthesis program

## Changing the synthesis library

Changing the synthesis library for Genus is as simple as placing the library file within tcl_work_dir/ and changin the TCL scripts [main_8.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_8.tcl), [main_16.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_16.tcl) and [main_32.tcl](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_work_dir/main_32.tcl) to load the new library with the read_lib command. In the case where your library is separated into multiple files (as is the case for the gf180mcu-pdk library we use) you will need to merge them into one, as Genus requires that the library in its entirety included within one file. Check [libmerge.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/code%20generation%20tools/libmerge.py) to see the process of how this is done and create your own script to do that, or do it manually if the number of files is small.

## Changing the Accuracy evaluation

Changing the Accuracy evaluation from MAE to some different metric requires creating a new c++ evaluator as described in [Cpp functional simulator](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/wiki/6.-Cpp-functional-simulator#creating-your-own-evaluator). The new files you will need are:

> * evaluatorX.cpp similar to [evaluator16.cpp](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/cppsim/evaluator16.cpp) but alter the function evaluate_MAE_16x16(uint8_t* vars) to evaluate your own function calling the ARCWM function for the multiplication size you want.
> * evaluatorX.h similar to [evaluator8.h](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/cppsim/evaluator8.h) but alter the VAR_NUM_X TEST_INP_X.

## Generating new test input vectors for evaluator:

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