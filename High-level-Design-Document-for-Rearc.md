
Objective
This is high level design documentation for processing files and reports as mentioned in https://github.com/rearc-data/quest
Data pipeline design
 
<img width="748" alt="image" src="https://github.com/user-attachments/assets/a04d6a80-16dc-41a1-908c-75aa208abffe" />

Pipeline – 
Here I would like to propose above architecture
* Pipeline will be triggered daily by eventbridge
* S3 bucket landing location – Lambda function pulls data daily once from API
* for each file S3 will trigger SQS and SQS will trigger lambda function
* Lambda function will submit pyspark code to run on EMR serverless. I have read requirement part 3 needs to run on lambda function but in order to support future enhancements and scalability. I propose to use emr serverless. So, I have added notebook to run on emr serverless

Git repo :
https://github.com/dipal-sheth/py_projects/tree/main/src/rearc
