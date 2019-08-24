> In this wiki you'll learn:
>  - the life cycle of Alexa/user communication
>  - the major components involved in building a skill
>  - the anatomy of an Alexa command and how it ties into the two bullets above this one
>  - or just jump down to [Jonny's Cheatsheet](#Cheat-sheet)

Before we dive in, know that Alexa is a device that acts as an interface for translating your speech request to a server, and translating the server's response into a speech response for you.

# When a User meets an Alexa...

When a user meets an Alexa, that user is going to need to know how to sweet talk, Alexa style. 

To speak Alexa's love language your utterance needs to have some key ingredients so she can not only hear you, but make something useful out of what you're saying.

In its simplest form you'll need to say:
```
a trigger ('alexa') + a skill invocation name

Example: "Alexa, start SpeakEazy!"
```
`Alexa` is a wake word, or trigger, which triggers Alexa to listen.

`start` is a keyword to launch a skill into action.

`SpeakEazy` is the name of our skill and also the invocation for it--this is going to be acted on by launch.


When you talk to Alexa, like we just did here, it is called an "utterance".

### So we talk to Alexa, but how does Alexa communicate with us?

Alexa listens for utterances, like this one, translates this information into a JSON `intent` that can be read by the server. 

The server holds all the possible reactions Alexa can deliver in response to your input, your utterance. 

In order for the server to select an appropriate response Alexa maps your utterance to an intent that matches an existing intent (an intent is a unique action within that skill) available to the server. 

Once matched, the server packages the intent in JSON and sends it back to you Alexa device where it is translated into speech for you to hear.

🎉 _**You've just learned Alexa's Interaction Model!**_ 🎉🥳

Let's recap:
Customer utterances map back to intents, intents translate to actions your skill can take. Your skill should include a variety of intents (the actionable keywords) because users may convey the same intent in a variety of ways. We want to set a wide net to capture the idea. Think about it, how many ways can you express a need to use the restroom? We have to think of as many possible ways a user could convey the same idea and write that in.

Key vocab review:
* utterance - The user tells Alexa to do something
* JSON - the language of delivery between Alexa and the server
* lambda function - the server containing `intents` and how to handle them
* intent - unique actions within that Alexa skill

### Don't worry, there's a UML for this
![UML of interaction](https://github.com/phoebe-assistant/phoebe-assistant/blob/dev/assets/img/workflow.jpg)



## Cheat-sheet
Notes below will be reformatted into this wiki, as well as further reading.


***


sources:

[crowdbotics: How To Build A Custom Amazon Alexa Skill](https://medium.com/crowdbotics/how-to-build-a-custom-amazon-alexa-skill-step-by-step-my-favorite-chess-player-dcc0edae53fb)

[amazon alexa: Build Your Design Artifact](https://developer.amazon.com/docs/alexa-design/build-artifact.html)



***


More notes

ASK alexa skill kit is a collection of APIs and tools to do the heavy lifting for the voice user interface.



ex 'alexa, open speakEazy'

comms with alexa include 2 components:
1. skills interface - speech to model
    - user's speech request mapped to an intent within the `interaction model`. Every intent has a at least one predefined keyword/phrase to invoke the intent
2. skills service - model to action
    - once an event is received from interface it's JSON encoded and matched to a response that gets returned to the interface for further processing before ultimately returning a vocal response to the user.


### Interaction Model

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
