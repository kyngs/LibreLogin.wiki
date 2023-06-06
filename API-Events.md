All event handling is done via EventProvider which can be obtained from LibrePremiumPlugin.

# Subscribing
The subscribe method requires you to specify the type you can obtain from the class EventTypes and the action. Example:
```java
var eventTypes = eventProvider.getTypes()

eventProvider.subscribe(eventTypes.passwordChange, event -> {
    var old = event.getOldPassword();
    
    var newPassword = event.getUser().getHashedPassword();
    
    // Do some stuff
});
```

## Provided Events
All events are documented, check the [events package](https://github.com/kyngs/LibrePremium/tree/master/Plugin/src/main/java/xyz/kyngs/librelogin/api/event/events) for further details.

