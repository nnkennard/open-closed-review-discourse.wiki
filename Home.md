# Reading list
* [A Dataset of Peer Reviews (PeerRead): Collection, Insights and NLP Applications](https://www.aclweb.org/anthology/N18-1149/)
* [Argument Mining for Understanding Peer Reviews](https://www.aclweb.org/anthology/N19-1219/)
* [APE: Argument Pair Extraction from Peer Review and Rebuttal via Multi-task Learning](https://www.aclweb.org/anthology/2020.emnlp-main.569/)
* [ConvoKit: A Toolkit for the Analysis of Conversations](https://www.cs.cornell.edu/~cristian/ConvoKit_Demo_Paper_files/convokit-demo-paper.pdf)
* [Patterns of Argumentation Strategies across Topics](https://drive.google.com/file/d/1TwvaPgZkeWgfQsrE-xBmEDRQDxEKafqw/view?usp=sharing)
* [A News Editorial Corpus for Mining Argumentation Strategies](https://drive.google.com/file/d/1wFBl_Om7koR422jZEeNVGWRKDxuI7bUB/view?usp=sharing)
* Open v/s Closed
  * [Closed versus open reviewing of journal manuscripts: how far do comments differ in language use?](https://drive.google.com/file/d/1bQWdtFQhxomSQEmz1tBDRxGpfDeXkCDM/view?usp=sharing)
  * [Open peer review: a randomised controlled trial](https://drive.google.com/file/d/1CcGU46dP2aTRthk1oBAfQaQorVLGykG2/view?usp=sharing)
* Discourse
  * [Discourse Coherence (Jurafsky & Martin)](https://web.stanford.edu/~jurafsky/slp3/22.pdf)
* More about Neurips reviewing
  * ["The NIPS experiment"](http://blog.mrtz.org/2014/12/15/the-nips-experiment.html)
* More about ACL reviewing
  * [Does My Rebuttal Matter? Insights from a Major NLP Conference](https://www.aclweb.org/anthology/N19-1129/)

# Links
* [Github repo](https://github.com/nnkennard/open-closed-review-discourse)
* [Class website](https://sites.google.com/iesl.cs.umass.edu/compsci-696-ds-spring-2021/)
* [Proposal draft](https://www.overleaf.com/2242649238tgdbcjjctfgn)
* [Kanban board](https://app.zenhub.com/workspaces/umass-ds696---bloomberg-1---spring-2021-601f33d4434a06000e4fa24a/board?repos=335352917)


# Tasks
* ~Neha: Set up github~
* ~Neha: Set up document~
* Chenmei: Set up Convokit
* Srimoyee: Find data on OpenReview which is comparable to PeerRead
* All: Determine problem + baseline for Feb 19 deadline
* Read papers and reconvene on Friday?
* Q: a conference that switched?

# Original project description
_Bloomberg 1: Modeling reviews as discourses_
Bloomberg
Amanda Stent (NLP Architect), astent@bloomberg.net
Daniel Preotiuc-Pietro, PhD (AI Engineer), dpreotiucpie@bloomberg.net

With the explosive growth of submissions to AI-related conferences, many interesting questions have been raised about the quality or randomness of the review process, and whether reviews are better if they are open (as on OpenReview) or closed (as many conferences still do).  

The goal of this project would be to analyse the discourse structure of a corpus of open vs closed reviews (e.g. reviews for an OpenReview hosted ICML vs reviews for a pre-OpenReview hosted ICML). We would use and extend a system like https://convokit.infosci.cornell.edu/. We would compare the discourses in the two corpora and look at the outcomes for papers. 

The open review system data will be provided by the OpenReview team (e.g., ICLR reviews) at UMass, and the other review data will come from https://www.aclweb.org/anthology/N18-1149/. After getting both open and closed review data, the students will use the system mentioned above to check the difference in the discourse structure of these two corpora.


# Data Sources:
* Open Review python API
  * ICLR conference 2018-2021

  * NeurIPS, ICML workshop papers

* PeerRead: (extraction code)

  * NeurIPS 2013-2017 accepted papers
    * How will we compare paper outcomes with discourse structure if rejected papers are not available?
  * ACL, CoNLL small subset

* Rebuttal paper:
  * ACL 2018 : 4k reviews -> but not publicly available (contact authors?)

* Argument mining paper: AMPERE
  * Annotated data for ICLR 2017, 2018
  * Unlabeled data for 718 UAI reviews

* Directly contact the openreview team for data from other conferences with permission from area chairs, etc.?
