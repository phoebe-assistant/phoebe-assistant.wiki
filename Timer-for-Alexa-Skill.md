During my research, a lot of people have complained that there are no built-in timers for a skill which sucks.
https://forums.developer.amazon.com/questions/165311/alexa-custom-skill-contains-a-timer.html

## Possible options for timer:

### A. Notification API - https://developer.mozilla.org/en-US/docs/Web/API/notification
* Notification.timestamp
* Specifies the time at which a notification is created or applicable (past, present, or future).

### B. `setInterval()` - https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval
`setInterval()` - an event happens every (`value` milliseconds); countdown backwards!

Video: https://www.youtube.com/watch?v=MLtAMg9_Svw

Pseudo:
* create a `counter` set to 0
* create another variable for the user's `input`
* create a function (`myTimer`) that increments `count` (count++)
* have the user's `input` subtracted by `count`
* if `input` equals `counter`, //do something
* have a `setInterval()` calling `myTimer` every second (`1000` millisecond)
* have the option to pause and resume timer
* have the option to stop timer and return value


