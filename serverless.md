# General Concepts for Single Page Apps

### Why is NoSQL vs SQL? Video #57
Pros NoSql
1. No Schema - maximum flexibility
2. Easy scaleability (no servers to be managed)
3.

Cons NoSQl
1. No integrity checks
2.
3.

Pros SQL
1. No Data Repitition
2. Has Integrity Check
3.

Cons SQL
1. Not flexible
2. Need to manage scaleability (clustering is super complex)
3. There is no fully managed scaleable database service provided by AWS

* Tip from Maximillian: to port a SQL to noSQL can be a painful experience
* [Migrate SQL to noSQL Database](https://rstudio-pubs-static.s3.amazonaws.com/171661_4ddfcc8e037a453aa3fb2cb56cc99f04.html#conclusion)
* [Migration slides and examples - mongodb](https://www.slideshare.net/matkeep/migrating-from-relational-databases-to-mongodb)
* [RDBMS to MongoDB](https://s3.amazonaws.com/info-mongodb-com/RDBMStoMongoDBMigration.pdf)

### Why is NoSQL useful for SPAs? Video #54
1. Fully managed. Do not need to spin up the server. No need to work out the scaling up and down.
2. Dynamo DB - performs automatic scaling
3. There is no schema. The PersonID must exist.

### How to organise and setup DynamoDB
1. Partition Key (Record Key)
2. Attribute (Field for the record)
3. Primary Key = Partition Key + Sort Key (An Attribute)
4. Global Secondary Index - designated attribute to be managed by DynamoDB
5. Local Secondary Index - Partition Key + any given attribute

### What is CORS
1. Cross Origin Resource Sharing - not allowed to access resources from another server
2. Example: The SPA is served from a server. The API is served from another server - this is a violation of CORS policy.
3. To enable CORS, this option is indicated in the headers in the http request
4. Preflight request - A http request sent before a proper request to check if the METHOD is actually available or allowed
5. Preflight request is handled by an OPTIONS ENDPOINT (like PUT, GET, POST, DELETE)
6. The OPTIONS request message HEADER contains: Access-Control-Allow for Header, Method, Origin.

### What is an ENDPOINT
1. A URL plus METHOD

# AWS Terminology

### AWS Region
1. To check the region where the API Gateway lives, go to the top right hand side corner
2. Lambda Region: When specifying the lambda function, specify the region (the same as where the API gateway lives)
3.

### Gateway API
1. Endpoint - url address and service
2. Resource - E.g. /first-api-test
3. Method - E.g. GET method
4. Proxy Resources - A catch all resource - this will catch all requests to sub-resources - incoming method requests - to be passed on to the lambda function
5. API Gateway How to : Video 39 @2:58 
6. Body Mapping Template: Request Body Passthrough (When there are no templates defined)
* Content-Type: application/json
* Use a template to extract elements of an object in the Event: to be used in the lambda
 
### Body mapping Syntax
* Body Mapping in Request
* Example:
```
"age" : $input.json('$.personData.age')
```
* $input refers to request data 
* $. refers to the request body
* Example:
```
{
    "personName": "$input.json('$.person.name')",
    "orderId": "$input.json('$.order.id')"
}
```
* Body Mapping in Response Integration (processing data from the lambda)
* To enable the body mapping: Set Content Type to application/json
* Example
```
{
"your-age":$input.json('$')
}
```
### Validate incoming requests with a model
1. METHOD REQUEST: Request Body: Content type: application/json: Model name: CompareData
2. METHOD REQUEST: Settings: Validator: Request Validator: Validate Body
3. Model schema example (refer video #44):
```

```

### The CompareData Template
```
#set($inputRoot =  $input.path('$'))
{
"age": $inputRoot.age
}
```

### How to test
1. Press the test button
2. Setup a request body (this is a json object)
3. Press the test button

### Lambda Function
1. Use Lambda Proxy Integration: Pass header information as a JSON Object (Process the Logic about the API in the lambda function)
2. There is an alternative method: To handle the Logic about the API in the API Gateway (Refer to Maximilian)
3. Event Sources: E.g A file upload, Scheduled Event (Cloud Watch), HTTP request (API Gateway)
4. To enable CORS, mark the checkbox Lambda Proxy Integration. And add a header field for the response.
```
exports.fn = (event, context, callback) => {
   callback(null, {headers:{'Control-Access-Allow-Origin':'*'}});
}
```
5. To log the events using console.log(): Use the cloudwatch service. Look for the "Logs" feature. The lambda events will be found in the Logs of the Cloudwatch
6. The logs contain everything (e.g. metadata, etc) When the option "Use Lambda Proxy Integration" is selected. Very difficult to extract the body from the JSON object.
7. Not selecting the option makes it easier to access the boday from the JSON object.
### SOP
1. Create a resource: Give it a name. Set it to enable CORS. Do not set it as a Proxy Resource.
2. Resource Actions: Create OPTIONS, GET, POST, PUT DELETE
3. Select Integration Type: Lambda Service
4. Define the lambda code: Node JS/Python: Perform Calculation, Access Database 
5. Example of events that trigger lambda functions:
* GET /book
* POST /book
* DELETE /book/:id
6. Creating a POST function
* Setup: Lambda Function. Do not use Proxy Integration. Select Lambda Region.
* Select Blue Print: Blank
* Create function: Author from scratch
* Function name: cy-store-data, Runtime: NodeJS, ROle: Create a new role with basic lambda permissions
* exports.handler = a callback function that returns a reponse object
* response object = { statusCode: 200, body:'yo mama so fat'}
* Callback parameter - third parameter on the handler (event, context, callback)
* Example: callback( null, {'yo mama so fat'}) where null is an error object.  
* File structure: the cy-store-data folder contains: index.js file that contain the handler function
* Lambda function is configured by the "exports" object where exports contains the handler function


### Notes on Lambda functions
1. The Handler field on the lambda function
* <filename>.<function name>
2. Execution Role (Important parameter - when connecting to Dynamo) 
3. Basic settings: Default timeout = 3 seconds
4. Settings to ignore for now: Network, Debugging, Concurrency, Environment Variables, Tags, 

# Serverless vs Traditional
### Pros
1. Cloud vendors manage the servers - reliable and low cost
2. Easy setup (no need to set up dev, staging, production machines)
3. Scaling is automatic and seamless

### Cons
1. Cannot access directly via IP address - use API gateway
2. 300 second timeout - makes it unsuitable for long running processes
3.

# Best practices
### 15 patterns
### Serverless Principles
### Scale Serverless Stacks

# Microservices Design Patterns
1. Types
* Structure: Domain driven or Business Capability Driven
* Communication Style: API Gateway? or Synchronous or Asynchronous
2. Data: 
* Distributed Data Management 
* Queries/Messaging
3. Deployment

# Amazon Services for Serverless
1. Events, Messaging: Kinesis Streams, Kinesis Firehose, Simple Notification Service
2. API: Amazon API Gateway, Amazon Cloud Front
3. Data and Analytics: DynamoDB, S3, Kinesis Analytics
4. AWS Lambda
5. Monitoring: AWS Xray
6. Security: AWS Cognito, AWS Identity and Access Management

# Course Content - Serverless (Freeman)
1. Section 2: DynamoDB
2. Section 3: Relational Databases
* Set up VPC and subnets
* RDS (Service) MySQL and Aurora (Engine) MySQL clusters - connectivity
3. Securing the database - Use IAM database authentication
4. Section 4: Serverless Query and Messaging Pattern
* CQRS: command query responsibility segregation
5. Section 5: Monitoring and Observability

# Course Content - Serverless (Maximillian)
### API Gateways
1. API key - a unique id passed in the URL when performing a REST based http request. 
2. Custom Domain Names: Connect my own domain name to the url for API
3. Client Certificates: 
4. 
5. 
### AWS Security Model (IAM - Identity and Access Management)
```
By default, AWS doesn't give any permissions to any of your services. 
That means, that no service may interact with other services.
```
### API Gateway features
1. API GATEWAY:
* Endpoint: Resource (Url) + Method
* Method: GET/PUT/POST/DELETE
* Request:
* Response:
* Action=Deploy API
* Stage: dev, production, version1, version2
* Authorizers: Refer to Cognito
* Models: check if the incoming model matches a schema
* Binary support: indicate here is files are to be sent in the response
2. Method Request: Authorization, connect to a model to check schema
3. Integration Request: Mock response: JSON object. Lambda function
4. Swagger file: File describes an API
5. 