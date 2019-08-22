### Amazon Web Services Alexa Skills Kit in Software Development Kit for Node.js**
## How to:
* import dependencies like ``` const Alexa = require('ask-sdk-core'); ``` into an index.js file
* Add request handlers - Add a ``` LaunchRequest Handler ```
* What is a LaunchRequest Handler? The event that triggers when the app is launched without specific intent

## Chaining:
* Looks like this:
```const LaunchRequestHandler = {
  canHandle(handlerInput) {
    return handlerInput.requestEnvelope.request.type === 'LaunchRequest';
  },
  handle(handlerInput) {
    const speechText = 'Welcome to the Alexa Skills Kit, you can say hello!';

    return handlerInput.responseBuilder
      .speak(speechText)
      .reprompt(speechText)
      .withSimpleCard('Hello World', speechText)
      .getResponse();
  }
};
```
### The breakdown: 
* these are built in methods in the ASK in the AWS SDK
* Important to note: We're working with a library no different from mongoose. We just need to find the functions that do what we want.
* ``` canHandle() ``` The canHandle function detects if the incoming request is an IntentRequest, and returns true if the intent 
* [Link to page](https://developer.amazon.com/docs/alexa-skills-kit-sdk-for-nodejs/develop-your-first-skill.html)
