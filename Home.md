# **ImaGene Workflow**

## ImaGene's workflow consists of following functions:
1. Python main
2. Process
3. Read_dataset
4. Preprocessing
5. Correlation
6. Splitdata
7. Normal_dataframe
8. BuildModel
9. Evaluate


### 1. Python main:
[main](https://github.com/skr1/Imagene/blob/f093441aad25e8dbb13f33cfd0523ce74cb6a3de/Imagene_v2_2.py#L1101)

This function is the main entry point for Python that intakes the data, label, config.ini, model and prediction_out as files. The data and label are in .csv format sharing a common ID column (examples in supplementary files on github: IBC and HNSCC radiomics and gene fpkm CSVs). The config.ini file consists of several user defined parameters such as: model type, mode (Train, validate or predict), test data size (for train-test split in case of Train mode), scoring, K-fold cross validation splitter, normalization method, p-value adjustment method, correlation method, correlation co-efficient threshold and other model hyperparameters. Example of a config file is on github: config_IBC_LR.ini (meant for training of a Linear Regression model for IBC case).

The model (.pkl) and prediction_out arguments are need not be specified for "Train" mode but for "validate" and "predict" mode. "Train" mode generates a model.pkl while "validate" and "predict" uses that model for validation and prediction respectively. Note that "testing" is the part of "Train" mode. The mode is set in config.ini as stated above.

Note that when you operate ImaGene through the web platform (www.imagene.pgxguide.org) as opposed to the command-line-interface on linux/mac using the docker container, you need not use any config.ini as the platform automatically generates such config based on the parameter-values users select on the web-platform for the respective experiment/run.

The main function calls process function two times: 1) With FeatureSelection flag set to "0" where the regular workflow of correlations and model training and testing executes, 2) With that flag set to "1", where the correlation step is skipped completely and the model's training and testing executes considering the features selected using Correlation weights or feature importances obtained from initial training of the Regression or DecisionTree based models respectively (per model type selected by user in the config).
Note that FeatureSelection run with its flag set to "1" only executes for when the mode set to "Train" and when gridsearch set to "False" (to not over-complicate the model's training).

The results without feature selection gets stored in the main run directory whereas those with feature selection gets stored in a sub-directory named/prefixed as "FeatureSelection".

### 2. Process
[process](https://github.com/skr1/Imagene/blob/f093441aad25e8dbb13f33cfd0523ce74cb6a3de/Imagene_v2_2.py#L884)

The process function entails the entire process starting from training through testing and validation per the modes of operation specified by user. It starts with reading the data and label CSVs, preprocessing them to check for matching sample IDs across files and removing any feature columns having NaN values in one or more cells, calls correlations between data and label features (when mode set to "Train"), calls Preprocessing, splitdata for train-test split ("Train" mode), BuildModel (to build a model with or without gridsearch depending on gridsearch set True or False by the user), conducts validation (in "validate" mode) and prediction (in "predict" mode). As it goes through each step (aka function-calls) an html-based Report gets constructed (pdf convertible later).

### 3. Read_dataset
[read_dataset](https://github.com/skr1/Imagene/blob/f093441aad25e8dbb13f33cfd0523ce74cb6a3de/Imagene_v2_2.py#L174)

Reads datasets (for both data and labels as called by process function) and converts each to a pandas dataframe.

### 4. Preprocessing
[preprocessing](https://github.com/skr1/Imagene/blob/f093441aad25e8dbb13f33cfd0523ce74cb6a3de/Imagene_v2_2.py#L225)

Conducts preprocessing of data and label dataframes to check SampleID concordance across both and eliminates feature columns containing 'nan' value in one or more than one cells.

### 5. Correlation
[Correlation](https://github.com/skr1/Imagene/blob/f093441aad25e8dbb13f33cfd0523ce74cb6a3de/Imagene_v2_2.py#L70)

Conduct correlations for the given data and label features depending on the correlation method (aka pearson or spearman) and correlation co-efficient threshold chosen by user. Returns significantly (p_adjust<0.05) correlated features. Users have option to select the method used to adjust p-values in the config. Correlation-plots get casted on the Report.

## 6. Splitdata
[splitdata](https://github.com/skr1/Imagene/blob/f093441aad25e8dbb13f33cfd0523ce74cb6a3de/Imagene_v2_2.py#L289)

Splits data (and labels) into train and test sets and calls normalization for each of those tests depending on the normalization method set by user in the config. Returns normalized train and test data and labels.

## 7. Normal_dataframe












