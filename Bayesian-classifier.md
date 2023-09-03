
# BayesianClassifier

A model of a Naive Bayesian classifier.
Uses Bayes' theorem to determine the class of a point in space:  
`P(Y | a0, a1, ... an) = (P(Y) * P(a0, a1, ... an | Y)) / P(a0, a1, ... an)`
where:
- `P()` - probability
- `Y` - model's answer (0 или 1)
- `a0, a1, ... an` - model's parameters

For multiclass classification in this case, the Y value is represented as 
vectors `Y = (Y1, Y2... Ym)`. The highest probability in
the vector is chosen as the answer.

To correctly calculate the probabilities of the parameters, the input values must be equal to
0 or 1

### Parameters:
`num_classes`: int - number of classes in the dataset