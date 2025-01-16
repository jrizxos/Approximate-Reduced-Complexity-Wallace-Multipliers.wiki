The [results](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/tree/main/results) directory contains dataset files used/generated in the paper:
* evoapprox16.json [EvoapproxLib](https://ehw.fit.vutbr.cz/evoapproxlib/) 16x16 unsigned multipliers evaluated using our evaluation methodology (all available as of 9th of December 2024)
* evoapprox8.json EvoapproxLib 8x8 unsigned multipliers evaluated using our evaluation methodology (all available as of 9th of December 2024)
* mins.json minimums (min_1, min_2) and maximums (exact) for 8x8, 16x16 and 32x32 multiplication sizes. Used to find the minimum and maximum values for each Fitness Function. These provide the minimum and maximum values used by NSGA-II crowding distance assignment.
* pareto_16x16.json The results of this study, best 16x16 ARCWMs optimized by NSGA-II.
* pareto_32x32.json The results of this study, best 32x32 ARCWMs optimized by NSGA-II.
* pareto_8x8.json The results of this study, best 8x8 ARCWMs optimized by NSGA-II.