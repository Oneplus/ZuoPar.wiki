## Feature Templates
The same with Zhang and Nivre (2011).

## Experiments
### Postag
Part-of-Speech tagging is obtained from Yue Zhangg by performing 10-fold jackknifing on Penn Treebank. The postagging accuracy is 97.3 on PTB.

### Dependency
PennTreebank III (ldc1999t42) WSJ/MRG
- Train: section 2-21 (39832 sent)
- Devel: section 22 (1700 sent)
- Test: section 23 (2416 sent)
Use Penn2Malt to convert the Phrase Structure Tree to Dependency Tree.

### Loss Function
For the passive aggressive algorithm, I use the number of wrongly predicted (partial-) structure as loss function. A wrong head count for one and a wrong relation count for one more.

### Result
I perform several experiments by varying the *learning algorithm*, *update strategy*, *multi-threaded* settings. This experimental result can be seen as a reflection on the performance.

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter   |Dev.UAS|Test.UAS|Test.LAS|Speed|
|------|-------------------|---------------|--------------|-------|-------|--------|--------|-----|
|ZPar  |Averaged Perceptron| early update  |False         |       | 93.14 | 92.9   | 91.8   |     |
|ZuoPar|Averaged Perceptron| early update  |False         | 21/30 | 93.01 | 92.84  | 91.75  |     |
|ZuoPar|Passive Aggressive | early update  |False         | 27/30 | 93.11 | 92.96  | 91.91  |     |
|ZuoPar|Averaged Perceptron| max-violation |False         |       |       |        |        |     |
|ZuoPar|Passive Aggressive | max-violation |False         |       |       |        |        |     |
|ZuoPar|Averaged Perceptron| early update  |16/batch      | 21/30 | 93.00 | 92.67  | 91.58  |     |
|ZuoPar|Passive Aggressive | early update  |16/batch      |       |       |        |        |     |
|ZuoPar|Averaged Perceptron| max-violation |16/batch      |       |       |        |        |     |
|ZuoPar|Passive Aggressive | max-violation |16/batch      |       |       |        |        |     |

## Reference
**[Zhang and Nivre, 2011]** Zhang, Yue, and Joakim Nivre. 2011, Transition-based Dependency Parsing with Rich Non-local Features, In _Proc. of ACL2011_.

**[Huang et al., 2012]** Huang, Liang, Suphan Fayong, and Yang Guo. 2012, Structured perceptron with inexact search, In _Proc. of NAACL2012_.

**[Zhao et al., 2013]** Zhao, Kai and Huang, Liang, 2013, Minibatch and Parallelization for Online Large Margin Structured Learning, In _Proc. of NAACL2013_.