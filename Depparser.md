## Features

- supporting both the projective and non-projective.
- supporting minibatch multi-threaded training
- supporting max-violation and early update

## Tricky staffs

### Root position

According to Miguel and Joakim (2013), different positions of the `dummy root` in dependency tree influence the parsing accuracy. However, in ZuoPar, all input dependency tree are considered as _left root_ CoNLLx format.

Additionally, I found that using _left root_ perform better on `./bin/depparser_arceager` than _none root_. My result is inconsistent with Miguel and Joakim (2013). Maybe it's just something trivial.

### Treebank conversion strategy
Generally speaking, currently trends on PTB evaluation falls into two genres, the _Penn2malt Dependency_ and _Stanford Dependency_, based on the constituent to dependency tools used. Utilizing different treebank conversion tools may result in different parsing accuracies.

### Evaluation method
Parsing evaluation can also be a problem. The most problematic part is the definition of punctuation when evaluated without punctuation. `eval.pl` has been applied to CoNLLx for years but not directly applied to PTB evaluation. To my knowledge, there has been three evaluation methods.
- `eval.py` in `Zpar` project: Some handcraft punctuation on form
- `eval.pl` for CoNLLx: unicode punctuation on form
- `malteval` in `maltparser` project
- chen2014: Excluding <code>'' `` , . :</code>

Unfortunately, different evaluation scripts result in different evaluation results. Some even different by over 0.2 UAS.

### Is max-violation useful?

Judging from our experiment, `max-violation` converge at earlier iteration, but the performance is generally lower than the standard `early-update`. I also found that, if we use the `NONE root` position settings, the _faster converge_ conclusion do not hold.
Is max-violation useful? More experiments should be conduct to prove that.

## Benchmark

Along with the state-of-the-art parser.


### PTB

### CoNLL 2006

### CoNLL 2009

## Reference

**[Miguel and Joakim, 2013]** Ballesteros, Miguel and Nivre, Joakim. 2013, Going to the roots of dependency parsing, In _Computational Linguistics 2013_.

**[Huang et al., 2012]** Huang, Liang, Suphan Fayong, and Yang Guo. 2012, Structured perceptron with inexact search, In _Proc. of NAACL2012_.

**[Zhao et al., 2013]** Zhao, Kai and Huang, Liang, 2013, Minibatch and Parallelization for Online Large Margin Structured Learning, In _Proc. of NAACL2013_.