# BADS: Frequently Asked Questions

This FAQ is curated by [Luigi Acerbi](http://luigiacerbi.com/), and in constant expansion.
If you have questions not covered here, please feel free to ask in the lab [Discussions forum](https://github.com/orgs/acerbilab/discussions).

This FAQ was started for the MATLAB version of [BADS](https://github.com/acerbilab/bads), but many questions apply equally to its Python implementation, [PyBADS](https://github.com/acerbilab/pybads).

## Table of contents

- [General](#general)
  - [Which kind of problems is BADS suited for?](#which-kind-of-problems-is-bads-suited-for)
  - [The performance of BADS on the real model-fitting problems reported in the paper is remarkable. Did you cherry-pick the results?](#the-performance-of-bads-on-the-real-model-fitting-problems-reported-in-the-paper-is-remarkable-did-you-cherry-pick-the-results)
  - [What do I do if BADS is not suited for my problem?](#what-do-i-do-if-bads-is-not-suited-for-my-problem)
- [Installation](#installation)
  - [Where can I download BADS?](#where-can-i-download-bads)
  - [Which MATLAB toolboxes or external packages does BADS require?](#which-matlab-toolboxes-or-external-packages-does-bads-require)
  - [I am having trouble installing BADS. Can you help?](#i-am-having-trouble-installing-bads-can-you-help)
- [Input arguments](#input-arguments)
  - [What is the objective function?](#what-is-the-objective-function)
  - [Why the *negative* log likelihood?](#why-the-negative-log-likelihood)
  - [My objective function requires additional data/inputs. How do I pass them to BADS?](#my-objective-function-requires-additional-datainputs-how-do-i-pass-them-to-bads)
  - [How do I choose the starting point `X0`?](#how-do-i-choose-the-starting-point-x0)
  - [How do I choose `LB` and `UB`?](#how-do-i-choose-lb-and-ub)
  - [What if I really have no idea how to choose the `LB` and `UB`?](#what-if-i-really-have-no-idea-how-to-choose-the-lb-and-ub)
  - [Does BADS support (partially) unconstrained optimization?](#does-bads-support-partially-unconstrained-optimization)
  - [Can I set `LB = UB` for some variable to fix it to a given value?](#can-i-set-lb--ub-for-some-variable-to-fix-it-to-a-given-value)
  - [How do I choose `PLB` and `PUB`?](#how-do-i-choose-plb-and-pub)
  - [How do I prevent BADS from evaluating certain inputs or regions of input space?](#how-do-i-prevent-bads-from-evaluating-certain-inputs-or-regions-of-input-space)
  - [Does BADS support integer constraints?](#does-bads-support-integer-constraints)
- [Output arguments](#output-arguments)
  - [How is `FVAL` computed?](#how-is-fval-computed)
  - [Why do you estimate `FVAL` by averaging additional function evaluations? Can't you return the Gaussian process prediction at `X`?](#why-do-you-estimate-fval-by-averaging-additional-function-evaluations-cant-you-return-the-gaussian-process-prediction-at-x)
  - [How is `overhead` in `OUTPUT` defined?](#how-is-overhead-in-output-defined)
  - [What's in the undocumented outputs of BADS?](#whats-in-the-undocumented-outputs-of-bads)
  - [Is it possible to output or inspect the optimization trajectory?](#is-it-possible-to-output-or-inspect-the-optimization-trajectory)
- [Noisy objective function](#noisy-objective-function)
  - [What is a *noisy* objective function?](#what-is-a-noisy-objective-function)
  - [Why are noisy objective functions treated differently?](#why-are-noisy-objective-functions-treated-differently)
  - [Can I make a noisy objective function deterministic by fixing the noise process?](#can-i-make-a-noisy-objective-function-deterministic-by-fixing-the-noise-process)
  - [Should I tell BADS that my objective is noisy?](#should-i-tell-bads-that-my-objective-is-noisy)
  - [Can BADS handle any arbitrary amount of noise in the objective?](#can-bads-handle-any-arbitrary-amount-of-noise-in-the-objective)
  - [Does BADS assume that the noise is the same for all inputs?](#does-bads-assume-that-the-noise-is-the-same-for-all-inputs)
  - [Should I provide an estimate of the noise associated with each target evaluation?](#should-i-provide-an-estimate-of-the-noise-associated-with-each-target-evaluation)
  - [How do I estimate the standard deviation of a noisy target?](#how-do-i-estimate-the-standard-deviation-of-a-noisy-target)
- [Display](#display)
  - [What are the quantities displayed by BADS during optimization?](#what-are-the-quantities-displayed-by-bads-during-optimization)
  - [For a noisy function, I noticed that the series of displayed `E[f(x)]` values is *not* monotonically decreasing. Should I worry?](#for-a-noisy-function-i-noticed-that-the-series-of-displayed-efx-values-is-not-monotonically-decreasing-should-i-worry)
  - [For a noisy function, I noticed that the series of displayed `SD[f(x)]` sometimes shows sudden jumps (e.g., from ~1 to ~4). Is that normal?](#for-a-noisy-function-i-noticed-that-the-series-of-displayed-sdfx-sometimes-shows-sudden-jumps-eg-from-1-to-4-is-that-normal)
  - [Sometimes as `Actions` during optimization I read `Train (fail)`. What does it mean?](#sometimes-as-actions-during-optimization-i-read-train-fail-what-does-it-mean)
- [Troubleshooting](#troubleshooting)
  - [Is there a way to check that BADS is running correctly — is it enough that it does not give warnings/errors?](#is-there-a-way-to-check-that-bads-is-running-correctly--is-it-enough-that-it-does-not-give-warningserrors)
  - [BADS crashes saying that `The returned function value must be a finite real-valued scalar`. What do I do?](#bads-crashes-saying-that-the-returned-function-value-must-be-a-finite-real-valued-scalar-what-do-i-do)
  - [During optimization I received a warning that `The mesh attempted to expand above maximum size too many times`. What does it mean?](#during-optimization-i-received-a-warning-that-the-mesh-attempted-to-expand-above-maximum-size-too-many-times-what-does-it-mean)
  - [I am passing a `NONBCON` function handle to BADS, but I get an error that `NONBCON should be a function handle that takes a matrix X as input and returns a column vector of bound violations`. What am I doing wrong?](#i-am-passing-a-nonbcon-function-handle-to-bads-but-i-get-an-error-that-nonbcon-should-be-a-function-handle-that-takes-a-matrix-x-as-input-and-returns-a-column-vector-of-bound-violations-what-am-i-doing-wrong)
  - [I have been running BADS with a deterministic objective function from the same starting point, but I get different results each time. Is something wrong?](#i-have-been-running-bads-with-a-deterministic-objective-function-from-the-same-starting-point-but-i-get-different-results-each-time-is-something-wrong)
  - [I have been running BADS with a stochastic objective function from different starting points and I get different results each time. What can I do?](#i-have-been-running-bads-with-a-stochastic-objective-function-from-different-starting-points-and-i-get-different-results-each-time-what-can-i-do)
  - [On some problems, BADS seems to get stuck and stop too early. Is there a way to tune BADS to optimize towards a higher precision result or to have it optimize for longer?](#on-some-problems-bads-seems-to-get-stuck-and-stop-too-early-is-there-a-way-to-tune-bads-to-optimize-towards-a-higher-precision-result-or-to-have-it-optimize-for-longer)
  - [On some problems, BADS seems to find a reasonably good solution, but then it takes a long time to converge, spending many iterations at very small values of `MeshScale`. Is there a way to tune BADS to stop earlier once it finds a decent solution?](#on-some-problems-bads-seems-to-find-a-reasonably-good-solution-but-then-it-takes-a-long-time-to-converge-spending-many-iterations-at-very-small-values-of-meshscale-is-there-a-way-to-tune-bads-to-stop-earlier-once-it-finds-a-decent-solution)
- [Miscellanea](#miscellanea)
  - [This is interesting, but shouldn't we ideally compute full posterior distributions?](#this-is-interesting-but-shouldnt-we-ideally-compute-full-posterior-distributions)
  - [Can BADS return an approximate posterior, e.g. by computing the Hessian at the optimum?](#can-bads-return-an-approximate-posterior-eg-by-computing-the-hessian-at-the-optimum)
  - [Are you planning to port BADS to other languages?](#are-you-planning-to-port-bads-to-other-languages)

## General

- #### Which kind of problems is BADS suited for?

  We recommend BADS for problems in which:
  - the objective function landscape is *rough* (nonsmooth), typically due to numerical approximations or noise;
  - the objective function is moderately expensive to compute (e.g., more than 0.1 s per function evaluation);
  - the gradient is unavailable;
  - the number of input parameters is up to about `D = 15` (*maybe* `20`).

  If your objective function is fully analytical, BADS is most likely not suited for your problem (see [below](#what-do-i-do-if-bads-is-not-suited-for-my-problem)).

- #### The performance of BADS on the real model-fitting problems reported in the [paper](https://arxiv.org/abs/1705.04405) is remarkable. Did you cherry-pick the results?

  No, but we selected projects that we thought BADS would have been [suitable for](#which-kind-of-problems-is-bads-suited-for).

- #### What do I do if BADS is not suited for my problem?

  If the objective function is smooth and analytical, we would recommend to use `fmincon` instead (possibly feeding it the analytically calculated gradient).
  If you can afford tens or even hundreds of thousand function evaluations, `cmaes` (with *active* covariance adaptation) is also a valid alternative.

  In these cases, you may also consider [computing the full posterior](#this-is-interesting-but-shouldnt-we-ideally-compute-full-posterior-distributions), instead of getting only a point estimate via optimization. To this end, you could use Markov Chain Monte Carlo, e.g. via [Stan](http://mc-stan.org/) or [PyMC3](https://docs.pymc.io/). Alternatively, we developed a method to compute approximate posterior distributions, [Variational Bayesian Monte Carlo](https://github.com/acerbilab/vbmc), which can be used in synergy with BADS.

## Installation

- #### Where can I download BADS?

  [Here](https://github.com/acerbilab/bads/archive/master.zip).

- #### Which MATLAB toolboxes or external packages does BADS require?

  BADS does not require the separate installation of any external package. (BADS uses [GPML v3.6](http://www.gaussianprocess.org/gpml/code/matlab/doc/), which is already included in the installation bundle.)

  BADS runs with a bare installation of MATLAB (no other toolboxes required).
  Having the MATLAB [Optimization Toolbox](https://www.mathworks.com/products/optimization.html)™ speeds things up for the optimization of the Gaussian process hyperparameters.

- #### I am having trouble installing BADS. Can you help?

  Sure. The BADS installation should be pretty straightforward, so write me in detail which problem you are having.

## Input arguments

- #### What is the objective function?

  The *objective* or *target* function is the function that you want BADS to minimize. It is specified by a function handle 
  `fun`. 

  For a typical model-fitting problem, `fun` is a function that computes the negative log likelihood of an input parameter 
  vector `x`, for a given dataset and model.

- #### Why the *negative* log likelihood?

  By mathematical convention, BADS *minimizes* the objective function, as most other optimization algorithms. 

  In the typical model-fitting scenario we want to [maximize the likelihood](https://en.wikipedia.org/wiki/Maximum_likelihood_estimation). Which is the same as maximizing the log likelihood. Which is the same as minimizing minus the log likelihood, *aka* the negative log likelihood. 

- #### My objective function requires additional data/inputs. How do I pass them to BADS?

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
- #### How do I choose the starting point `X0`?

  First of all, keep in mind that you should restart BADS from different starting points. Probably a minimum of ten, ideally dozens, depending on your problem.

  We recommend to choose starting points mostly inside the plausible box bounded by `PLB` and `PUB`, for example
  ```matlab
  nvars = numel(PLB);
  X0 = PLB + rand(1,nvars) .* (PUB - PLB);
  ```
  If you think that you would like to also draw points *outside* `PLB` and `PUB`, then by definition it means that your choice of `PLB` and `PUB` is too narrow (see also [below](#how-do-i-choose-plb-and-pub)).

- #### How do I choose `LB` and `UB`?

  `LB` and `UB` are the *hard bounds* of the optimization. In theory, you could set them to the *mathematical* limits of 
  your variables. However, using the mathematical limits of a variable is a [bad](https://youtu.be/jyaLZHiJJnE?t=7s) choice 
  for optimization. Instead, we recommend to set them to no wider than their *physical* or *experimental* limits.

  For example, suppose that you have a parameter `sigma` that represents the standard deviation (SD) of the 
  movement endpoint of a subject in task in which people are asked to rapidly touch targets on a screen. *Mathematically*, 
  `sigma`, being a SD, could go from `0` to `Inf`. 
  However, in this case, it is physically unrealistic that people would have no motor noise. Instead, we set as `LB` our 
  experimental lower bound, e.g., the resolution of our motion tracker device, or maybe one screen pixel. Similarly, it is 
  physically impossible for people's pointing error to be larger than, say, the length of their forearms. In fact, we could 
  set as `UB` the size of the screen.

  Importantly, do **not** set `LB` to `0` for variables that can only be positive. Choose a small, *experimentally 
  meaningful* number. Do **not** pick extremely small numbers such as `eps` (which is about `1e-16`), unless they are 
  justified in the context of your problem.

- #### What if I really have no idea how to choose the `LB` and `UB`?

  It is true that occasionally some model parameters might not have an a priori *intuitive* range of values.  One could gain a bit of intuition via preliminary exploration of the function landscape (i.e., manually set some values). Then, you could set bounds to some mid-to-large values, and expand them if needed. We would still do not recommend to set incredibly large bounds.

- #### Does BADS support (partially) unconstrained optimization?

  Yes and no. You can specify that a variable is (partially) unconstrained by setting its hard bounds to `-Inf` or `Inf`. 
  
  However, we encourage users to always set finite, *empirically meaningful* hard bounds (see the previous question).
  Infinities are never empirically meaningful, unless perhaps [if you are in a black hole](https://en.wikipedia.org/wiki/Cosmic_censorship_hypothesis).
  For this reason, support for infinite bounds might be removed in future versions of BADS.

- #### Can I set `LB = UB` for some variable to fix it to a given value?

  Yes, you can in BADS for MATLAB. *Fixed* variables are variables for which `X0`,`LB`,`UB`,`PLB`, and `PUB` are all equal. 
  These variables will become constants, and BADS will internally run on an optimization problem with reduced dimensionality.
  
  This feature is not yet available in PyBADS. As a workaround, you can create another function of reduced input dimensionality 
  (e.g., via a `lambda` function) that calls your original function, and fixes some of the parameters to the values you want 
  to keep fixed.

- #### How do I choose `PLB` and `PUB`?

  `PLB` and `PUB` are the *plausible* (or *reasonable*) bounds of the optimization. Set them by thinking of a plausible 
  range in which you would expect to find almost all solutions. The *plausible box* defined by `PLB` and `PUB` naturally 
  represents a good region where to randomly draw starting points for the optimization (see [above](#how-do-i-choose-the-starting-point-x0)). If you *really* have no idea about a plausible range, you can leave `PLB` or `PUB` empty, or set them 
  equal to `LB` and `UB`, but this should not be the norm.

  In the example above (see [previous question](#how-do-i-choose-lb-and-ub)), the plausible bounds for `sigma` (pointing 
  motor noise) could go from a few pixels for `PLB` and several cm for `PUB`.
  
- #### How do I prevent BADS from evaluating certain inputs or regions of input space?

  If these regions can be identified by coordinate-wise ranges, use `LB` and `UB`. Otherwise, use the *barrier function* 
  `NONBCON(X)` (non-bound constraints). Set `NONBCON` to return values greater than `0` for non-allowed values of `X`.

  Do **not** have `FVAL(X)` return `Inf` or `NaN` for invalid inputs. BADS would simply crash (see [this question](#bads-crashes-saying-that-the-returned-function-value-must-be-a-finite-real-valued-scalar-what-do-i-do)). 

  Absolutely do **NOT** have `FVAL(X)` return an arbitrarily large number to enforce BADS to avoid certain regions. 
  This strategy may seem innocent enough, but in fact it completely cripples BADS by making its models of the objective 
  function nonsensical.

- #### Does BADS support integer constraints?

  No, the current version of BADS does not support integer constraints (that is, variables forced to be integers). However, 
  this feature might be included in future versions of BADS.

  In the meanwhile, as a simple fix, you could adopt the following hack if you have a single integer variable `m`:

    - make the parameter `m` continuous for the purpose of optimization;
    - for a given parameter vector, evaluate separately the log likelihood at `floor(m)` and `ceil(m)`; 
    - return the linearly interpolated value of the log likelihood;
    - at the end of the optimization, either return `round(m)`, or evaluate your function (several times, if noisy) at both `floor(m)` and `ceil(m)` and pick the best.

   Note that this will double the cost of each evaluation, so it is worth only if alternative solutions (such as looping over all values of `m`) would be computationally more expensive. Finally, this approach makes sense only if `m` is truly an integer (ordered and with an underlying metric), as opposed to merely a categorical variable.

## Output arguments

- #### How is `FVAL` computed?

  `FVAL` is the (estimated) value of the objective function at `X`, the returned optimum. 

  For a deterministic (not-noisy) objective, this is simply `FUN(X)`, where `FUN` is the objective function handle. For a [noisy objective](#what-is-a-noisy-objective-function), `FVAL` is an estimate obtained by averaging several evaluations of `FUN(X)`, whose number is defined by `OPTIONS.NoiseFinalSamples` (default is `OPTIONS.NoiseFinalSamples = 10`).

- #### Why do you estimate `FVAL` by averaging additional function evaluations? Can't you return the Gaussian process prediction at `X`?

  Glad that you asked. Yes, in theory we could use the Gaussian process (GP) mean prediction at `X`.
  However, the GP prediction can occasionally fail, sometimes subtly. 
  While this mismatch is not a major problem *during* optimization, it could potentially introduce hard-to-detect but 
  substantial biases in `FVAL`, which could have catastrophic effects for model selection. 
  For this reason, we chose a more conservative approach for estimating `FVAL`.

- #### How is `overhead` in `OUTPUT` defined?

  This field of `OUTPUT` contains the *fractional overhead*, defined as (*total running time* / *total function time* - 1).
  Typically, you would expect `overhead` to be (much) smaller than 1 for normal runs of BADS. If the overhead is larger 
  than, say, 0.75, your problem affords fast evaluations and it is possible that it would benefit from other algorithms 
  than BADS (such as `fmincon` or `cmaes`).

  For BADS test problems and examples, you will find that the reported overhead is astronomical, which is expected since for demonstration purposes we are using simple analytical functions.

- #### What's in the undocumented outputs of BADS?

  BADS currently has two undocumented outputs, `OPTIMSTATE` and `GPSTRUCT`. The former contains a large number of fields 
  related to the state of the optimization, whereas the latter contains information about the GP model. As of now, these 
  structs are returned for debugging purposes, and we are not providing explicit support. 
  Future versions of BADS might change the interface or the internal structure of these outputs.

- #### Is it possible to output or inspect the optimization trajectory?

   The fifth (unofficial) output of BADS is a struct `OPTIMSTATE` which contains everything that happens during optimization. In particular, `OPTIMSTATE.X` is the list of sampled points, and `OPTIMSTATE.Y` their observed function values.

## Noisy objective function

- #### What is a *noisy* objective function?

  A *noisy* (or *stochastic*) objective function is an objective that will return different results if evaluated twice at the same point `x`. A non-noisy objective function is *deterministic*.

  For model fitting, objective functions can be noisy if the log likelihood is evaluated through simulation (e.g., via Monte Carlo methods).

- #### Why are noisy objective functions treated differently?

  For a deterministic objective, we assume that the goal is to minimize *f(x)*. For a noisy objective, we assume that the goal is to minimize the *expected value* of *f(x)*, also written as E[*f(x)*]. For this reason, BADS will not simply blindly trust whatever *f(x)* returns, but will do some internal computation to estimate E[*f(x)*] (effectively, smoothing the observed function values via a Gaussian process).

  Incidentally, this means that ideally the function that you provide (and that computes the negative log likelihood) should be an *unbiased* estimator of the negative log likelihood, but this is a story for another time.

- #### Can I make a noisy objective function deterministic by fixing the noise process?

  Well, technically yes, you *could* make a noisy objective function deterministic by fixing the random seed (e.g., via `rng`) every time you call it. However, this fix does not really solve the problem, because you are not eliminating the noise in the function observations. In fact, if you do it naively, you might be adding unwanted bias to your fits.

  Thus, it is *not* recommended to 'fix' the noise this way (by fixing the random seed at each function call). Instead, let your function be stochastic, and let BADS deal with it. 

  Note that this is different from setting the random seed *once* at the beginning of an optimization run, for the sake of reproducibility, which is recommended as good practice.

- #### Should I tell BADS that my objective is noisy?

  Please do so. Set `OPTIONS.UncertaintyHandling = 1` to tell BADS that the optimization is noisy.

  If you forget about it, BADS will determine at initialization whether the provided objective is noisy, by evaluating it twice at `X0`. Note that this test can occasionally fail (about once every ten billion times).

- #### Can BADS handle any arbitrary amount of noise in the objective?
  
  No. BADS works best if the standard deviation of the objective function, when evaluated in the vicinity of the solution, is small with respect to changes in the objective function itself (that is, there is a good signal-to-noise ratio). In many cases, a standard deviation of order `1` or less should work (this is the default assumption). If you approximately know the magnitude of the noise in the vicinity of the solution, you can help BADS by specifying it in advance (set `OPTIONS.NoiseSize = sigmaest`, where `sigmaest` is your estimate of the standard deviation).

  If the noise around the solution is too large, BADS will perform poorly. In that case, we recommend to increase the precision of your computation of the objective (e.g., by drawing more Monte Carlo samples) such that `sigmaest` is of order 1 or even lower, as needed by your problem (see also [this related question](#i-have-been-running-bads-with-a-stochastic-objective-function-from-different-starting-points-and-i-get-different-results-each-time-what-can-i-do)).
Note that the noise farther away from the solution can be larger, and this is usually okay.

- #### Does BADS assume that the noise is the same for all inputs?

  Yes and no. The Gaussian process (GP) model built by BADS is *homoskedastic*, that is, it assumes constant noise across the input space. However, the GP model is built using only a *local* set of points, so BADS will adapt to local characteristics of the objective function, including amounts of noise that depend on the location.

  You can help BADS optimize a *heteroskedastic* target (i.e., with input-dependent noise) by providing an estimate of the noise at each location, as specified in the questions below.

- #### Should I provide an estimate of the noise associated with each target evaluation?

  Yes, you should if you can! This may considerably help BADS, especially if the target is particularly noisy or strongly heteroskedastic. Remember to:

    - manually set `OPTIONS.SpecifyTargetNoise` to `true`;
    - pass to BADS a target function `fun` that returns as second output an estimate of the standard deviation (SD) of the function evaluation at `X`. See below and Example 4 in the [BADS tutorial](https://github.com/acerbilab/bads/blob/master/bads_examples.m) for further information.

- #### How do I estimate the standard deviation of a noisy target?

  If you use [*inverse binomial sampling* (IBS)](https://github.com/acerbilab/ibs), the algorithm returns the variability of the estimate as second output. Just ensure that the variability is returned as *standard deviation* (SD) and not as the variance (depending on the implementation, you may have to change some options of `ibslike`). Otherwise, you can also estimate the SD via bootstrap or similar approaches.

## Display

- #### What are the quantities displayed by BADS during optimization?

  If `OPTIONS.Display` is set to `iter`, BADS displays the traces of several optimization quantities:
    - the `iteration` number;
    - the number of objective function evaluations `f-count`; 
    - the value of `f(x)` at the *incumbent* (current point); 
    - the normalized `MeshScale` size (that is, the POLL size parameter normalized to the [*plausible box*](#how-do-i-choose-plb-and-pub));
    - the current optimization stage and method (POLL or SEARCH, search type, and whether the are successful);
    - additional actions (such as re-training the Gaussian process).

   If the objective function is [noisy](#noisy-objective-function), instead of `f(x)` BADS will report the expected value `E[f(x)]` and its standard deviation `SD[f(x)]` at the incumbent, both estimated via the current Gaussian process model.

- #### For a noisy function, I noticed that the series of displayed `E[f(x)]` values is *not* monotonically decreasing. Should I worry?

  Well spotted, but nothing to worry about. BADS keeps updating the estimate of `E[f(x)]` at the incumbent, which means that occasionally this value will *increase* across iterations, and sometimes it will oscillate for a few iterations. Also, if the noise is large, the Gaussian process approximation might occasionally fail, leading to outlier estimates for `E[f(x)]` (which should then recover in the subsequent iterations). All of this is part of the normal functioning of BADS.

- #### For a noisy function, I noticed that the series of displayed `SD[f(x)]` sometimes shows sudden jumps (e.g., from ~1 to ~4). Is that normal?

  First, recall that `SD[f(x)]` is the estimated posterior standard deviation of the target function at the incumbent (current best point). This estimate is obtained via the Gaussian process model built by BADS every few iterations. When the incumbent changes, or when BADS re-trains the Gaussian process model, the uncertainty about the value at the incumbent will also change, sometimes substantially (e.g., if the estimated observation noise parameter has changed, or if the incumbent has moved to a new region). In most cases, such jumps are part of the normal behavior of the algorithm.

- #### Sometimes as `Actions` during optimization I read `Train (fail)`. What does it mean?

  It means that BADS was unable to refit the Gaussian process model to the current local training set, usually due to numerical issues. Occasional failures are not reason of concern, in particular at the beginning or towards the end of the optimization. However, if a large number of training attempts are systematically failing, it might mean that BADS is having trouble. Sometimes this can be fixed by changing the problem parameterization, or perhaps there are other issues with the model.

## Troubleshooting

- #### Is there a way to check that BADS is running correctly — is it enough that it does not give warnings/errors?

  Currently, there are no ways to check the internal state of BADS while it is running, besides by looking at its [display](#display). And while the fact that no warnings/errors are shown is *encouraging*, it is not a sufficient condition to guarantee that everything ran correctly. For validation of the results, we recommend usual techniques such as comparing multiple independent runs of the algorithm, and various form of model checking.

- #### BADS crashes saying that `The returned function value must be a finite real-valued scalar`. What do I do?

  This error means that your objective function has returned `Inf`, `NaN`, or a complex number. You should check your code 
  and understand why it returned a non-finite or complex value.

  `Inf`s and `NaN`s often arise because there are outcomes in your dataset (e.g., responses in a trial) to which 
  the tested model assigns a probability of `0` (usually due to numerical truncation). `log(0)` yields `-Inf`, 
  which is then propagated. In these cases, we recommend to make the model more robust by forcing all outcomes (e.g., the 
  likelihood associated with each trial) to have a minimum non-null probability, such as `sqrt(eps)` or some other small 
  value. This should not be necessary if the model already includes a non-zero *lapse rate*.

  Complex numbers usually arise because you are taking either a `log` or a `sqrt` of a negative number (of a quantity that 
  should not be negative). You might be setting wrong bounds for your variables, or maybe there are indexing issues.

  Note that some MATLAB optimizers, such as `fmincon`, are robust to `Inf`s and `NaN`s and just keep going, avoiding the 
  problematic region. However, we believe this is dangerous as it might hide deeper issues with the model implementation.

- #### During optimization I received a warning that `The mesh attempted to expand above maximum size too many times`. What does it mean?

  It means that *probably* your `PLB` or `PUB` bounds are too narrow; try widening them.
  If these are already as wide as `LB` and `UB`, it might be that your hard bounds are too narrow.

  If you do not think that this is the case, you can disable this warning by setting `OPTIONS.MeshOverflowsWarning = Inf`.

- #### I am passing a `NONBCON` function handle to BADS, but I get an error that `NONBCON should be a function handle that takes a matrix X as input and returns a column vector of bound violations`. What am I doing wrong?

  Most likely, your `NONBCON` accepts only a *vector* input and returns a scalar, whereas you should be sure that it takes a *matrix* input, and returns a vector of constraint violations. 

  For example, suppose that your input variables need to be ordered, such that `X(1) <= X(2)` and `X(2) <= X(3)`. Then you 
  should set
  ```matlab
  NONBCON = @(X) X(:,1) > X(:,2) | X(:,2) > X(:,3);
  ```
  whereas `NONBCON = @(X) X(1) > X(2) | X(2) > X(3)` would yield an error.

- #### I have been running BADS with a *deterministic* objective function from the *same* starting point, but I get different results each time. Is something wrong?

  Nothing is wrong per se. BADS is a stochastic optimizer, so results may differ between different runs, even with the same initial condition `X0`. If the returned `FVAL` varies *substantially* across runs from the same starting point, it might be a sign that your function landscape is particularly difficult. If `FVAL` is similar across runs, but the returned optimum `X` varies substantially, it is a sign that your function has a plateau or ridge, with trade-offs between parameters.

  If you want to have reproducible results (and this advice applies beyond BADS), we recommend to fix MATLAB's random seed to some known quantity via `rng` (e.g., setting it to the run number).

- #### I have been running BADS with a *stochastic* objective function from different starting points and I get different results each time. What can I do?

  First of all, *slightly* different results are expected if your target function is noisy (be sure to have read and understood all the points under the [noisy objective function](#noisy-objective-function) section of the FAQ). So, if you are asking this question, it is because you find *wildly* different results.

  Generally, substantially different results suggest that BADS is getting stuck due to excess noise in the target function with respect to actual improvements of the function in the neighborhood of the current point. For example, even if the expected value of the target function would have a non-zero gradient, it might be too hard for BADS to find a direction of improvement due to low signal-to-noise ratio. In particular, because of a slight conservative bias of the algorithm under uncertainty (needed to avoid chasing random fluctuations), both the poll and search steps repeatedly fail to find a significant improvement, and thus the algorithm stops moving. For this reason, it is possible for BADS to get stuck at very different points in noisy, nearly-flat regions of the input space, with more scattered results for flatter and wider plateaus.

  The general solution of this problem, as also mentioned [in this question](#can-bads-handle-any-arbitrary-amount-of-noise-in-the-objective), is to decrease the amount of noise in the target function (e.g., if you estimate the target function via Monte Carlo sampling, try increasing the number of samples). While we generally found that a SD of the noise of 1 or less in the vicinity of the solution works for most problems, a particularly difficult (e.g., flat) objective function might need even lower amounts of noise for robust convergence, so [YMMV](https://www.urbandictionary.com/define.php?term=ymmv).

- #### On some problems, BADS seems to get stuck and stop too early. Is there a way to tune BADS to optimize towards a higher precision result or to have it optimize for longer?

  There are some input arguments one can modify in BADS to make the algorithm poll or search for longer. This might help *in some cases* (especially for noisy objectives).
  If you want BADS to search for longer at each iteration, you can modify two key options in the OPTIONS struct that you pass to the algorithm:
  - Set `OPTIONS.CompletePoll = true` (default is `false`). This will force BADS to finish the "poll" step (more info in the paper) instead of skipping it when it thinks that it is not worth continuing. This is public option of BADS.
  - Change `OPTIONS.SearchNtry`. Be careful that this is a "secret" option of BADS, and I do not recommend to change it unless you have to. The default value is `max(D,floor(3+D/2))`, where `D` is the dimensionality of the target function. This quantity represents the minimum number of attempted searches (via local Bayesian optimization) per iteration. You can try and increase it to force BADS to search for longer in each iteration.

- #### On some problems, BADS seems to find a reasonably good solution, but then it takes a long time to converge, spending many iterations at very small values of `MeshScale`. Is there a way to tune BADS to stop earlier once it finds a decent solution?

  This issue is relatively common with [noisy objective functions](https://github.com/acerbilab/bads/wiki#noisy-objective-function). If it seems that BADS is spending too much time to converge at small mesh scales, e.g., dozens and dozens of iterations spent at `MeshScale` below `0.0001` or so, with little changes to the value of `f(x)` (or `E[f(x)]` for noisy targets) consider modifying `OPTIONS.TolMesh`. 

  This option determines a bunch of BADS behaviors, including the termination condition when the normalized `MeshScale` goes below a threshold. The default value is `OPTIONS.TolMesh = 1e-6`, which may be exceedingly conservative for stochastic problems. You could try larger values, such as `OPTIONS.TolMesh = 1e-5` or even `OPTIONS.TolMesh = 1e-4`. However, use higher values at your own risk, in that you might be terminating a run which is still improving on the solution.

## Miscellanea

- #### This is interesting, but shouldn't we ideally compute full posterior distributions?

  Yes, we should! However, given the typical class of model-fitting problems BADS is designed for (see [here](#which-kind-of-problems-is-bads-suited-for)), obtaining the full posterior, or even an approximation thereof, can be a challenging task. We recently developed a novel method and related toolbox, [Variational Bayesian Monte Carlo](https://github.com/acerbilab/vbmc), which addresses exactly this problem. Check it out!

- #### Can BADS return an approximate posterior, e.g. by computing the Hessian at the optimum?

  First, just to clarify, the Hessian is a matrix of second derivatives, which can be used to build a crude approximation of the posterior via [Laplace's method](http://www.inference.org.uk/mackay/itprnn/ps/341.342.pdf). The answer to the question is nope, BADS cannot return the Hessian or an approximate posterior. The reason is that even if BADS tries to build a local Gaussian process approximation of the objective function, this might fail and we cannot trust this approximation at all to represent a valid posterior.

  Instead, you should look into [Variational Bayesian Monte Carlo](https://github.com/acerbilab/vbmc), a method that we developed specifically to compute approximate posterior distributions, and that can be used in synergy with BADS.

- #### Are you planning to port BADS to other languages?

  BADS is currently available as a [MATLAB toolbox](https://github.com/acerbilab/bads) and [Python package](https://github.com/acerbilab/pybads). No other ports are currently planned, but please get in touch if interested.