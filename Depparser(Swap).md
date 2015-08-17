## Feature Template
## Experiments


### CoNLL2006
Since the CoNLL2006 data is lack of development set, 25 is set as the number of iteration.Beam-Search and Greedy-Search are both used in docoding to compare .

#### Results

|Language  |Test.UAS(b=64)|Test.LAS(b=64)|Test.UAS(greedy)|Test.LAS(greedy)|
|----------|--------------|--------------|----------------|----------------|
|Arabic    | 79.94   | 68.50   | 78.62 | 66.99 |
|Bulgarian | 93.50   | 89.57   | 91.14 | 87.31 |
|Czech     | 90.34   | 84.40   | 86.88 | 80.76 |
|Danish    | 90.94   | 86.33   | 90.00 | 85.11 |
|Dutch[1]  | 87.09   | 82.99   | 81.83 | 78.45 |
|German    | 90.36   | 87.58   | 89.64 | 87.28 |
|Japanese  | 92.78   | 91.23   | 92.18 | 90.55 |
|Portuguese| 92.25   | 88.50   | 90.42 | 87.02 |
|Slovene   | 85.27   | 76.78   | 81.87 | 73.18 |
|Spanish   | 87.42   | 84.39   | 85.33 | 82.05 |
|Swedish   | 90.88   | 84.98   | 89.68 | 84.54 |
|Turkish   | 77.06   | 66.02   | 75.90 | 65.03 |
|Average   | 88.15   | 82.61   | 86.12 | 80.69 |

**NOTE**: [1] Form in the Dutch data set includes multiple words. The multiple words form is tagged as UMW.

