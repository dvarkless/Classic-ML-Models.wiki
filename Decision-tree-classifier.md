# DecisionTreeClassifier
The model of the Decision tree.

A binary classification model learning with a teacher. Checks the input data
according to several criteria and gives a response based on criteria verification.

The nodes of the tree are generated based on the *Gini coefficient* (CART algorithm).
The node divides the dataset based on this question in such a way that the resulting
the halves of the dataset are obtained as homogeneous as possible. Next for the two halves
new nodes are generated recursively and so on until parts of the datasets become
completely homogeneous. In this case, sheets are generated in these places.

### Parameters:
`data_converter`: function - function-converter for input data
`sample_len`: int - number of questions to choose from. Bigger - more precise and slower
`num_classes`: int - number of classes for multiclass classification
`min_samples`: int - returns for small while tree building then dataset is less
or equal to this number (pre-pruning)  
`max_depth`: int - maximum depth of tree, return leafs then exceeded (pre-prunning)
`tree_type`: str - Tree type chosen from ('binary', 'multilabel_ovr', 'multilabel_ovr')

# Other related classes
## Leaf
Contains a mean answer for the passed data

Can be converted into a string repr
## Question
A class containing information about the node of the Decision Tree.

When called, the nodes below along the tree are recursively called.
The left branch is called if the node responded negatively to the received data, or
the right branch is called if it responded positively.

When converted to a string, it displays all the useful information contained in the node.