What is lambda?
it's a seervice for runnning backend code in response to events like in-app activitity, for our purposes.
once code is uploaded to lambda
service will manage capacity scaling patching admin and infrastructure--you revcive metrics on AMZN cloud watch
no new tools languages or frameworks
you can use your own code (uploaded as a .zip file or designed in the AWS dev environment, or use a prebuilt), it is simply referred to asa lambda function when it is on AWS

AWS Lambda supports code written in several languages, including Node.js, Java, and Python. For some languages, you can edit the code in the inline code editor in the AWS Lambda console. For basic testing, you can invoke your function manually by sending it JSON requests in the Lambda console.

Freetier is sufficient for most developer uses:
The Lambda free tier includes 1M free requests per month and 400,000 GB-seconds of compute time per month. 
$0.2 PER 1M REQUESTS THEREAFTER($0.0000002 per request.)

You may incur additional charges if your Lambda function utilizes other AWS services or transfers data. For example, if your Lambda function reads and writes data to or from Amazon S3, you will be billed for the read/write requests and the data stored in Amazon S3.

Data transferred “in” to and “out” of your AWS Lambda functions from outside the region the function executed in will be charged at the EC2 data transfer rates as listed here under “Data transfer”.

Data transferred between Amazon S3, Amazon Glacier, Amazon DynamoDB, Amazon SES, Amazon SQS, Amazon Kinesis, Amazon ECR, Amazon SNS, or Amazon SimpleDB and AWS Lambda functions in the same AWS Region is free.
---you may want to ensure you are all in the same geographic region.
[more info on pricing here](http://aws.amazon.com/lambda/pricing/)

Lambda functions for custom skills can be hosted in one of these regions:

Asia Pacific (Tokyo)
EU (Ireland)
US East (N. Virginia)
US West (Oregon)

When you create a custom skill, you create either an AWS Lambda function or a web service that can handle requests from Alexa.

conde must consist of 2 parts:
* Recognize each incoming request that Alexa sends
* Return an appropriate response

[Handle Requests Sent by Alexa](https://developer.amazon.com/docs/custom-skills/handle-requests-sent-by-alexa.html)

How will lambda handle requests from alexa?
first it needs to make sure that the skills match: verfiy the incoming skill--prevents malicious devloper fomr making skills utilizing your endpoint and sending them to your service. Skill id is used to verify this
skill-id is unique
you can use the id as part of the trigger if your skill is hosted on aws




