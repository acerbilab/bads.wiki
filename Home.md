# BADS: Frequently Asked Questions

This FAQ is under construction. Please check again in a few days or send me your question at luigi.acerbi@nyu.edu (putting 'BADS' in the subject of the email).

## Installation

- **Where can I download BADS?**

  [Here](https://github.com/lacerbi/bads/archive/master.zip).

- **Which MATLAB toolboxes or external packages does BADS require?**

  BADS does not require the separate installation of any external package. (BADS uses [GPML v3.6](http://www.gaussianprocess.org/gpml/code/matlab/doc/), which is already included in the installation bundle.)

  BADS should run with only a bare installation of MATLAB, although having the MATLAB [Optimization Toolbox](https://www.mathworks.com/products/optimization.html)™ would speed things up for the optimization of the Gaussian process hyperparameters.

- **I am having trouble installing BADS. Can you help?**

  Sure. The BADS installation should be pretty straightforward, so write me in detail which problem you are having.

## Input arguments

- **What is the objective function?**

  The *objective* or *target* function is the function that you want BADS to minimize. It is specified by a function handle 
  `fun`. 

  For a typical model-fitting problem, `fun` is a function that computes the negative log likelihood of an input parameter 
  vector `x`, for a given dataset and model.

- **Why the *negative* log likelihood?**

  Because in the typical model-fitting scenario we want to [maximize the likelihood](https://en.wikipedia.org/wiki/Maximum_likelihood_estimation). Which is the same as maximizing the log likelihood. Which is the same as minimizing minus the log likelihood, *aka* the negative log likelihood.

- **My objective function requires additional data/inputs. How do I pass them to BADS?**

  Suppose that your function takes two inputs, `fun(x,data)`.

  The first solution consists of defining a new function handle
  ```matlab
  funwdata = @(x) fun(x,data);
  ```
  where `data` has been defined before in the code. Now you can optimize `funwdata`, which takes a single input. Note that 
  a *copy* of  `data` is embedded in `funwdata`. If you subsequently make any change to the original `data`, you will need 
  to redefine the function handle if you want the changes to reflect in the optimization.

  Alternatively, `bads` can take additional inputs after `OPTIONS` (the eight argument). Any additional input is passed to 
  the objective function. In this case, you would write
  ```matlab
  X = bads(fun,X0,LB,UB,PLB,PUB,NONBCON,OPTIONS,data) 
  ```

- **How do I choose `LB` and `UB`?**

  `LB` and `UB` are the *hard bounds* of the optimization. In theory, you could set them to the *mathematical* limits of 
  your variables. However, using the mathematical limits of a variable is a [bad](https://youtu.be/jyaLZHiJJnE?t=7s) choice 
  for optimization. Instead, we recommend to set them to no wider than their *physical* or *experimental* limits.

  For example, suppose that you have a parameter `sigma` that represents the standard deviation (SD) of the 
  movement endpoint of a subject in task in which people are asked to rapidly touch targets on a screen. *Mathematically*, 
  `sigma`, being a SD, could go from `0` to `Inf`. 
  However, in this case, it is physically unrealistic that people would have no motor noise. Instead, we set as `LB` our 
  experimental lower bound, e.g., the resolution of our motion tracker device, or one screen pixel. Similarly, it is 
  physically impossible for people's pointing error to be larger than, say, the length of their forearms. In fact, we could 
  set as `UB` the size of the screen.

  Importantly, do **not** set `LB` to `0` for variables that can only be positive. Choose a small, *experimentally 
  meaningful* number. Do **not** pick extremely small numbers such as `eps` (which is about `1e-16`), unless they are 
  justified in the context of your problem.

- **Does BADS support (partially) unconstrained optimization?**

  Yes and no. You can specify that a variable is (partially) unconstrained by setting its hard bounds to `-Inf` or `Inf`. 
  
  However, we encourage users to always set finite, *empirically meaningful* hard bounds (see the previous question).
  Infinities are never empirically meaningful, unless perhaps [if you are in a black hole](https://en.wikipedia.org/wiki/Cosmic_censorship_hypothesis).
  For this reason, support for infinite bounds might be removed in future versions of BADS.

- **How do I choose `PLB` and `PUB`?**

  `PLB` and `PUB` are the *plausible* (or *reasonable*) bounds of the optimization. Set them by thinking of a plausible 
  range in which you would expect to find almost all solutions. The *plausible box* defined by `PLB` and `PUB` naturally 
  represents a good region where to randomly draw starting points for the optimization (most of them). If you *really* have 
  no idea about a plausible range, you can leave `PLB` or `PUB` empty, or set them equal to `LB` and `UB`, but this should 
  not be the norm.

  In the example above (see previous question about `LB` and `UB`), the plausible bounds for `sigma` (pointing motor noise) 
  could go from a few pixels for `PLB` and several cm for `PUB`.
  
## Output arguments

## Inner workings
