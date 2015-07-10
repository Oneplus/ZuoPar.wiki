## Feature Template and Settings

Please refer to the [Arceager dependency parser](Depparser(Arceager))

## Experiment

### b/64 Result

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter   |Dev.UAS|Test.UAS|Test.LAS|
|------|-------------------|---------------|--------------|-------|-------|--------|--------|
|ZuoPar|Averaged Perceptron| early update  |False         | 30/30 | 92.67 | 92.15  | 91.03  |
|ZuoPar|Passive Aggressive | early update  |False         | 21/30 | 92.51 | 92.17  | 91.06  |
|ZuoPar|Averaged Perceptron| max-violation |False         |  |  |   |   |
|ZuoPar|Passive Aggressive | max-violation |False         |  |  |   |   |
|ZuoPar|Averaged Perceptron| early update  |16/batch      |  |  |   |   |
|ZuoPar|Passive Aggressive | early update  |16/batch      |       |       |        |        |
|ZuoPar|Averaged Perceptron| max-violation |16/batch      |       |       |        |        |
|ZuoPar|Passive Aggressive | max-violation |16/batch      |       |       |        |        |

### b/1 Result

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter   |Dev.UAS|Test.UAS|Test.LAS|
|------|-------------------|---------------|--------------|-------|-------|--------|--------|
|ZuoPar|Averaged Perceptron| early update  |False         | 34/50 | 87.39 | 86.82  | 85.45  |
|ZuoPar|Passive Aggressive | early update  |False         | 23/50 | 87.28 | 86.59  | 85.21  |
