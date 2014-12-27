### Feature Templates
The same with port Zhang and Nirve (2011) to arcstandard system, see the code for details.

### Settings
#### Postag
- 10-fold jackknifing (97.3 on PTB)

#### Dependency
PennTreebank III (ldc1999t42) WSJ/MRG

* Train: section 2-21 (51712 sent)
* Devel: section 22 (9054 sent)
* Test: section 23 (7866 sent)

Use Penn2Malt to convert the Phrase Structure Tree to Dependency Tree.

### Performance
| | Devel | Test |
|---|---|---|
| UAS | 0.9260 | 0.9203 |
| LAS | 0.9148 | 0.9091 |
| SPD | 6.5637 sent/s | 6.4946 sent/s |