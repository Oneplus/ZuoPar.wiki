## Features

- supporting both the projective and non-projective.
- supporting minibatch multi-threaded training
- supporting max-violation and early update

## Benchmark

Along with the state-of-the-art parser.

### Tricky staff

#### Trick 1
Generally speaking, currently trends on PTB evaluation falls into two genres, the _Penn2malt Dependency_ and _Stanford Dependency_, based on the constituent to dependency tools used. Utilizing different treebank conversion tools may result in different parsing accuracies.

#### Trick 2
Parsing evaluation can also be a problem. The most problematic part is the definition of punctuation when evaluated without punctuation. `eval.pl` has been applied to CoNLLx for years but not directly applied to PTB evaluation. To my knowledge, there has been three evaluation methods.
- `eval.py` in `Zpar` project: Some handcraft punctuation on form
- `eval.pl` for CoNLLx: unicode punctuation on form
- `malteval` in `maltparser` project
- chen2014: Excluding <code>'' `` , . :</code>

Unfortunately, different evaluation scripts result in different evaluation results. Some even different by over 0.2 UAS.

### PTB

### CoNLL 2006

### CoNLL 2009

## Reference

**[Huang et al., 2012]** Huang, Liang, Suphan Fayong, and Yang Guo. 2012, Structured perceptron with inexact search, In _Proc. of NAACL2012_.

**[Zhao et al., 2013]** Zhao, Kai and Huang, Liang, 2013, Minibatch and Parallelization for Online Large Margin Structured Learning, In _Proc. of NAACL2013_.