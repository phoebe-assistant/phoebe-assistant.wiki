During my research, a lot of people have complained that there are no built-in timers for a skill which sucks.
https://forums.developer.amazon.com/questions/165311/alexa-custom-skill-contains-a-timer.html

## Possible options for timer:

A. Notification API - https://developer.mozilla.org/en-US/docs/Web/API/notification
* Notification.timestamp
* Specifies the time at which a notification is created or applicable (past, present, or future).

B. `setInterval()` or `setTimeOut()` - https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval
`setInterval()` - an event happens every (`value` milliseconds); countdown backwards!

Video: https://www.youtube.com/watch?v=MLtAMg9_Svw

With Alexa, if you’re not answering the user within 7.5 seconds, Alexa will respond with a failure message for you. Also, it's not configurable.
`setInterval()` or `setTimeOut()` not a viable option anymore.

Pivoting away from this project due to Alexa not being able to listen for keywords during a speech for a certain amount of time.
