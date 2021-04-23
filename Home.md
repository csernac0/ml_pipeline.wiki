# Pipeline description

This project contains the needed classes to run a machine learning pipeline. The involved components are:

* Login Kaggle API - `credentials.py`
* Data extraction - `extraction.py`
* Data processing -  `processing.py`
* Model training - `training.py`
* Model evaluation - `evaluation.py`

The modules are programmed in classes which facilitates code reuse. For example, in this project two pipelines were created, one for training and the other for individual observation evaluation, both pipelines use the same functions except that the second one is given the id of the observation to be evaluated as a parameter.


## Folder structure 

```bash
$ tree
.
├── README.md
├── data
│   ├── README.md
│   ├── df_processed_test.csv # created after processing step
│   ├── df_processed_train.csv # created after processing step
│   └── train.csv # created during the extraction step
├── index_ml_pipeline.py # main pipeline 
├── individual_pred_pipeline.py # individual eval pipeline
├── obj
│   ├── README.md
│   ├── encode_categorical.p # encoding model for categorical, single prediction pipeline will use it 
                             # generated during the processing step
│   ├── impute_numerical.p # impute model for numerical (nan values)
│   ├── model.p # model created during train step
│   ├── test_metrics.csv # metrics on the test set using model.p 
│   └── train_metrics.csv # metrics on the train set using model.p
├── requirements.txt # libraries for python 3.8
└── src
    ├── credentials.py # create a kaggle required credentials file in ~/.kaggle/kaggle.json
    ├── eval.py # evaluate model in a test set
    ├── extraction.py # download kaggle competition files
    ├── processing.py # data preprocessing (categorical treatment, numerical imputation, split set)
    └── train.py # train model
```