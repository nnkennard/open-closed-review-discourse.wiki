**Predictor**: Review Quality Score (from the AC's perspective)

What features can we calculate for all reviews from ICLR, NeurIPS, ACL, CoNLL, NAACL? We do not have rebuttals or meta-reviews for ACL, NAACL, CoNLL

- **Argument features**
  - [ ] Argument types, counts
  - [ ] Argument sequences -> is EVAL followed by REF / REQ / FACT

- **ConvoKit features**
  - [ ] Hypergraph
  - [ ] Politeness Strategies

- **Pragmatic / Lexical features**
  - [ ] LIWC
    - [ ] Hedging words - e.g. sometimes, generally, kind of, more or less
    - [ ] Modality - e.g. possibly, usually, clearly 
    - [ ] Concrete evidence for claims - e.g. Fig. 5.7, Section 2, Citations
      - maybe by counting number  or citation tokens? 
    - [ ] Sentiment - positive / negative words
  - [ ] PDTB parser -> discourse relation between review argument and rebuttal response
  - [ ] Author response length
  - [ ] Aspect tags, counts

- **Semantic features**
  - [ ] Word vectors, n-grams?

- **Numerical / binary features**
  - [ ] Score difference i.e. (review score - avg(other reviewer scores))
  - [ ] Decision difference i.e. (review decision - meta-review decision)
  - [ ] Score change i.e. (rating before rebuttal - rating after rebuttal)
    - Data only for ICLR and ACL'18
  - [ ] Does the meta-reviewer agree / disagree with this reviewer? 

***
References
- [Keith, Stent ACL 2019](https://www.aclweb.org/anthology/P19-1047/) Modeling Financial Analysts’ Decision Making via the Pragmatics and Semantics of Earnings Calls
- [Preoţiuc-Pietro et al. ACL 2015](https://www.aclweb.org/anthology/W15-1203/) The Role of Personality, Age and Gender in Tweeting about Mental Illnesses
- [Hedging word list](https://github.com/aproko/hedge_nn)
- [Loughran-McDonald Sentiment Word Lists](https://sraf.nd.edu/textual-analysis/resources/) For financial applications specifically
- Casual Inference
  - [Veitch 2020](https://arxiv.org/abs/1905.12741) Adapting Text Embeddings for Causal Inference
    - https://github.com/rpryzant/causal-bert-pytorch
    - https://github.com/vveitch/causal-text-embeddings-tf2
  - [Sridhar IJCAI 2019](https://arxiv.org/abs/1906.04177) Estimating Causal Effects of Tone in Online Debates
  - [Pryzant 2020 ](https://arxiv.org/abs/2010.12919) Causal Effects of Linguistic Properties
