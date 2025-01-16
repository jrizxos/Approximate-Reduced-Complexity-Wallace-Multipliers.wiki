The individual class is defined inside [individual.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/individual.py). This class holds all the data required by the Genetic Algorithm.

The variables of this individual:
* self.vars

Fitness functions:
* self.mae
* self.area
* self.time
* self.power

A simple name:
* self.loaded_id

Values required by NSGA-II:
* self.rank
* self.distance
* self.dominates
* self.dom_count

It also contains the following methods:
rand_init(self) (Initializes an individual's variables to random values)
report(self) (Returns a string reporting the individual's performance in simulation)
__str__(self) (Returns the individual's string descriptor)
The rest of the methods are used internally or are unused.

Finally [individual.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/individual.py) includes a helper method: get_binary(a:int) which creates a binary string of length BIT_W (constant from [config.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/config.py)) with the bits of a number.

An individual is initialized by invoking:

```
name = 'ind-0' # a name, must be unique in a list of individuals that will be evaluated in parallel
indy = individual(vars, name) # where vars is the list of initial values for each variable
#or
indy = individual(None, name) # the individual will have randomized initial values for each variable
```

All other values are initialized to None. They are set to the correct values when

```
run_evaluation(indy.vars, indy.loaded_id)
```

is called in [search.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/search.py). 

To evaluate your own individual/s we recommend using:

```
indx = individual(varsx, 'ind-x')
# ...
indy = individual(varsy, 'ind-y')
IUT = [indx, ..., indy]
run_static(IUT)
```
in [search.py](https://github.com/jrizxos/Approximate-Reduced-Complexity-Wallace-Multipliers/blob/main/search.py).
