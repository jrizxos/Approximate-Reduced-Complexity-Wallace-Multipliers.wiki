Welcome to the Approximate-Reduced-Complexity-Wallace-Multipliers wiki!
This repository contains code and data used to conduct experiments for our paper: **Designing Approximate Reduced Complexity Wallace Multipliers**, submitted for publication at MDPI Electronics Journal Special Issue:
[Modern Circuits and Systems Technologies (MOCAST 2024)](https://www.mdpi.com/journal/electronics/special_issues/18H6E8G3N8).

The code in this repository is meant as a proof of concept and not as a self-sufficient tool. In this repository we will outline the way the code works, show how to use it in it's basic form and which parts can be modified to fit the needs of your project.

Repository Authors:
- Ioannis Rizos
- Georgios Papatheodorou

**For any questions please create an Issue within this repository.**

## Overview of the pipeline
This program is structured as python functions and runs a Genetic algorithm called Non-Dominated Multiobjective Genetic Algorithm-II (NSGA-II). This allows it to iteratively optimize a population of individual Approximate Reduced Complexity Wallace Multiplier (ARCWM) circuits in terms of Accuracy, Area, Delay and Power.

![](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/wiki/img/flow.png)

The flow of the entire methodology developed in Python can be seen in the Figure above. The diagram is separated to two sections: NSGA-II and Evaluation method. NSGA-II is the Genetic algorithm loop of the program, executed for 100 generations and iteratively optimizes a population of 100 individuals. It takes as input a random initial population and returns as output the optimized population. The evaluation method is used by NSGA-II every time there are new non-evaluated individuals. It takes as input an individual, evaluates it and returns as output the FF values for it. The evaluation method used in the paper uses Cadence Genus to get the Area, Delay and Power of the circuits and also uses the custom made C++ functional simulator to get the Mean Average Error of each ARCWM evaluated.