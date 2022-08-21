Errors might come up when a book doesn't exist or an unauthorized user tries to navigate it.

## Pre-made error handler
The library comes with a pre-made error handlers, that are automatically used by the pre-made button listeners.

## Create your own
We can create error handlers by implementing the respective interface, e.g., `JDABookErrorHandler` for JDA.

```java
public class JDABookErrorHandlerImpl implements JDABookErrorHandler {
    @Override public void whenBookIsNull(ButtonInteractionEvent event) {
        event.reply("This book may no longer exist.").setEphemeral(true).queue();
    }

    @Override public void whenUserIsNotOwner(ButtonInteractionEvent event) {
        event.reply("You cannot navigate this book").setEphemeral(true).queue();
    }
}
```

Then, – if you're using the pre-made listener – we pass it as a parameter.
```java
builder.addEventListeners(new JDABookButtonListener(new JDABookErrorHandlerImpl()));
```

