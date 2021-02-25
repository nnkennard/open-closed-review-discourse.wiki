* We are interested in whether open peer review produces 'better' reviews
* What is a better review?
  * One that meets the needs of the authors/ACs better
  * Would be nice to have review ratings from authors/ACs, but we don't have these (complicated to collect)
* Need a proxy (or multiple proxies) for quality
* We think that these things would be correlated with author satisfaction
  * Aspect coverage
  * Argument types (the ones that the authors really want -- do they want facts, or?)
  * Sentiment, lexical features, argument type distribution (of rebuttal)
  * Support/attack relation prediction
  * Length of author response -- how does this correlate with above

Input: review and rebuttal text
Pipeline: Multiple models, each trained on diff. datasets, predicting different things
- run these models on our chosen open and closed review datasets
Output: Analysis of the differences in the predictions obtained