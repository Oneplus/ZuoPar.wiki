## Feature Template

I use the templates in Choi and McCallum (2013), which is rich in context features and morphological features.

## Experiments

I perform an extensive set of experiments on the CoNLL2006 and CoNLL2009 data set.
Since the CoNLL2006 data is lack of development set, I set 25 as the number of iteration.
The learning algorithm I use is averaged perceptron.

CoNLL2006 experiment result:

|Language  |Test.UAS|Test.LAS|
|----------|--------|--------|
|Arabic    |79.44   |68.78   |
|Bulgarian |        |        |
|Czech     |        |        |
|Danish    |91.46   |87.03   |
|Dutch[1]  |84.35   |81.21   |
|German    |        |        |
|Japanese  |93.76   |92.14   |
|Portuguese|92.31   |88.70   |
|Slovene   |85.01   |76.72   |
|Spanish   |        |        |
|Swedish   |91.16   |85.70   |
|Turkish   |76.48   |66.20   |
|Average   |        |        |

**NOTE**: [1] Form in the Dutch data set includes multiple words. The multiple words form is tagged as UMW.