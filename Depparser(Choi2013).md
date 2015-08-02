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

|Language  |Test.UAS(b=64)|Test.LAS(b=64)|Test.UAS(greedy)|Test.LAS(greedy)|
|----------|--------------|--------------|----------------|----------------|
|Arabic    | 79.86   | 69.16   | 77.29 | 66.75 |
|Bulgarian | 93.06   | 89.11   | 89.97 | 85.90 |
|Czech     |         |         | 83.16 | 78.00 |
|Danish    | 91.58   | 87.35   | 88.16 | 83.21 |
|Dutch[1]  | 84.49   | 81.65   | 75.23 | 70.87 |
|German    |         |         | 89.24 | 87.16 |
|Japanese  | 93.38   | 92.02   | 91.82 | 90.23 |
|Portuguese| 92.45   | 88.76   | 90.04 | 86.40 |
|Slovene   | 85.11   | 76.00   | 76.70 | 68.98 |
|Spanish   | 87.62   | 84.81   | 83.71 | 80.30 |
|Swedish   | 91.58   | 86.02   | 89.17 | 83.91 |
|Turkish   | 76.60   | 66.36   | 73.75 | 63.11 |
|Average   |         |         | 84.02 | 78.74 |

**NOTE**: [1] Form in the Dutch data set includes multiple words. The multiple words form is tagged as UMW.

### CoNLL2009
As Bohnet note, the automatically predicted POS tag and morphological feature in the CoNLL 2009 data set is used.

|Language | Iter  |Dev.UAS|Test.UAS|Test.LAS|
|---------|-------|-------|--------|--------|
|German   | 24/25 | 90.70 | 90.84  | 88.44  |
|Czech    | 20/25 | 88.45 | 88.32  | 82.47  |
