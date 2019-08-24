## Required

* AWS Account
* VS Code version 1.31.1 or later
* [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html)

### Install Toolkit for VS Code

* Extensions > Search AWS Toolkit > Install > Reload

### Configure AWS credentials to enable access to your AWS resources

* [Obtain your AWS secret access keys](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/obtain-credentials.html)
* Add the secret access keys to your environment by doing the following:
  * Open command palette in VS Code
  * Search for AWS > Choose AWS: Create Credentials Profile
  * Enter a name for the initial profile (if you don't already have one) > Enter access key ID and secret access key
  * You can add additional profiles using steps found [here](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-credentials.html)

### Connecting to AWS through the [AWS Toolkit for VS Code](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/connect.html)

* Open command palette > search AWS > choose AWS: Connect to AWS > Choose a profile
* Open the sidebar and select or add regions

### Installing the AWS SAML CLI

* Guide for [Windows](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-windows.html) or [Mac](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-mac.html)
* [Create an Amazon S3 bucket](https://docs.aws.amazon.com/quickstarts/latest/s3backup/step-1-create-bucket.html)
  * [Navigate to S3 site](https://aws.amazon.com/s3/?hp=tile&so-exp=below)
  * Create bucket > Set name and region > Leave configure and set permissions sections blank > Review and create bucket

### [Install Docker](https://docs.docker.com/docker-for-mac/install/)

* It's easy, just go through the steps on the website.

### Code Lens Roundup Installation

* Open command palette > search code lens > install "Code Lens Roundup"

### Configure Your Toolchain

* You can set up a toolchain for multiple programming languages. I will only cover Node.js here.
  * Ensure that you have the Toolkit for VS Code installed
  * Open an AWS SAM ([Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/)) application, or [create one](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/create-sam.html#create-serverless-app)
* To create a SAM application, do the following:
  * Open command palette > search AWS > choose AWS: Create new SAM application (must have previously installed the AWS SAML CLI
  * Use nodejs10.x
  * Choose folder location, and name it
  * When the project is created, the application will be added to your current workspace

### Run/Debug the Serverless Application

* Make sure you have CodeLens installed
* Just above your exports.lambdaHandler function, there should be an option to "Run Locally" > Run this and you should see your response in the VS Code Terminal (in Output tab) upon completion.