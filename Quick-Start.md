# FreeEed Quick Start

## 1.) Installation
Download the binary and install it:https://s3.amazonaws.com/shmsoft/SHMcloud.zip
The archive is password protected. Please get your code from FreeEed-key@shmsoft.com

## 2.) Run the application
* Double click on the shmcloud_player.bat

## 3.) Process your data

* Create your project
* Add your local folders/remote files
* Stage the data: Process -> Stage
* Process it locally: Process -> Process Locally

## 4.) See the results
* Open the output folder: Review -> Open output folder
* Check the metadata.txt files, containing all processed documents and their metadata
* The native zip, containing the original native files been processed

## 5.) View results with Solr
* Install Solr 4: http://archive.apache.org/dist/lucene/solr/4.0.0/apache-solr-4.0.0.zip
* Configure Solr for FreeEed: Copy the folder <freeed installation dir>/config/solr/shmcloud to <solr installation dir>/example/solr
* Run Solr: <solr installation dir>/example/start.bat
* Configure FreeEed to upload to Solr: Edit -> Project Settings -> Search -> Prepare Solr Search
* Check Solr endpoint configuration: Settings -> Program Settings
* Do Process Locally again
* Check Solr documents under Solr, something like: http://localhost:8983/solr/admin

## 6.) Process your data on Amazon
* Create your Amazon account
* Setup S3: AWS -> S3 Setup - please provide the details.
* Setup EC2: AWS -> EC2 Setup. You have to provide your key pair name, security group and your PEM certificate to access the machine.
* Start your own cluster: AWS -> Cluster control. Wait until you got "Ready" message.
* Start your Amazon processing by clicking on AWS -> Process on Amazon
* Once the processing is ready, check your results: Review -> Open output folder
* For more details, please check this document: https://docs.google.com/a/shmsoft.com/document/d/1EgPhmEZCrS3iCvgDyouSviTPqHhv-xXV3A71JgYEnjM/edit