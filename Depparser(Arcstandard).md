## Facilities

- `./bin/depparser_arcstandard`
- `./bin/depparser_arcstandard_greedy`

## Feature Template and Settings

Please refer to the [Arceager dependency parser](Depparser(Arceager))

## Experiment

### b/64 Result

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter   |Dev.UAS|Test.UAS|Test.LAS|
|------|-------------------|---------------|--------------|-------|-------|--------|--------|
|ZuoPar|Averaged Perceptron| early update  |False         | 27/30 | 92.97 | 92.54  | 91.49 |
|ZuoPar|Passive Aggressive | early update  |False         | 24/30 | 92.95 | 92.48  | 91.41 |
|ZuoPar|Averaged Perceptron| max-violation |False         | 8/30 | 92.70 | 92.39 | 91.32 |
|ZuoPar|Passive Aggressive | max-violation |False         | 8/30 | 92.65 | 92.38 | 91.28 |
|ZuoPar|Averaged Perceptron| early update  |16/batch      |  |  |   |   |
|ZuoPar|Passive Aggressive | early update  |16/batch      |       |       |        |        |
|ZuoPar|Averaged Perceptron| max-violation |16/batch      |       |       |        |        |
|ZuoPar|Passive Aggressive | max-violation |16/batch      |       |       |        |        |

### b/1 Result

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter   |Dev.UAS|Test.UAS|Test.LAS|
|------|-------------------|---------------|--------------|-------|-------|--------|--------|
|ZuoPar|Averaged Perceptron| early update  |False         | 22/50 | 87.85 | 87.43  | 86.19  |
|ZuoPar|Passive Aggressive | early update  |False         | 30/50 | 87.47 | 87.23  | 85.92  |

### Greedy Result

|Parser|Learning Algorithm |Iter   |Dev.UAS|Test.UAS|Test.LAS|
|------|-------------------|-------|-------|--------|--------|
|ZuoPar|Averaged Perceptron|  3/15 | 87.76 |  87.34 |  86.13 |
