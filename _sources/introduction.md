
# Introduction

<div style="text-align: right">
The first principle is that you must not fool yourself,
</div>
<div style="text-align: right">
and you are the easiest person to fool.
</div>
<div style="text-align: right">
- Richard P. Feynman
</div>


The goal of these notes is to enable the reader to "extract information" from experimental data. The more ambitious goal would be to develop in the reader the skeptical attitude that allows one not to fall into the trap so sharply summarized by Feynman's quote above. 

Our main concern will be the understanding of the methods used to analyse data in physics experiments and avoid reaching wrong conclusions by blindly applying recipes. 

All numbers have to make sense !

More generally, the idea of analysing data means understanding the world and making informed decisions. We live our lives submerged in data. Newspapers, TV programs, social media, they all present us an immense amount of data. Often (...almost always) they are accompanied by some pre-digested interpretation. The data are the data.  

If you know where the data are coming from, under what conditions they were taken (something much easier in science than elsewhere), you can learn to read them and build your own interpretation and compare or even challenge the predigested one.

Required background:
- calculus (including multivariate integrals and change of variables)
- linear algebra including matrix inversion/eigenvalues
- basic programming skills with Python/numpy

The notes are organised so that each chapter builds on the previous ones. 
We start from probability: its axioms, frequentist and Bayesian interpretations, Bayes' theorem, and the tools to describe a random variable (pdf, cdf, moments, covariance, change of variables). With these we introduce the probability distributions that recur in physics, from the binomial and Poisson to the Gaussian, the $\chi^2$ and the detector-motivated shapes such as Landau and Crystal Ball. Knowing how a measured quantity is distributed lets us discuss errors and how they propagate through functions of one or more variables. Many real problems are too complicated to solve on paper, so we then learn to generate random numbers and simulate processes and detectors with Monte Carlo methods. 

The second part is about statistics, a sort of the opposite problem: instead of predicting data from a known model, we use data to learn about the model. We develop the maximum likelihood method (introducing the concept of information) and the least squares method (as a special case of it, including systematic errors and errors on both axes). Estimating parameters naturally leads to asking whether the data agree with a hypothesis at all, which is hypothesis testing ($\chi^2$ and other tests, resampling methods, and measures of distance between distributions). 

Combining estimation and testing gives confidence intervals and limits, including limits near physical boundaries, nuisance parameters, the profile likelihood ratio and the asymptotic formulas used in discovery and exclusion at the LHC. 

The last part "multivariate analysis" extends these ideas to many variables at once: density estimation, classification and regression, and machine-learning methods such as boosted decision trees.

