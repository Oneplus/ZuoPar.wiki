## Feature Template

The I used templates is the same with that in Choi and McCallum (2013), which is rich in context features and morphological features.

## Experiments

An comprehensive experiments on the PTB, CoNLL2006 and CoNLL2009 data set is conduct to evaluate the parser's performance. 
The learning algorithm and update strategy for all the following experiments is _averaged perceptron_ and _early update_. No multi-threaded training is configured.

### PTB
The detailed description can be founded in [the arceager page](/Oneplus/ZuoPar/wiki/Depparser(Arceager)).

#### Results
|Parser          |Iter   |Dev.UAS|Test.UAS|Test.LAS|
|----------------|-------|-------|--------|--------|
|ZuoPar(Arceager)| 21/30 | 93.01 | 92.84  | 91.75  |
|ZuoPar(Choi2013)| 18/30 | 93.48 | 93.20  | 92.15  |

### CoNLL2006
Since the CoNLL2006 data is lack of development set, 25 is set as the number of iteration.Beam-Search and Greedy-Search are both used in docoding to compare .

#### Results

|Language  |Test.UAS(BeamSearch)|Test.LAS(BeamSearch)|Test.UAS(GreedySearch)|Test.LAS(GreedySearch)|
|----------|--------------------|--------------------|----------------------|--------------------|
|Arabic    |79.44   |68.78   |77.29  | 66.75  |
|Bulgarian |        |        |80.07  | 69.88  |
|Czech     |        |        |83.16  | 78.00  |
|Danish    |91.46   |87.03   |84.03  | 74.97  |
|Dutch[1]  |84.35   |81.21   |69.73  | 61.06  |
|German    |        |        |81.03  | 71.94  |
|Japanese  |93.76   |92.14   |82.35  | 68.06  |
|Portuguese|92.31   |88.70   |90.04  | 86.40  |
|Slovene   |85.01   |76.72   |76.70  | 68.98  |
|Spanish   |        |        |79.76  | 74.07  |
|Swedish   |91.16   |85.70   |81.28  | 69.83  |
|Turkish   |76.48   |66.20   |67.36  | 47.48  |
|Average   |        |        |79.40  | 69.84  |

**NOTE**: [1] Form in the Dutch data set includes multiple words. The multiple words form is tagged as UMW.

### CoNLL2009
As Bohnet note, the automatically predicted POS tag and morphological feature in the CoNLL 2009 data set is used.

|Language | Iter  |Dev.UAS|Test.UAS|Test.LAS|
|---------|-------|-------|--------|--------|
|German   | 24/25 | 90.70 | 90.84  | 88.44  |
|Czech    | 20/25 | 88.45 | 88.32  | 82.47  |
