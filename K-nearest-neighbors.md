# KnnModel
The model classifies data using the k nearest neighbors algorithm.

During training, it remembers the training data.
When predicting, outputs the class of the nearest point for the transmitted points from the training data array.

### parameters:
`data_converter` - function-converter for input data  
`k` - number of neighbors
