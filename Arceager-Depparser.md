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

### Result
I perform several experiments by varying the *learning algorithm*, *update strategy*, *multi-threaded* settings. This experimental result can be seen as a reflection on the performance.

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter|Dev.UAS|Test.UAS|Test.LAS|Speed|
|------|-------------------|---------------|--------------|----|-------|--------|--------|-----|
|ZPar  |Averaged Perceptron| early update  |False         |    | 93.14 | 92.9   | 91.8   |     |
|ZuoPar|Averaged Perceptron| early update  |False         | 21 | 93.02 | 92.82  | 91.72  |     |
|ZuoPar|Passive Aggressive | early update  |False         | 30 | 92.94 | 92.96  | 91.93  |     |
|ZuoPar|Averaged Perceptron| max-violation |False         |    |       |        |        |     |
|ZuoPar|Passive Aggressive | max-violation |False         |    |       |        |        |     |
|ZuoPar|Averaged Perceptron| early update  |16/batch      |    |       |        |        |     |
|ZuoPar|Passive Aggressive | early update  |16/batch      |    |       |        |        |     |
|ZuoPar|Averaged Perceptron| max-violation |16/batch      |    |       |        |        |     |
|ZuoPar|Passive Aggressive | max-violation |16/batch      |    |       |        |        |     |

## Reference
**[Zhang and Nivre, 2011]**

**[Huang et al., 2012]**

**[Zhao et al., 2013]**