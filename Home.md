Welcome to the tbfm_analysis wiki!

# Overview
The tbfm_analysis repository is geared toward helping users make sense of the publicly available FAA data from the Time Based Flow Management (TBFM) system. To use many of these tools, it is assumed the user has acquired access to the SWIM Cloud Distribution Service (SCDS) and downloaded sizeable data archives into manageable file sizes (e.g. one hour archives). This work was initially developed as part of a Penn State data science capstone project.

# Obtaining Data
Access to SWIM data can be obtained after an onboarding process that is described here: https://www.faa.gov/air_traffic/technology/swim/products/get_connected/. As stated on the SWIM SCDS page, this data is available to the public, however, it requires the consumer to set up the infrastructure required to process the raw messages and store them for use. There are a growing set of open source tools that will allow you to accomplish this task, but for this work it is presumed you have already accomplished that step.

# Data Mundging Challenges
The process of taking the raw TBFM SWIM and transforming it into usable data for analytics was a non-trivial that involved multiple steps. It was useful to separate this process into multiple steps to allow validation and quality checks at each phase. It is also useful to store a more derived summary of this data so the user can winnow down the dataset they require for more advanced analysis.

# Getting Set Up  
The language used to perform the parsing was python 3. A recent version of Anaconda is recommended for this processing. Anaconda can be freely download at https://www.anaconda.com/distribution/. Some non-native imports are required to execute this source (e.g. beautifulsoup). If so, you can use “conda install <package>” from the command line to identify all the dependencies and download the required packages on your local system. In some circumstances you may need to use "pip install <package>".

# Processing Overview

The processing steps required to take the raw input, filter on desired messages, transform the incoming XML messages into a single CSV summary record for the entire day were divided into three major steps. Each step leverages a python script as described in this section.

## Flattening the XML into CSV

**Usage**: python TBFM_XML_flatten_to_CSV.py <input directory> --outdir <output directory>

If the output directory is omitted, the files will be written to the local directory
This python script takes the raw TBFM SWIM XML messages, pulls out a subset of messages that are used to describe specific flights that are a part of the system (“AIR” messages) and stores the output in a CSV format for later processing.

## Creating a Summary Dataset 
To create a summary dataset from the individual flight messages, it is assumed that the prior step flattening step has been completed.

**Usage**: python create_daily_TBFM_summary.py <input directory> <target_date> --outdir <output directory>

If the output directory is omitted, the files will be written to the local directory
The target date parameter takes the format “20191101”.
This python script consolidates message information by overwriting the latest information in a single record that is printed once the entire day has been parsed. This uses the flights id, tmaid, origin airport and destination airport for unique identification. In addition to keeping the latest information in each record, a few other attributes are computed that give insights into changes to the 'std' value.

## Create a Dataset from the Summary
There are many different uses of the FAA's TBFM system in operations. Certain data elements are populated only in certain modes of operation. The purpose of this next script is to provide a couple of examples that help illustrate how to consume the daily summary and create a targeted dataset (for later analysis).

**Usage**: python create_tbfm_dataset_from_summary.py <input directory> --outdir <output directory>

If the output directory is omitted, the files will be written to the local directory.
This python script ingests the step2 output discussed above into a pandas dataframe, winnows down the dataset to a subset of the overall records that are used for later analysis. 


