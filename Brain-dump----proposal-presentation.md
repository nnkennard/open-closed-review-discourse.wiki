## Motivation
* We are interested in whether open peer review produces 'better' reviews
* What is a better review?
  * One that meets the needs of the authors/ACs better
  * Would be nice to have review ratings from authors/ACs, but we don't have these (complicated to collect)


## Approach
* Need a proxy (or multiple proxies) for review quality --> author satisfaction?
* We think that these things would be correlated with author satisfaction
  * Aspect coverage (metareview aspects are the ground truth)
  * Argument types (the ones that the authors really want -- do they want facts, or evaluations?)
  * Sentiment, lexical features (of rebuttal)
  * Support/attack relation prediction (between review-rebuttal pair)
  * Length of author response -- how does this correlate with author satisfaction?

## Pipeline
* Review (arg type) -> Rebuttal (response to this arg) -> Get sentiment of response
* Review (arg type) -> Rebuttal (response to this arg) -> Get support / Attack relation 
* Review (aspect types, aspect sentiment) -> Meta-review (aspect, sentiment) -> Get aspect coverage score of review

## Overview
* Input: review and rebuttal text
* Pipeline: Multiple models, each trained on diff. datasets, predicting different things
  * run these models on our chosen open and closed review datasets
* Output: Analysis of the predictions obtained in open vs closed reviews