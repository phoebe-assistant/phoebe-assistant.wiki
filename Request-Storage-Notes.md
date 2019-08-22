### Session Attributes

* Think through the conversation, and determine the three main acts that the skill will be handling. Much like writing a script for a play or a movie, this exercise helps figure out the request handlers needed. For example, the three main acts of the skill will be:
  * Act 1: Read the Memory Challenge Story to the Customer (StoryHandler)
  * Act 2: Capture the Response from the Customer, and Check If the Answer is Correct (AnswerHandler)
  * Act 3: Get the Final Score (FinalScoreHandler)

1. Start off by creating a new handler that will be responsible for reading the memory challenge stories to the customer. Call it `StoryHandler`.

```JavaScript
const StoryHandler = {
  canHandle(handlerInput)  {
    //conditions to determine the requests this handler can handle
  },
  handle(handlerInput)  {
    //execution logic for the handler
  }
};
```

2. Set conditions for the requests this handler is capable of handling

* The request routing is based on a “can you handle this?” concept, which means that every handler lays out the specific condition/s that it is capable of handling.

3. Add the logic that should execute if canHandle returns true