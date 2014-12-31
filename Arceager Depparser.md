### Feature Templates
The same with Zhang and Nirve (2011).

### Settings
#### Postag
- 10-fold jackknifing (97.3 on PTB)

#### Dependency
PennTreebank III (ldc1999t42) WSJ/MRG
- Train: section 2-21 (39832 sent)
- Devel: section 22 (1700 sent)
- Test: section 23 (2416 sent)
Use Penn2Malt to convert the Phrase Structure Tree to Dependency Tree.

### Performance
without-minibatch

|   | Devel | Test  |
|---|-------|-------|
|UAS| 0.9289 | 0.9265 |
|LAS| 0.9179 | 0.9160 |
|SPD| 9.71 sent/s| 10.06 sent/s |

with-minibatch

|   | Devel | Test  |
|---|-------|-------|
|UAS| 0.9312 | 0.9250 |
|LAS| 0.9200 | 0.9143 |
