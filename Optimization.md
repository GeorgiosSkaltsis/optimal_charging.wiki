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
For simplicity, let us address explicitly minimization problems in the sequel. The value of the decision variable $`x`$ for which is $`f(x)`$ is optimized is denoted as $`x^{*}`$, that is $`f(x^{*}) = \min_{x}f(x)`$

## Convexity
An optimization problem might be either convex or non-convex. Convexity is a highly desired property for an optimization problem because it is much easier (and faster) for a computer to solve a convex problem. 

We say that an optimization problem is convex if it consists of a convex objective function and is performed over a convex set. 
A set C in Rn is convex if for each pair in C and for all lambda in (0,1) it holds that
```math
(1-\lambda)x + \lambda y \in C.
```
This implies that a set is convex if the line segment joining any two points in the set lies entirely within the set, as given in figure tade. Additionally, a function $`f`$ is said to be convex if the domain of definition of $`f`$ dom(f) is a convex set, and for all x,y in dom(f) and 0<=\lambda <=1 it holds that

```math
f((1-\lambda)x + \lambda y) <=(1-\lambda)f(x) + \lambda f(y)
```
This definition implies that a function is convex if the line segment joining any two points of the function curve lies above or on the function curve, as illustrated in figure tade.

# Linear Programming

A Linear Programming (LP) problem is an optimization problem with linear objective function and affine linear constraints.

