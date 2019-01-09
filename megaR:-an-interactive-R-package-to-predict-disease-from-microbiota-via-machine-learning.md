Welcome to the megaR wiki!

An interactive machine learning interface for metagenomic analysis. The tool is available as RShiny app that one can run in any pc in R. 

----

**Pre-requisites:**

* R version
    * Download R (>3.4.0) version from CRAN.
    * Windows: https://cran.r-project.org/bin/windows/base/
    * Mac OS X: https://cran.r-project.org/bin/macosx/
    * Linux: https://cran.r-project.org/bin/linux/

* Libraries
    * shiny; shinythemes; shinydashboard; randomForest; stringr; 
    * plyr; ggplot2; RColorBrewer; biomformat

----

Machine learning has been a very interesting field which has been utilized in many fields from biomedical imaging to business analytics. Machine learning is stipulated to be a strong tool for diagnostics and even for determining therapeutics in future as we move to personalized medicine. 

MegaR provides an unprecedented opportunity to develop  machine learning models from metagenomic data available publicly as well as to perform do classification of data based on the optimal model we developed. Currently megaR can handle input from metaphlan and develop random forest models and do the prediction. 

The general workflow is mentioned below.

[[https://github.com/BioHPC/megaR/blob/mega-R/screenshot/Interface.png]]

**Data Input**

The data taken by megaR is either OTU table from Metaphlan or biom file from qiime.
After the data is uploaded, the contents of the data is displayed under the data tab.

[[https://github.com/BioHPC/megaR/blob/mega-R/screenshot/data_upload.png]]
[[https://github.com/BioHPC/megaR/blob/mega-R/screenshot/QIIME_input.png]]

**Data Preprocessing**

In order to preprocess the data, click preprocess tab and select appropriate taxonomic level information to use for machine learning. The slider bar can be adjusted to select the percentage of sample that should include the threshold amount of presence in the data. Finally there is a choice for normalizing the data. After choosing either to normalize the data or not, the processed data that is ready for building machine learning models is seen under data tab.

[[https://github.com/BioHPC/megaR/blob/mega-R/screenshot/Preprocess.png]]

**Model Development**

Select appropriate machine learning model for classification. Currently only Random Forest models is available. 

Upload the metadata that contain information about the sample.The metadata should be tab separated files with rows containing sample ids and columns containing the other information like class that each sample belongs to. The sample id in the metadata must match exactly to sample id in initial metaphlan/qiime files. Mention which column in metadata contain id that match with the initial metaphlan and qiime result and also the column where the class this sample are stored is mentioned. Then select the percentage of data that you want to use to train a model. One can use as much as 100% of the data but then there will be no test set to generate confusion matrix. The error rate of prediction during training an model is given by the plot under error rate while the error rate on test set can be estimated using confusion matrix generated under confusion Matrix tab. When more than two class are present, a class can be removed to increase accuracy. This also allows to remove control from the class category.

[[https://github.com/BioHPC/megaR/blob/mega-R/screenshot/Model%20building.png]]

**Prediction**

Finally, we can upload unknown test set and get the prediction on which category they fall into as a list. Unknown set must be biom file if model is developed from qiime data and merged metaphlan table if model is developed from the metaphlan data.

[[https://github.com/BioHPC/megaR/blob/mega-R/screenshot/Prediction.png]]