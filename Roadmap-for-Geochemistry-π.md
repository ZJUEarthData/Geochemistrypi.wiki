# v0.7.0 -> v0.8.0 🎯
+ CLI Pipeline
    - [ ] New Mode
        - Time Series Analysis with statistical resampling🌟
    - [ ] New algorithms
        - ~~AdaBoost algorithm in classification mode~~
        - AdaBoost algorithm in regression mode
        - Spectral Cluster in clustering mode
        - OPTICS in clustering mode
    - [ ] New application functions
        - Clustering from K=2 to K=10 automatically for the clustering algorithm
    - [ ] Refactoring
        - Allow users to submit batch processing file
        - ~~Use enum class to replace the comparability of string value~~
        - Use @property to access and set instance's data
    - [ ] Bugs
        - Exception of GenericUnivariate Selection in feature selection section
        - Issues of the new constructed features from the second one onwards
        - Issue of running SVR with automl 
        - Issue of running Decision Tree with automl 

+ Documentation
    - [ ] Add the details of the hyperparameters in automl
    - [ ] Add the basic use of sphinx framework
    - [x] Videos
        - ~~Geochemistry π v0.7.0 Introduction Video~~
        - ~~Geochemistry π v0.7.0 for Regression Demo~~ 
        - ~~Geochemistry π v0.7.0 for Classification Demo~~ 
        - ~~Geochemistry π - Installation Guide via EXE File~~

+ Web Development
    - [ ] Terminal simulation demo in online documentation website

+ Thermodynamic Modeling
    - [ ] Sulfur solubility
    - [ ] Fsolve

+ Testing
    - [ ] Exhaust all options automatically


# v0.6.0 -> v0.7.0 🏆

+ CLI Pipeline
    - [x] New algorithms
        - ~~Local outlier factor algorithm in anomaly detection mode~~🌟
        - ~~Mean shift algorithm in clustering mode~~
    - [x] New application functions
        - ~~Precision-recall vs. threshold diagram in classification mode~~🌟
    - [x] New features
        - ~~Customized mean normalization~~🌟
        - ~~Reading data file from desktop~~🌟
        - ~~Unique identifier in the output data~~🌟
    - [x] Installation 
        - ~~Silence of dependency downloading when first launching~~
        - ~~Download geopi by one-click via .exe~~🌟

+ Documentation
    - [x] ~~Rewrite *Add New Model to Framework*~~
    - [x] ~~Rewrite *Regression Model example*~~
    - [x] ~~Fix the warnings and errors when compiling docs using sphinx~~ 
    - [x] ~~Add testing procedure~~
    - [x] ~~Add the encapsulation and download of .exe~~

+ Web Development 
    - [x] ~~Launch chatbot for online docs~~🌟
    - [x] UI
        - ~~Product page~~
        - ~~Introduction page~~
    - [x] Frontend
        - ~~Setup frontend code in Zhejiang University cloud~~
        - ~~Introduction page~~
    - [x] Backend
        - ~~Research and demo the CLI product in web portal~~
 

# v0.5.0 -> v0.6.0 🏆
+ Web Development 
    - [x] ~~Single sign-on via DDE~~
    - [x] ~~UI design~~
        - ~~Draft of training pipeline~~
        - ~~Figma version~~
    - [x] ~~Web Page~~
        - ~~Main Page~~
        - ~~Introduction Page~~
        - Product Page
    - [x] ~~Storage Research - SQLAlchemyStore and FilesystemStore~~
        - ~~Object Storage Service via Alibaba Cloud~~
        - ~~MySQL via Alibaba Cloud~~
    - [x] ~~MLflow Integration~~
        - ~~MLflow YML file error~~
        - ~~Management of multiple users' resource using OSS and MySQL~~
    - [x] ~~CI/CD~~
        - ~~Code formatting of js code is controlled by frontend~~

+ Pipeline
    - [x] ~~The storage of the predicted value of the training data~~
    - [x] ~~Optimization of the loading of built-in application data~~
    - [x] ~~Dropping rows with missing values in selected column~~
    - [x] ~~Summary directory for all result~~
    - [x] ~~Prediction for the training set~~
    - [x] Algorithm
        - ~~Abnormal detection~~
            - ~~Isolation forest algorithm addition~~
        - ~~Decomposition~~
            - ~~2d scatter_diagram~~
            - ~~Heatmap diagram~~
            - ~~Contour diagram~~
        - ~~Regression~~
            - ~~Formula showing error fix in linear regression~~
            - ~~Ridge regression addition~~
        - ~~Clustering~~
            - ~~Affinity propagation addition~~

+ Documentation
    - [x] ~~Make developer-related documents~~
        - ~~Append the corresponding operations on Windows in the developer section~~
    - [x] ~~Mind map of all options~~
    - [x] ~~Online docs layout mismatch~~
    - [x] ~~add citation info~~
    - [x] ~~update installation manual~~
    - [x] ~~update clustering algorithm example~~
    - [x] ~~add abnormal detection example~~


# v0.4.0 -> v0.5.0 🏆
+ Pipeline
    - [x] ~~Missing value process section~~
        - ~~provide three ways to deal with missing values~~
           - ~~Keep the missing values. Subsequently, only the models that support missing values are available.~~
           - ~~Drop the rows with missing values~~
           - ~~Impute the missing values with one of the imputation techniques.~~
    - [x] ~~Fixed random state for all models~~

+ Algorithm & Function
    - [x] ~~Clustering & Decomposition~~
        - ~~more common application functions~~
    - [x] ~~New algorithm~~
        - ~~Bayesian ridge regression~~
        - ~~Agglomerative clustering~~

+ Documentation
    - [x] ~~Make developer-related documents~~
        - ~~Algorithm addition procedure~~
        - ~~functionality addition procedure~~

+ Video
    - [x] ~~Machine Learning Lifecycle management~~


# v0.3.0 -> v0.4.0 🏆
+ Access Layer
    - [x] ~~Encapsulate a `.exe` software version~~

+ Core Components
    - [x] ~~Model inference in customized ML pipeline (CLI version) by transform pipeline~~

+ Documentation
    - [x] ~~Make design diagrams of the whole project~~
       
+ Pipeline
    - [x] ~~Feature selection~~
    - [x] ~~CSV data file import~~
    - [x] ~~Data selection function with null, space and Chinese parentheses dection functionality~~
    - [x] ~~Feature scaling for unsupervised learning~~
    - [x] ~~Built-in inference dataset loading~~

+ Algorithm 
    - [x] ~~New algorithm~~
        - ~~KNN classification~~
        - ~~SGD classification~~
        - ~~Gradient Boosting classification~~
        - ~~SGD regression~~
        - ~~Elastic Net Regression~~
    - [x] ~~Classification~~
        - ~~Sample balance~~
        - ~~Labels customization~~
        - ~~Multi-class label and binary label training for all classification models~~
    - [x] ~~Decomposition~~
        - ~~Reduced data storage for all decomposition model~~
    - [x] ~~Clustering~~
        - ~~Silhouette score frequency diagram for all clustering model~~
        - ~~Two clustering model score for all clustering model~~

+ Enhancement
    - [x] ~~Lasso regression model with automatic parameter tuning functionality~~


# v0.2.1 -> v0.3.0 🏆
+ Functionality Building
    - [x] ~~Build T-SNE algorithm for decomposition section~~
    - [x] ~~Build advanced operation for feature engineering section~~
    - [x] ~~Build CLI command to activate offline server~~

+ Access Layer
    - [x] ~~Build up web portal template~~
        - ~~Login page~~
        - ~~Home page~~
    - [x] ~~Build up RESTful APIs template~~
        - ~~OAuth2 authorization~~
        - ~~SQLite database~~

+ ML Task Storage
    - [x] ~~Define and implement the schema to store metadata and artifact~~
        - ~~Schema specification - MLflow~~
        - ~~Implementation~~
            - ~~Scikit-learn & MLflow~~
            - ~~FLAML & MLflow~~
            - ~~Ray & MLflow~~
        - ~~Artifact~~
    - [x] ~~Formalize the local store format~~
        - ~~Data Store~~
        - ~~Image Store~~
        - ~~Model Store~~

+ Documentation
    - [x] ~~Migrate online document into organization repository~~
    - [x] ~~Optimize and integrate online documents~~
    - [x] ~~Optimize and resolve sphinx related problem~~
    - [x] ~~Make developer-related documents~~
        - ~~Git operation~~
        - ~~Local deployment~~
        - ~~Docker deployment~~
    - [x] ~~Make framework-related design drawing~~
        - ~~System architecture diagram~~
        - ~~Customized ML pipeline diagram~~
        - ~~Design pattern diagram~~
        - ~~Workflow class diagram~~
        - ~~Storage mechanism diagram~~
    - [x] ~~Algorithm & Function Progress Form~~

+ Optimization
    - [x] ~~Abstract core functionalities to simplify the pipeline~~
        - ~~Refactor four modes application functions~~
        - ~~Build up Mixin class~~
    - [x] ~~Regulate CI for Python and Typescript~~
    - [x] ~~Regulate environment variable management~~
    - [x] ~~Fix statistic analysis bug~~
    - [x] ~~Improve World Map Projection by using dynamical importing~~




    
 


