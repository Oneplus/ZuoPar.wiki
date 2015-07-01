## Introduction

*ZuoPar* is an unofficial restruction of the [*ZPar*](http://sourceforge.net/projects/zpar/). Like the original ZPar project, ZuoPar is a general framework for transition-based method. In addition to the basic components in ZPar, ZuoPar also tries to provides a more flexible way of implementing a new transition-based method. Features for ZuoPar includes:
- Structured online learning algorithm: *averaged perceptron*, *passive aggressive*.
- A branch ways of extracting features from a instance, structure.
- Implemented in Boost and C++0x

## Components

* Lexical
 * [Chinese Word Segmentor]()
 * [Part-of-Speech Tagger (M.Collins, 2002, EMNLP)]()
* Dependency Parser
 * [arcstandard](Depparser(Arcstandard))
 * [arceager (Zhang and Nivre, 2011, ACL)](Depparser(Arceager))
 * [choi2013 (Choi and McCallumn, 2013, ACL)](Depparser(Choi2013))
 * [swap (Bohnet and Nivre, 2012, EMNLP)](Depparser(Swap))
 * [neural network greedy parser (Chen and Manning, 2014, EMNLP)](NNDepparser(Chen14))
 * [neural network structured parser (Weiss et. al, 2015, ACL)](NNDepparser(Weiss15))
* Constituent Parser
 * TODO
* CCG Parser (syntactic part)
 * TODO
* Semantic
 * [Sementic Role Labeler]()
* Sequence Labeler

## Related Projects
- [ZPar](http://sourceforge.net/projects/zpar/): The author is also in the ZPar development team.
- [ZGen](https://github.com/Oneplus/ZGen): ZGen is a transition-based linearizer, which performs word ordering.
- [LTP](https://github.com/HIT-SCIR/ltp): LTP is a Chinese natural language processing pipeline.

## LICENSE
This software is never intended for any commercial usage. If your are interested in using ZuoPar in your research, please find the corresponding component in ZPar and cite Prof. Yue Zhang's bunch of papers on transition-based method.