The [tcl_work_dir](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/tcl_work_dir) directory is used as the main work directory for VHDL synthesis. It contains:
* vhdl a subdirectory containing all VHDL files for 8x8, 16x16 and 32x32 RCWM and ARCWMs.
* vhdl_diagrams a subdirectory containing the diagrams that helped with the making of the VHDL files for 8x8, 16x16 and 32x32 RCWM and ARCWMs.
* main_16.tcl a tcl script for Cadence Genus that synthesizes any 16x16 ARCWM.
* main_32.tcl a tcl script for Cadence Genus that synthesizes any 32x32 ARCWM.
* main_8.tcl a tcl script for Cadence Genus that synthesizes any 8x8 ARCWM.
* main_low.tcl a tcl script sample for Cadence Genus that synthesizes any ARCWM (with top module name "main") with low effort.

[tcl_helper.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/tcl_helper.py) is a python script that contains methods used for Cadence Genus synthesis:
* create_files(name, main_src) creates files for Genus sythesis of one ARCWM, the files for each ARCWM are placed under tcl_work_dir/temp/<name>/
* build_rtl(name, vars, adder_map, main_rtl) builds the RTL description of the ARCWM based on the vars passed as argument, edits the axc_wallace_8.vhd, axc_wallace_16.vhd or axc_wallace_32.vhd lines based on the ADDER_MAP.
* run_tcl(name, out, main_src) runs the TCL script in the temporaty directory, also cleans the TCL script's output directory which is under tcl_work_dir/tcl_out/<name>/
* get_scores(name) parses and transforms the values from the area, timing and power reports that Genus outputs under tcl_work_dir/tcl_out/<name>/
 
While the program runs the tcl_work_dir/temp/ and tcl_work_dir/tcl_out/ directories are going to be generated. temp contains within folders the files used by Genus to synthesize each ARCWM, while tcl_out contains the output reports of these circuits. When the program is not running it is safe to delete both of these directories or any of their contents. Doing so during runtime could cause errors. If space is a concern you can kill the program after the completion of any generation, clean the directories and restart the program, as long as the highscores.json file exists in the root directory the evaluated values for the individuals are stored. The tcl_out directory contents might be of interest to a designer in order to see the full reports of an ARCWM at any moment, backup files at your discretion.