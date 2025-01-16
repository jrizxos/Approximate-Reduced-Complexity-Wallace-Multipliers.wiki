## Requirements

This command line program has been developed and tested on **Ubuntu 24.04**. It should run on other Ubuntu versions and Linux distributions with little to no problems, but running it on non Linux-based systems will probably require changes in the code.

To run the code you need [Python 3.12.3](https://www.python.org/) installed in your system.
For VHDL synthesis and implementation we use [Cadence Genus 21.10](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/synthesis/genus-synthesis-solution.html), it needs to be installed in your system to use this code.

To check whether or not you meet the Python requirement run on your command line:
```
python --version
```

You should get the following output:
```
Python 3.12.3
```

To check whether or not you meet the Genus requirement run on your command line:
```
genus -version
```

You should get the following output:
```
Program Name: Genus(TM) Synthesis Solution, Version: 21.10-p002_1
@(#)CDS: SYNTECH 21.10-p002_1 () Jul 22 2021 09:58:22 ( )
@(#)CDS: SGN 21.10-d001 (04-May-2021) (64 bit executable, TkQt5.9.0)
@(#)CDS: STYLUS 21.10-d047_1 (05/13/2021 09:09 PDT)
@(#)CDS: AAE 21.10-p008
@(#)CDS: Ext/IQuantus 20.12-s510
@(#)CDS: humroute 21.11-s005
@(#)CDS: preRoute 21.10-p003
@(#)CDS: halo 20.10-d002
@(#)CDS: ncprot 19.09-s005
```
(You can ignore the warnings: "OS does not appear to be a Cadence supported Linux configuration" and "This build will expire on...")

If you do not meet the Genus requirement please refer to the [modifying the code page](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/wiki/modifying-the-code) of this wiki.

---

## Setting-up

* Clone the repository:
```
git clone https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers
```
* Update submodules:
```
cd Approximate-Reduced-Complexity-Wallace-Multipliers
```
```
git submodule update --init --recursive
```
* Generate library for Genus:
```
cd code\ generation\ tools 
```
```
python libmerge.py
```
```
mv gf180mcu.lib ../tcl_work_dir
```
* Compile evaluator:
```
cd ../cppsim 
```
```
make
```

---

## Running the code

There are two main files you will need in order to run the code in it's basic form: [**config.py**](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py) and [**search.py**](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/search.py)
1. **config.py** contains configuration options and it is not executable. For basic usage only the **MODE** option (at line [6](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/c2450b331c77e3ba3942966093e65b35e40f5ad2/config.py#L6)) needs to be tweaked. Set **MODE** to 8, 16 or 32 to select the correct preconfigured constants for 8x8, 16x16 or 32x32 ARCWMS. For example:
```
MODE = 8
```
Also if you have a number of Genus licenses that is different to 3, you must set the *MAX_PROC* variable (at line [150](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/c2450b331c77e3ba3942966093e65b35e40f5ad2/config.py#L150)) to a number equal or smaller to the number of licenses you own. This number controls how many parallel Genus processes can be started by the program For example:
```
MAX_PROC = 3 
```
2. After configuring the mode and saving **config.py** you can run **search.py** to start the search:
```
python search.py
```
3. When running, **search.py** will display the current generation and the progress in this generation. Also the files *highscores.json* and *pareto.json* will be created after the initial population creation. *highscores.json* contains the evaluation data for every individual encountered by the Genetic Algorithm so far, in human readable format. It can be used to stop the algorithm and restart from the previous generation as a checkpoint. Additionally if an individual is encountered again it is not evaluated again, instead it's values are read from *highscores.json*. Deleting this file is equivalent to wiping the program's cache. *pareto.json* is the output of the program after every generation. To get our results allow the program to run for 100 generations, which could take a few days depending on your system and number of Genus licenses, and check the contents of *pareto.json*. Rerun the program two more times to get the _MODE = 16_ and _MODE = 32_ (after setting them and saving **config.py**) results too. Or you can get the pre-computed data from the [results folder](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/results).

Finally in case there are errors you can set the *TCL_DEBUG* and *EVL_DEBUG* (lines [158 and 159](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/c2450b331c77e3ba3942966093e65b35e40f5ad2/config.py#L158) of **config.py**) to true in order to debug. Also you could set *MAX_PROC* to 1 in order to get clearer messages from Genus. For example:
```
TCL_DEBUG = True
EVL_DEBUG = True
```
