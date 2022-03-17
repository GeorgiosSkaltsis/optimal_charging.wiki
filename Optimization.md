# Introduction
Optimization is about how to do things in the best possible manner. It is useful for decision making in a wide range of problems and fields. In the following we review some of the basic concepts and categories of optimization techniques.

## Mathematical framework
In any type of optimization there are some basic features which are
- $`f`$ or $`f(x)`$: The objective function, which expresses the quantity to be optimized.
- $`x`$: The decision variables that need to be fine tuned in order to find the optimal value for $`f(x)`$.
- $`h(x)=0`$: Equality constraints, that restrict the solution to a certain subset of decisions' space.
- $`g(x)<=0`$: Inequality constraints, that also restrict the solution to a certain allowed region of the decisions' space.

An optimization problem can be formulated either as a minimization or a maximization problem. It should be noted that there is no practical difference between minimization and maximization since 
```math
\min_{x}f(x) = - \max_{x}(-f(x))
```
The value of the decision variable $`x`$ for which is $`f(x)`$ is optimized is denoted as $`x^{*}`$