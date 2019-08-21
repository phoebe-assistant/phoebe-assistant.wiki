In this wiki you'll learn:
 - the life cycle of alexa/user communication
 - the major components involved in building a skill
 - the anatomy of an alexa command and how it ties into the two bullets above this one

ASK alexa skill kit is a collection of APIs and tools to do the heavy lifting for the voice user interface.

what you need to command:
trigger ('alexa')+skill invocation name

ex 'alexa, open speakEazy'

comms with alexa include 2 components:
1. skills interface - speech to model
    - user's speech request mapped to an intent within the `interaction model`. Every intent has a at least one predefined keyword/phrase to invoke the intent
2. skills service - model to action
    - once an event is received from interface it's JSON encoded and matched to a response that gets returned to the interface for further processing before ultimately returning a vocal response to the user.


### Interaction Model

customer utterances map back to intents, intents translate to actions you skill can take. Your skill should include a variety of intents:

our skill - speakEazy

intents (try to include a variety of phrasing to fully capture the intent) - 


reponse

Alexa, start speakEazy
Ok, what's the topic?
user says topic
Ok, you'll be speaking about *topic*, is that right?
yes/no
I'm sorry, can we try that again?
[confirm the topic]
How long will you be speaking?
*confirm* Ok, you'll be speaking for *time*, is that correct?
Do you want me to 




**stretch goal, remember your topic*


sources:

[crowdbotics: How To Build A Custom Amazon Alexa Skill](https://medium.com/crowdbotics/how-to-build-a-custom-amazon-alexa-skill-step-by-step-my-favorite-chess-player-dcc0edae53fb)

[amazon alexa: Build Your Design Artifact](https://developer.amazon.com/docs/alexa-design/build-artifact.html)