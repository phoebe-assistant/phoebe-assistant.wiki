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

### Configure Your Toolchain

* You can set up a toolchain for multiple programming languages. We will only cover Node.js here.
  * Ensure that you have the Toolkit for VS Code installed
  * Open an AWS SAM ([Serverless Application Model](https://docs.aws.amazon.com/serverless-application-model/)) application, or [create one](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/create-sam.html#create-serverless-app)
* To create a SAM application, do the following:
  * Open command palette > search AWS > choose AWS: Create new SAM application
  * Must have AWS SAM CLI installed. Guide for [Windows](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-windows.html) or [Mac](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-mac.html)
  * 