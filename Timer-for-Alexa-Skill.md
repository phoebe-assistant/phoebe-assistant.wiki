During my research, a lot of people have complained that there is no built-in timers for a skill which sucks.
https://forums.developer.amazon.com/questions/165311/alexa-custom-skill-contains-a-timer.html

## Possible options for timer:

### Notification API - https://developer.mozilla.org/en-US/docs/Web/API/notification
Notification.timestamp
Specifies the time at which a notification is created or applicable (past, present, or future).

### `setInterval` - https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval
`setInterval()` - an event happens every (`value` milliseconds)

Pseudo:
* create a `counter` set to 0
* create another variable for the user's `input`
* create a function (`myFunction`) that increments `count` (count++)
* have the user's `input` subtracted by `count`
* have a `setInterval()` calling `myFunction` every second `1000` millisecond
