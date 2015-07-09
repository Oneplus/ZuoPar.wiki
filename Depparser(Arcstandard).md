## Feature Template and Experiment settings

Please refer to the [Arceager dependency parser](Depparser(Arceager))

### Result
I perform several experiments by varying the *learning algorithm*, *update strategy*, *multi-threaded* settings. This experimental result can be seen as a reflection on the performance.

|Parser|Learning Algorithm |Update strategy|Multi-threaded|Iter   |Dev.UAS|Test.UAS|Test.LAS|Speed|
|------|-------------------|---------------|--------------|-------|-------|--------|--------|-----|
|ZuoPar|Averaged Perceptron| early update  |False         |       |       |        |        |     |
|ZuoPar|Passive Aggressive | early update  |False         |  |  |   |   |     |
|ZuoPar|Averaged Perceptron| max-violation |False         |  |  |   |   |     |
|ZuoPar|Passive Aggressive | max-violation |False         |  |  |   |   |     |
|ZuoPar|Averaged Perceptron| early update  |16/batch      |  |  |   |   |     |
|ZuoPar|Passive Aggressive | early update  |16/batch      |       |       |        |        |     |
|ZuoPar|Averaged Perceptron| max-violation |16/batch      |       |       |        |        |     |
|ZuoPar|Passive Aggressive | max-violation |16/batch      |       |       |        |        |     |
