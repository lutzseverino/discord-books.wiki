We're almost there! Let's go through the finishing steps.

## Building the book
We call the `#build()` method after we're done.

```java
public class Example extends Book {
    public Example() {
        super("example");

        // {...}

        build();
    }
}
```

## Registering books

If the book is permanent, we'll need to register it with the `#registerBooks()` method.

```java
public class Main {
    public final DiscordBooks discordBooks = new DiscordBooks();

    public static void main(String[] args) {
        discordBooks.registerBooks(new Example());
    }
}
```

## Sending books

Finally, we send the books, to do that, we'll need to create a `Receivable` instance.

### Receivable
A `Receivable` is a wrapper for a Discord text channel; each spin has its own one we'll need to instantiate, e.g., `JDAReceivable` for the JDA library.

### Getting the book
Permanent books can be obtained via the `#getBook()` method. Sending is easy; we call the `Receivable#receive()` method.
```java
JDAReceivable jdaReceivable = new JDAReceivable(event.getChannel());
jdaReceivable.receive(DiscordBooks.getBook("example"));
```
And a matching example for temporary books.
```java
jdaReceivable.receive(new Book()
    .addPages(new SendableImpl("This is a temporary book!"),
              new SendableImpl("With variable content, right " + event.getAuthor().getAsTag() + "?"))
    .build()
);
```
By the way, now's the time to specify the owners of the book, these are the users that are allowed to navigate through the book. We do that by calling the `#setOwners()` method.