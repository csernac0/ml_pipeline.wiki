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
├── individual_pred_pipeline.py # created after processing step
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
    ├── credentials.py # create a required file 
    ├── eval.py # create 
    ├── extraction.py # 
    ├── processing.py
    └── train.py
```