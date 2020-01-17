
# How to deploy production grade
0. Initial setup for AWS [Get Started](https://docs.aws.amazon.com/batch/latest/userguide/get-set-up-for-aws-batch.html)
1. [Deploy Production Grade AWS](https://blog.gruntwork.io/how-to-build-an-end-to-end-production-grade-architecture-on-aws-part-2-4f6e5dc30100)
2. [Running Docker EC2 instance from Batch](https://github.com/aesop/fps-etl/tree/wip/aws-batch-setup/infra#running-scripts-with-aws-batch)
3. [Fetch and Run AWS](https://aws.amazon.com/blogs/compute/creating-a-simple-fetch-and-run-aws-batch-job/)
4. [AWS and Terraform](https://hackernoon.com/introduction-to-aws-with-terraform-7a8daf261dc0)
5. Why use swagger for creating APIs [Swagger](https://dev.to/dianamaltseva8/why-use-swagger-for-creating-and-documenting-apis-115l)

# Serverless Framework 
1. To help create, deploy, manage, debug lambda functions.
2. Integrates with CI/CD tools
3. Cloudformation support

# Example code for the Gateway API
* https://github.com/serverless/examples
* aws-node-rest-api-with-dynamodb

## VPC
1. Virtual Private Cloud 
2. Private resources can be denied to the internet for enhanced security
3. VPC = cloud = subnet1+subnet2+subnet3 (by region)
4. Lambda function 
5. Serverless.yml
```
provider:
  vpc:
    securityGroupIds:
      - securityGroupId1
      - securityGroupId2
    subnetIds:
      - subnetId1
      - subnetId2
```
* Yml: hyphen means an element in the array
6. AWS Console: service = VPC
* View VPC. dashboard
* Under subnets: there is a list of subnets
* paste into yml file to substitute subnetId1 subnetId2
* Under security groups, add security group : my-lambda-security-group

## Installation of Serverless
1. Install node, and AWS CLI (goto node website for latest. Node)
```
open -na "Google Chrome"
```
2. Install serverless framework
```
sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}
npm i -g serverless
```
3. Setup AWS for serverless admin (Get Access Key and Secret Access Key)
```
serverless config credentials --provider aws --key XXX --secret YYY --profile serverless-admin
```
4. Download credentials to the machine
5. Setup Serverless to use these credentials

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
9. Using serverless
```
sls create --template aws-python --path hello-world-python
```
* The folder hello-world-python is created containing the following files: handler.py serverless.yml
* Handler
```
def hello(event, context):
   return "hello-world"
```
* Serverless.yml
```
service: hello-world-python
provider:
   name: aws
   runtime: python2.7
   profile: serverless-admin
   region: us-east-1
   
```
10. Deployment in the folder: hello-world-python
* Deploy entire stack
```
sls deploy -v
```
11. Verify the deployment
* AWS console: service = lambda
* Observe the functions list include hello-world-python-dev-hello
12. Invoke the function using command line (serverless)
* sls invoke -f hello -l
13. Deploy function function only
```
sls deploy -v function hello
sls invoke -f hello -l
```
14. Destroy the service
```
sls remove
```
15. Lambda function to access other services 
* serverless.yml
* IAM policy to enable lambda to access other services
```
iamRoleStatements:
- Effect: "Allow"
  Action:
    - "Lambda:*"
  Resource:
    - "*"
```
## IAM (Identity Access Management)
1. Select service: IAM
2. Click on users (Create a user)
3. Add user: serverless-admin
4. Access type: programmatic access - with access key
5. Permissions: Attach an existing policy: Administrator Access
6. Download CSV: Access key id and secret access key

## API Gateway
1. Configure dynamodb in serverless.yml
```
service: serverless-rest-api-with-dynamodb

frameworkVersion: ">=1.1.0 <2.0.0"

provider:
  name: aws
  runtime: nodejs10.x
  environment:
    DYNAMODB_TABLE: ${self:service}-${opt:stage, self:provider.stage}
  iamRoleStatements:
    - Effect: Allow
      Action:
        - dynamodb:Query
        - dynamodb:Scan
        - dynamodb:GetItem
        - dynamodb:PutItem
        - dynamodb:UpdateItem
        - dynamodb:DeleteItem
      Resource: "arn:aws:dynamodb:${opt:region, self:provider.region}:*:table/${self:provider.environment.DYNAMODB_TABLE}"
```
* ${self:service} = serverless-rest-api-with-dynamodb
* opt refers to the parameter passed in when executing the serverless at runtime
* self:provider.stage is "dev" by default

2. Tie lambda functions to the REST API
```
functions:
  create:
    handler: todos/create.create
    events:
      - http:
          path: todos
          method: post
          cors: true

  list:
    handler: todos/list.list
    events:
      - http:
          path: todos
          method: get
          cors: true

  get:
    handler: todos/get.get
    events:
      - http:
          path: todos/{id}
          method: get
          cors: true

  update:
    handler: todos/update.update
    events:
      - http:
          path: todos/{id}
          method: put
          cors: true

  delete:
    handler: todos/delete.delete
    events:
      - http:
          path: todos/{id}
          method: delete
          cors: true

```
3. Resources that the functions need to exist
```
resources:
  Resources:
    TodosDynamoDbTable:
      Type: 'AWS::DynamoDB::Table'
      DeletionPolicy: Retain
      Properties:
        AttributeDefinitions:
          -
            AttributeName: id
            AttributeType: S
        KeySchema:
          -
            AttributeName: id
            KeyType: HASH
        ProvisionedThroughput:
          ReadCapacityUnits: 1
          WriteCapacityUnits: 1
        TableName: ${self:provider.environment.DYNAMODB_TABLE}
```
* Read/Write capacity = 1 means one read/write per second 

4. Examine the list function
```
'use strict';

const AWS = require('aws-sdk'); // eslint-disable-line import/no-extraneous-dependencies

const dynamoDb = new AWS.DynamoDB.DocumentClient();
const params = {
  TableName: process.env.DYNAMODB_TABLE,
};

module.exports.list = (event, context, callback) => {
  // fetch all todos from the database
  dynamoDb.scan(params, (error, result) => {
    // handle potential errors
    if (error) {
      console.error(error);
      callback(null, {
        statusCode: error.statusCode || 501,
        headers: { 'Content-Type': 'text/plain' },
        body: 'Couldn\'t fetch the todos.',
      });
      return;
    }

    // create a response
    const response = {
      statusCode: 200,
      body: JSON.stringify(result.Items),
    };
    callback(null, response);
  });
};
```
* The lambda must return a Json as a response
```
    // create a response
    const response = {
      statusCode: 200,
      body: JSON.stringify(result.Items),
    };
```
5. Deploy the service
```
serverless deploy -v
```
* Output:5 endpoints and five functions
* Endpoints: POST, GET, GET, PUT, DELETE
* Functions: create, list, get, update, delete
6. Verify the deployment
* AWS Console: Lambda functions: Look at the new functions
* AWS Console: APIs: dev-serverless-rest-api-with-dynamodb
* Click on resources: look at the available endpoints: DELETE, GET, OPTIONS, POST
* For each one of those endpoints look at the data flow: the lambda function is displayed on the right hand side
7. AWS Console: DynamoDB Dashboard
* Dashboard: Provisioned read/write capacity = 1
* Table: serverless-rest-api-with-dynamodb-dev

8. Testing API calls with Postman
* DynamoDB Table: has one additional entry when one POST action has occurred (create Todo)
* DynamoDB Table: has one additional entry when second POST action has occurred (create Todo)
* DynamoDB Table: Returns a list when Get a list of ToDos

## Kinesis
## DynamoDB
## S3
## IOT
## Cloudwatch Events
## Cloudwatch Logs
1. At AWS Lambda panel
2. Select Monitoring Panel: select view logs in cloud watch
3. Cloudwatch panel is loaded: a list of log streams (one for each version of the lambda function)
4. To show the logs from command line
```
sls logs -f hello -t
```
* -t for tail - it means continuous reading 

## SNS
## Cognito


