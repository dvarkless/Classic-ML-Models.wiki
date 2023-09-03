
# ModelRunner:
The class is designed to conveniently run machine learning models.

Its features:
- Creation of model instances with parameters set via the dictionary
and their launch via methods `.fit()` and `.predict().`
- Output of the progress scale and execution time of model methods
- Output of various metrics
- Launch of a single model with a combination of different parameters
use case:
```
>>> defaults = {'lr': 0.01, 'epochs': 100}
>>> runner_inst = ModelRunner(ModelClass, timer=True, defaults=defaults, metrics=[accuracy])
>>> runner_inst.run(training_data, eval_input, eval_answers, params={'lr': [0.001, 0.005], 'batch_size':[100],})
```
### Parameters:
`model_class` - Class of your model (not instance), all parameters should be passed through `**kwargs`
`defaults`: dict - default `kwargs` for your model
`metrics`: list - list of functions, they must take only two positional args: `foo(preds, answers)`

## Method `run()` 
Start checking models with the specified data and parameters.

The iterable parameters are set in the params dictionary as:
```python
params = {
     'lr': [1,2,3,4],
     'epochs': [100, 200]
}
```
The number of verification steps in this case also depends on the method of combination

### Parameters:
- When `one_vs_one=True`, all available parameters are combined with each other
with a friend, in this example, 8 steps are obtained
- When `one_vs_one=False`, the parameters are taken by columns, while
if there are not enough values in some list, then its last one is taken
the value in the list. In this example, 4 steps are obtained
inputs:  
`train` - training dataset, first column is answer labels  
`eval_input` - evaluation dataset without answers  
`eval_answers` - answer array in the same order as eval_input `size = (1, N)`  
`params` - dict consisted of lists of the iterated parameters.
every value must be a list, even singular vals
`one_vs_one` - parameters combination method, True is One vertus One;
False is columswise combination.  