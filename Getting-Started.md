# Getting Started as a User
Currently, importing the library is not supported through any normal channels since it is fairly new and fresh. However, importing the library is still straight-forward. If you have a project directory you are working in, you can download the code into this directory:  
```
$ cd project_dir/
$ git clone https://github.com/JohnsonClayton/alexandria.git
```
Once the download is complete, you can import alexandria into your project using:
```python
import alexandria

# or

from alexandria import {object names}
```

There will be some dependencies required in order to use the library, however. I still have to make a way for the user to automatically check for the dependencies, however it will have to be manual for now. The required libraries are:  
 - numpy (data manipulation)
 - pandas (data manipulation *if that's what you are using*)
 - sklearn (machine learning implementations
 - tabulate (output)

Example code is provided below, using the `iris` multi-class dataset:  
```python 
from sklearn.datasets import load_iris

from experiments import Experiment

if __name__ == '__main__':
    #__package__ == 'alexandria'

    # Data preprocessing
    print('With sklearn DataBunch object...')
    iris = load_iris()
    X, y = iris.data, iris.target

    experiment = Experiment('iris example experiment', models=['rf', 'dt', 'ab', 'knn'], exp_type='classification')
    experiment.train(
        X, 
        y, 
        metrics=['acc', 'rec', 'prec'], 
        cv=True, 
        n_folds=10, 
        shuffle=True)
    experiment.summarizeMetrics()

    # Data preprocessing for dataframe object
    print('\nWith pandas DataFrame object...')
    iris_df = load_iris(as_frame=True).frame
    X = iris_df.loc[:, iris_df.columns != 'target']
    y = iris_df['target']

    experiment = Experiment('iris example experiment', models=['rf', 'dt', 'ab', 'knn'], exp_type='classification')
    experiment.train(
        X, 
        y, 
        metrics=['acc', 'rec', 'prec'], 
        cv=True, 
        n_folds=10, 
        shuffle=True)
    experiment.summarizeMetrics()
```
This code demonstrates usage for both DataBunch (`sklearn`) objects and DataFrame (`pandas`) objects. The output for both processes should be identical, and the output is presented below:  
```
With sklearn DataBunch object...
model    acc            rec            prec
-------  -------------  -------------  -------------
rf       0.9400±0.0467  0.9400±0.0467  0.9532±0.0341
dt       0.9400±0.0554  0.9400±0.0554  0.9542±0.0362
ab       0.9267±0.0554  0.9267±0.0554  0.9414±0.0447
knn      0.9533±0.0306  0.9533±0.0306  0.9611±0.0255

With pandas DataFrame object...
model    acc            rec            prec
-------  -------------  -------------  -------------
rf       0.9400±0.0467  0.9400±0.0467  0.9532±0.0341
dt       0.9400±0.0554  0.9400±0.0554  0.9542±0.0362
ab       0.9267±0.0554  0.9267±0.0554  0.9414±0.0447
knn      0.9533±0.0306  0.9533±0.0306  0.9611±0.0255
```