# Serverless Framework 
1. To help create, deploy, manage, debug lambda functions.

# AWS Services (Standard Operating Procedure)
## AWS Lambda
1. Select Service: AWS Lambda
2. Select Region: APAC - Sydney
3. Select Blueprint: e.g. Hello World Python
4. Configure Trigger: e.g. API Gateway
5. Edit/Update function code 
```
Handler = the name of handler function
Role = e.g. create new role from templates
Rale-name = e.g. Hello world python
Policy template = not required 
```
6. Review and create the function
7. Configure Test Inputs and execute Test for the lambda function
```
Actions: Configure test events
Specify a JSON object that is an input to the lambda function
```
* Observe the output on the bottom panel when the test is executed
8. Delete function
```
Actions: Delete Function
```
## API Gateway
## Kinesis
## DynamoDB
## S3
## IOT
## Cloudwatch Events
## Cloudwatch Logs
## SNS
## Cognito


