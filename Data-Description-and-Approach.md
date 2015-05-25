# Real Time detection of Symptoms of illness in Toronto using tweets
***

## Introduction

Analyze twitter data for sentiment analysis; e.g., classify tweets to medical and non-medical tweets and then identify health issues in different regions. 
First provide the context of the problem and then state the problem (your main research question). Second, write briefly that what are you proposing to solve this problem (don’t write details of the solution here). (You can use part of your abstract here)

## Dataset
Give the description of the dataset that you are using along with the individual attributes you will or will not use in your analysis. Also mention the source of the dataset (where did you get it from). In case the data is curated and created by you please explain the details. Descriptive statistics of the attributes and datasets can also be provided here.

## The schema for a tweet
```
root
 |-- _corrupt_record: string (nullable = true)
 |-- contributors: string (nullable = true)
 |-- coordinates: struct (nullable = true)
 |    |-- coordinates: array (nullable = true)
 |    |    |-- element: double (containsNull = true)
 |    |-- type: string (nullable = true)
 |-- created_at: string (nullable = true)
 |-- entities: struct (nullable = true)
 |    |-- hashtags: array (nullable = true)
 |    |    |-- element: struct (containsNull = true)
 |    |    |    |-- indices: array (nullable = true)
 |    |    |    |    |-- element: long (containsNull = true)
 |    |    |    |-- text: string (nullable = true)
 |    |-- media: array (nullable = true)
 |    |    |-- element: struct (containsNull = true)
 |    |    |    |-- display_url: string (nullable = true)
 |    |    |    |-- expanded_url: string (nullable = true)
 |    |    |    |-- id: long (nullable = true)
 |    |    |    |-- id_str: string (nullable = true)
 |    |    |    |-- indices: array (nullable = true)
```


## Approach
First, create a block diagram for the steps of your approach to clearly provide an overview. For example, if you first scrapped twitter, second applied NLP techniques to extract keywords, third labelled the tweets as positive and negative using a set of keywords, and fourth build a classifier, then you should create a box for each of the steps with arrows connecting one step to the next one. A sample block diagram is shown below.


![Approach](https://docs.google.com/drawings/d/1kuRUHdPp4Ac_jtW6dYYsvVFJ2deYVPFQiXF1xMH-R4g/pub?w=1440&h=769)

## Training of Classifier

1. Collect tweets 
   * In this phase a python application will be developed to stream and store about 4 Gigabyte of geo bounded tweets. Only tweets that originate within Toronto will be collected. 
   * The collected tweets will be store in there raw form in and hadoop cluster. 

2. Exploratory Data Analysis
   * Apache spark will then be used to perform exploratory data analysis on the collected tweets. The objective of this exercise will be to understand the structure and characteristics of the data. 

3. Clean and Transform the data
   * A reusable spark app will be written, to clean and transform the data.The following transformation will be done: 
     * Tokenization.
     * Stemming 
     * Hashing 
 
4. Store Transformed data in HDFS. 
5. Features creation. 
   * A spark app will be written, that retrieves the data from HDFS and use it to generate features to be  used by the classifier. 

6. Train a text classifier
   * The features created in 5 along with data symptom data scraped from wikipedia, will be used as training input to generate a text classification model for the twitter data. 
   * The classifier will automatically label tweets as symptom or no symptom. 
   * The parameters for the classifier will be stored in hdfs for later access. 

7. Create Kafka Twitter Producer
   * This will producer will be used to connect to the twitter stream. It will generate a message whenever a new tweet arrives. This message will contain the tweet. The message that is generated can be consumed by multiple consumers. 

8. Consume and classify tweet. 
   * A spark app will be written that consumes, transforms , generate features and classify the incoming tweet message received from the module in 7. This app will reuse the classifier created in [6]. The tweet will classified as a symptom or non-symptom.  

9. Send Classification to Dashboard.
   * The spark app from [8] will send the classification to a dashboard application. This dashboard will be composed of a map of Toronto and other charts. The function of the dashboard will be to visualize the location and count of illness and other metrics in near real time.
 
 
    
   
     
   
