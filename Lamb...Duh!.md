# Meet Lambda, Briefly.

![serverless?](https://pbs.twimg.com/media/CytdH7XUsAAwi30.jpg)

## What is it?

It's a service for running back-end code in response to events like in-app activity, for our purposes.
Once code is uploaded to lambda (as a .zip file) or designed in the AWS dev environment (you can even use prebuilt templates), the service will manage capacity, scaling, patching, admin and infrastructure--you simply receive metrics on amazon cloudwatch.
no new tools languages or frameworks
Remember, this is your own code, it is simply referred to as a lambda function when it is on AWS.

## Testing

You can edit code directly in the lambda console and test it by invoking your function manually with JSON requests.

## $$ the bottom line
> The Lambda free tier includes 1M free requests per month and 400,000 GB-seconds of compute time per month. 
> .2 PER 1M REQUESTS THEREAFTER(.0000002 per request.)

### Keep in mind! A la Carte Services and Geographical Regions

**A la Carte** - If you are using other AWS services, they do have their own set of pricing options. 

* For example, if you are using your Lambda function in conjunction with s3 buckets, you will be racking up the data charges associated with s3 as well as your lambda functionality.

**Geographical Regions** - If your lambda is created in one region but your the data coming in and out from your other aws services are based in other regions, you're going to be seeing cross-regional charges from EC2

* For example, if you are using dynamo through AWS in one region, say Ohio, but you are spinning up Lambda from Portland, you run the risk of seeing increased costs. Instead, try to keep all your resources in one region to reduce costs in the beginning.

EC2 is elastic compute cloud--it's the virtual machine that backs our lambda functions.
![virtual machines still come from real machines... in PDX](https://jmkhael.io/content/images/2017/05/serverless-meme.jpg)

Straight from the horse's mouth:
> Data transferred between Amazon S3, Amazon Glacier, Amazon DynamoDB, Amazon SES, Amazon SQS, Amazon Kinesis, Amazon ECR, Amazon SNS, or Amazon SimpleDB and AWS Lambda functions in the same AWS Region is free. [More info on pricing here!](http://aws.amazon.com/lambda/pricing/)

So that is a little bit about Lambda, not too deep, but enough to get us acquainted so we can look at it from an Alexa framework.

Source: [AWS Lambda](https://aws.amazon.com/lambda/?sc_channel=EL&sc_campaign=Animation_2015_vid&sc_medium=YouTube_SEO&sc_content=vdeo034&sc_detail=ANIMATION&sc_country=US)

## Lambda +Alexa

Since we just talked about geography, you should also know that Alexa skills are only supported in a couple regions--this goes back to keeping our financial eggs in one basket so we aren't spinning up cross-regionally! You can host skills in:
* Asia Pacific (Tokyo)
* EU (Ireland)
* US East (N. Virginia)
* US West (Oregon)

### Getting Started...
*More in-depth info in [this](https://github.com/phoebe-assistant/phoebe-assistant/wiki/AWS-ASK-in-SDK-for-Node.js) wiki.*

#### ...With a Template
If you go the template route, ASK SDK (alexa skills kit software development kit) for Node has great resources ( *so I've read* ) but in order to use it you'll need 4 components at the ready:
1. Lambda function - your code
2. SDK dependencies - prevents you from loading up the node modules
3. Trigger - grants Alexa invocation permissions for your function
4. Role - with regard to the function. This outlines what AWS resources the function can access.

#### From scratch


Source:
[Host a Custom Skill as an AWS Lambda Function](https://developer.amazon.com/docs/custom-skills/host-a-custom-skill-as-an-aws-lambda-function.html)

### Handling Requests
When you create a custom skill, you create either an AWS Lambda function or a web service that can handle requests from Alexa.

code must consist of 2 parts:
* Recognize each incoming request that Alexa sends
* Return an appropriate response



Source: [Handle Requests Sent by Alexa](https://developer.amazon.com/docs/custom-skills/handle-requests-sent-by-alexa.html)

How will lambda handle requests from alexa?
first it needs to make sure that the skills match: verfiy the incoming skill--prevents malicious devloper fomr making skills utilizing your endpoint and sending them to your service. Skill id is used to verify this
skill-id is unique
you can use the id as part of the trigger if your skill is hosted on aws




