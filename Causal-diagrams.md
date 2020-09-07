Causal diagrams are intended to be fast, approximate and descriptive.

* positive and negative links
* reinforcing and balancing loops
* delays
* do notation

# Nodes
* Stocks
  * Sources
  * Pools
  * Sinks
* Flows
  * Labelled edges
  * Delays
  * Material vs. information link

# Notes
* [Problems with causal loop diagrams](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.34.6040&rep=rep1&type=pdf) highlights the need for distinctions between informational and "rate-level" (tangible) links
* Causal loop diagrams fail to represent non-monotonic functions elegantly. Which are critical for the creation of sharp bifurcations? Test out some examples
* Delays are a critical ingredient in determining structural dynamics
* Super-exponential sensitivity to starting conditions is similarly critical to delays, but not adequately represented? Perhaps this is just the result of undamped feedback loops? Test out some double-pendulums
* [Useful guidance](http://www.cs.toronto.edu/~sme/SystemsThinking/GuidelinesforDrawingCausalLoopDiagrams.pdf)
* [Model Behavior and the Strengths of Causal Loops: Mathematical Insights and a Practical Method](https://www.researchgate.net/publication/261648810_Model_Behavior_and_the_Strengths_of_Causal_Loops_Mathematical_Insights_and_a_Practical_Method/link/02e7e534ec56a8c354000000/download) argues that you cannot separate feedback loops from classic stock and flow. Differential systems are symmetric and acausal, hence insufficient.