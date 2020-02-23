The dataset the application is going to use is the MIT_BIH database,containing 48 ECg records of different patients.<br/>
Each record has two files: the first one is a csv file, containing the registration of the modified-lead II (MLII) and one of V1,V2,V4 or V5, depending on the record ( both MLII and the Vs refers to a particular position in the body where the signal has been recorded) ; the second one is a txt file, containing in particular the number of the sample when the signal has been recorded and to which class the beat has been labeled.<br/>
The dataset is highly imbalanced: near a 90% of the beats belong to class N whereas the remaining 3%, 6% and 1% belong to the classes SVEB,VEB and F; the Q AAMI classes have been ignored given their basically non-existance.<br/>
The dataset has been splitted into Training and Testing (D1 and D2) following a schema division suggested in a paper:

```
Training (DS1): 101,106,108,109,112,114,115,116,118,119,122,124,201,203,205,207,208,209,215,220,223,230
```
```
Testing  (DS2): 100,103,105,111,113,117,121,123,200,202,210,212,213,219,221,222,228,231,232,233,234
```