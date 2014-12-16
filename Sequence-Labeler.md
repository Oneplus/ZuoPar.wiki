# Sequence Labeler
It takes the same input with CRFSuite and perform 1-order sequence labeling.

# Chunking
## Experimental Settings

### Features
The feature templates in CRFSuite is adopted and CoNLL2000 Chunking shared-task data is used as training and testing data. Since development set was not provided in this shared-task, 5 is manually set as the iteration time.

### Results
```
processed 47377 tokens with 23852 phrases; found: 23835 phrases; correct: 22274.
accuracy:  95.85%; precision:  93.45%; recall:  93.38%; FB1:  93.42
             ADJP: precision:  80.30%; recall:  72.60%; FB1:  76.26  396
             ADVP: precision:  81.33%; recall:  80.48%; FB1:  80.91  857
            CONJP: precision:  71.43%; recall:  55.56%; FB1:  62.50  7
             INTJ: precision: 100.00%; recall:  50.00%; FB1:  66.67  1
              LST: precision:   0.00%; recall:   0.00%; FB1:   0.00  0
               NP: precision:  93.87%; recall:  93.83%; FB1:  93.85  12417
               PP: precision:  96.67%; recall:  97.67%; FB1:  97.17  4861
              PRT: precision:  79.59%; recall:  73.58%; FB1:  76.47  98
             SBAR: precision:  86.80%; recall:  83.55%; FB1:  85.14  515
               VP: precision:  93.38%; recall:  93.88%; FB1:  93.63  4683
```