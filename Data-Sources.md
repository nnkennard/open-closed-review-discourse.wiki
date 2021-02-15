
| Source                   | Description                               | Size (#papers) | Size (#reviews)  |
|--------------------------|-------------------------------------------|---------------:|-----------------:|
| PeerRead                 | ACL 2017                                  |            137 |              275 |
|                          | CoNLL 2016                                |             22 |               39 |
|                          | NeurIPS 2013-17                           |           2420 |                  |
|                          |                                           |                |                  |
| Rebuttal Paper           | ACL 2018                                  |           1542 |             4000 |
|                          |                                           |                |                  |
| OpenReview               | ICLR (2013-21)                            |                |                  |
|                          | ICML / NeurIPS workshops (2018-20)        |                |                  |
|                          |                                           |                |                  |
| AMPERE                   | ICLR 2017-18, annotated                   |                |              400 |
|                          |                                           |                |                  |
| APE                      | ICLR 2013-2020 (except 2015)              |                |             4764 |
|                          |                                           |                |                  |
| AMSR                     | ICLR 19/20, MIDL 19/20, AKBC 19/20, Graphics 20, NeuroAI 19|   3962 |   12135 |
|                          |                                           |                |                  |
| CiteTracked              | NeurIPS 2013-2018                         |           3427 |            12260 |


***


# Details
* Open Review python API
  * ICLR conference 2013-2021

  * NeurIPS, ICML workshop papers

* PeerRead |
[paper](https://arxiv.org/abs/1804.09635)  |
[code](https://github.com/allenai/PeerRead)  |

  * NeurIPS 2013-2017 accepted papers
    * How will we compare paper outcomes with discourse structure if rejected papers are not available?
  * ACL, CoNLL small subset, only opted-in reviews

* Rebuttal paper |
[paper](https://www.aclweb.org/anthology/N19-1129/)  |
[code](https://github.com/UKPLab/naacl2019-does-my-rebuttal-matter)  |
  * ACL 2018 : 4k reviews -> but not publicly available (contact authors?)
  * 1542 papers (380 accepted, 1162 rejected)
  * 85% reviewers and 31% authors opted-in
  * Contact: 
    * Yang Gao gao@ukp.informatik.tu-darmstadt.de
    * Steffen Eger eger@aiphes.tu-darmstadt.de
    * Ilia Kuznetsov


* AMPERE: Argument mining paper |
[paper](https://www.aclweb.org/anthology/N19-1219/) |
[project](https://xinyuhua.github.io/Resources/naacl19/)  |
  * Annotated data for ICLR 2017, 2018
  * Unlabeled data for 718 UAI reviews

* APE: Argument Pair Extraction   | 
[paper](https://www.aclweb.org/anthology/2020.emnlp-main.569/)  |
[code](https://github.com/LiyingCheng95/ArgumentPairExtraction)  |
  * Annotated ICLR 2013-2020 review-rebuttal argument pair

* AMSR: Argument Mining Driven Analysis of Peer-Reviews  |
[paper](https://arxiv.org/pdf/2012.07743.pdf)  |
[code](https://github.com/fromm-m/aaai2021-am-peer-reviews)  |
[data](https://zenodo.org/record/4314390#.YCrJ6RNKjRY)  |
  * Annotated data 
  * Labels: Non-Arg, Pro, Con
  * Reviews from ICLR19/20, MIDL19/20, AKBC 19/20, Graphics20, NeuroAI19

* CiteTracked  | [paper](http://ceur-ws.org/Vol-2414/paper12.pdf)  |
  * Contains citation counts for all NeurIPS papers published up to 2018, (i.e., for 5 time spans 2013-18).
  * Dataset: contact bplank@gmail.com or bplank@itu.dk

* Directly contact the openreview team for data from other conferences with permission from area chairs, etc.?