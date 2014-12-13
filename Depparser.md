## arceager
### Feature Templates
The same with Zhang and Nirve (2011).

### Settings
#### Postag
- 10-fold jackknifing (97.3 on PTB)

#### Dependency
PennTreebank III (ldc1999t42) WSJ/MRG
- Train: section 00-18 (51712 sent)
- Devel: section 19-22 (9054 sent)
- Test: section 23-24 (7866 sent)
Use Penn2Malt to convert the Phrase Structure Tree to Dependency Tree.

### Performance
|   | Devel | Test  |
|---|-------|-------|
|UAS| 92.92 | 92.57 |
|LAS| 92.06 | 91.73 |