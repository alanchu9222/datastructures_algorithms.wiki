### Note: If you get stuck
* If you get stuck its a lot easier to start again from the beginning

### Other tutorials on using AWS Amplify
1. [](https://code.tutsplus.com/tutorials/how-to-build-serverless-web-applications-with-react-aws-amplify--cms-31732)
2. [](https://pusher.com/tutorials/serverless-react-native-aws-amplify)

### Existing services I am subscribed to 
1. Stripe
2. Amazon - 8 chars basic

### Quick start reference
1. Install node (go to node website)
* Check
```
node -v (10.16.0)
npm -v (6.9.0)
```
2. Install vscode (go to node website)
* Extensions: GraphQL for VSCode
3. npm i -g @aws-amplify/cli
```
@aws-amplify/cli@4.12.0
```
4. amplify configure
* Sign in to your user account
* When the aws console appears - ignore it - go back to the command prompt
* Pick the region - APAC2
* Get User Name: (amplify-E3XTI)
* AWS Access Type - Programmatic Access
* Next Permissions - Admisnistrator Access = Full Access
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
```
* Next Tags - Skip this - Next Review
* Review the settings
```
User name: amplify-E3XTI
AWS access type : Programmatic access - with an access key
Permissions boundary : Permissions boundary is not set
Managed Policy: Administrator Access
```
* Create User: Access ID = AKIARU4HNRUWQUO3Z7XR, Secret Access Key = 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
5.
6.
7.
8.
9.

### Getting started
1. npm i -g @aws-amplify/cli@0.1.38
2. Configure AWS Amplify on AWS Account
3. amplify configure
4. My username: 
```
user name: amplify-uBR6w
```
5. Access Key is only shown once.

### Authorization Type: API key
* Pros
1. Simple 
* Cons
1. No concept of identity
2. Not suitable for production systems

### Authorization Type: Amazon Cognito Pool
* Pros
1. Maintains user identity
2. Allows role based authorization
3.
* Cons
1.
2.
3.
### GraphQL Types
```
type Todo @model {
  id: ID!
  name: String!
  description: String
}
```
1. Type (of object) : e.g Note (name of an object - type of object)
2. Field: Each property is a Field
3. Type (of field) : E.g. ID, String
4. To indicate that a field is required (!) is placed after the type
5. type Query {  } is used to request data 

### Build Note Taking App
1. npm init react-app amplify-notetaker
2. Remove everything except : App.js, index.js and serviceWorker.js
3. Go to cdnjs: get tachyons.css
4. At command prompt: amplify init
* NOte: select all defaults
5. At command prompt: amplify add API
6. Select GraphQL API
7. API name: amplifynotetaker
8. Authorization type: Amazon Cognito 
9. Use default configuration: Two factor authentication (via email or phone number) ---- immense saving in terms of setup effort
10. Do you have an annotated GrapgQL schema: no
11. DO you want a guided schema creation: yes - single objectwith fields
12. Edit the schema template
```
type Todo @model {
  id: ID!
  name: String!
  description: String
}
```
* Updated schema
```
type Note @model {
  id: ID!
  note: String!
}
``````
13. amplify push
```
C:\work\react-bootcamp\amplify-notetaker>amplify push
| Category | Resource name    | Operation | Provider plugin   |
| -------- | ---------------- | --------- | ----------------- |
| Auth     | cognito5b67696e  | Create    | awscloudformation |
| Api      | amplifynotetaker | Create    | awscloudformation |

```
14.

# Services via amplify
## Cognito
## Dynamo
## Lambda
##
##

# Problem Encountered
1. amplify push is broken for aws-amplify/cli@0.1.38
```
CREATE_FAILED UserPoolClientLambda                                             AWS::Lambda::Function      Thu Jan 09 2020 16:35:30 GMT+1100 (Australian Eastern Daylight Time) The runtime parameter of nodejs6.10 is no longer supported for creating or updating AWS Lambda functions. We recommend you use the new runtime (nodejs12.x) while creating or updating functions. (Service: AWSLambdaInternal; Status Code: 400; Error Code: InvalidParameterValueException; Request ID: 3034fa0a-7776-41f3-8472-26db84f830d8)
```
2. Solution: use later version of aws-amplify/cli