Cross validation is a technique used in data mining in order to estimate the accuracy of a predictive mode in practice. In a prediction problem, a model is usually given a dataset of known data on which training is run(training set) and a dataset of unknown data against which the model is tested(called the validation dataset or training set).
The goal of cross-validation is to the test the model's ability to predict new data that was not used in estimating it.
In our application,it has been decided to apply a k-fold cross validation: the dataset,namely the 42 patients and therefore their relative beats and later on features,has been divided randomly into 6 fold;at each round of the iteration,a single fold has been selected as the testing set and the remaining 5 fold as training set, repeting the process until each fold has been used as training set.
At the end of each round various performance measures are computed and all of them, belonging the selected model, will be, at the end of the k-fold cross validation, all merged together in order to have an overall estimation of the prediction's ability of the model.

**Example** 

Dataset:
[100,101,102,103,104,105,106,107,108,109,111,112,113,114,115,116,117,118,119,121,122,123,124,200,201,202,203,205,207,208,209,210,212,213,214,215,217,219,220,221,222,223,228,231,232,233,234]

Folds:

1=[109,114,201,103,123,214,222,228]<br>
2=[101,102,115,118,208,215,230,113]<br>
3=[106,108,203,100,212,219,221,104]<br>
4=[119,124,207,220,223,105,231,107]<br>
5=[116,209,121,200,202,210,213,217]<br>
6=[112,122,205,111,117,232,233,234]<br>

1° Iteration

Training Set:
[101,102,106,108,112,115,116,118,119,122,124,203,205,207,208,209,215,220,223,230,100,105,111,113,117,121,200,202,210,212,213,219,221,231,232,233,234,104,107,217]<br>
Testing Set:
[109,114,201,103,123,214,222,228]

2° Iteration:

Training Set:
[106,108,109,112,114,116,119,122,124,201,203,205,207,209,220,223,100,103,105,111,117,121,123,200,202,210,212,213,214,219,221,222,228,231,232,233,234,104,107,217]<br>
Testing Set:
[101,102,115,118,208,215,230,113]

. . . . . . . 
