## Features
- supporting dynamic oracle
- supporting multi-threaded training
- supporting global features (Zhang and Nivre, 2011) and cluster features

### Experiment

On the same data with Arceager parser.

|Parser|Parameters|Dev.UAS|Test.UAS|Test.LAS|
|------|----------|-------|--------|--------|
|ZPar  |algorithm=averaged perceptron, update=early update, threaded=False | 93.14 | 92.9   | 91.8   |
|ZuoPar|algorithm=averaged perceptron, update=early update, threaded=False | 93.01 | 92.84  | 91.75  |
|NNChen14|algorithm=adagrad, oracle=static, hidden=400 | 91.41 | 91.18 | 89.94 |
|NNChen14|algorithm=adagrad, oracle=explore, hidden=400 | 91.41 | 90.91 | 89.63 |

### Reference

**[Zhang and Nivre, 2011]** Zhang, Yue, and Joakim Nivre. 2011, Transition-based Dependency Parsing with Rich Non-local Features, In _Proc. of ACL2011_.

**[Chen and Manning, 2014]** Chen, Danqi and Manning, Christopher D. 2014, A Fast and Accurate Dependency Parser using Neural Networks, In _Proc. of EMNLP2014_.