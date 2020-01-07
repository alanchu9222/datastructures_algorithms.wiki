# General Concepts for Single Page Apps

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

### Gateway API
1. Endpoint - url address and service
2. Resource - E.g. /first-api-test
3. Method - E.g. GET method
4. Proxy Resources - A catch all resource - this will catch all requests to sub-resources - incoming method requests - to be passed on to the lambda function
5. API Gateway CORS - 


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