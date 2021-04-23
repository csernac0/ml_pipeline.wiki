![](https://github.com/csernac0/ml_pipeline/blob/main/img/flow_diagram.jpeg)

# Folder structure 

```bash
$ tree
.
├── README.md
├── data
│   ├── README.md
│   ├── df_processed_test.csv # created after processing step
│   ├── df_processed_train.csv # created after processing step
│   └── train.csv # created during extraction step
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