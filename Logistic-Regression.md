# MultilogRegression
A model of multinomial logistic regression.
  
The principle of operation:
1. The training sample is divided into mini samples randomly, the calculation takes place answers according to the formula:
```
y[N, n_classes] = softmax(X[N, n_input] @ theta[n_input, n_classes])
```
where: 
- N is the number of values in the sample,
- n_classes - the number of classes in the response
- n_input - dimension of the input vector
2. Next, the coefficients of the model (model.params) are minimized using gradient descent.
### parameters:
`data_converter` - function-converter for input data
`shift_column`: bool - use a column of constants to act as additive
for folmula: `wx_1 + wx_2 .... + wx_n + b = Y`  
`normalization`: bool - use normalization for input values
`num_classes`: int - number of classes in dataset
`learning_rate`: float - how fast model will fit
`batch_size`: int - size of mini-datasets to process while fitting. helps avoid overfitting
`epochs`: int - count of gradient descent steps for whole dataset
`reg`: str, function - regularization function (l1 or l2)
- Optional:
`reg_w`: float - regularization coefficient
