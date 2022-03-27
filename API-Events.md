All event handling is done via EventProvider which can be obtained from LibrePremiumPlugin.

# Subscribing
The subscribe method requires you to specify the class (must be an interface) and the action. Example:
```java
eventProvider.subscribe(PasswordChangeEvent.class, event -> {
    var old = event.getOldPassword();
    
    var newPassword = event.getUser().getHashedPassword();
    
    // Do some stuff
});
```

## Provided Events
All of the events are documented, check the [events package](https://github.com/kyngs/LibrePremium/tree/master/Plugin/src/main/java/xyz/kyngs/librepremium/api/event/events) for further details.

