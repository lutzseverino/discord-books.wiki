Pages are added with the `#addPages(Sendable...)` method.

## Sendables
A `Sendable` is an abstraction layer for Discord messages. This abstraction doesn't come with limitations, you can add to them everything a Discord message can contain.

We create the default implementation of `Sendable`, which is a `SendableImpl`. 

## Create and add pages
In this example, we create 3 pages whilst taking full advantage of what Discord messages offer.

```java
public class Example extends Book {
    public Example() {
        super("example");

        addPages(
                // First page, has regular text and a button of its own.
                new SendableImpl("A regular ol' text message.")
                        .addActionableRows(ActionableRow.of(
                                new ClickableImpl(Clickable.Style.PRIMARY)
                                        .setId("example-page-button")
                                        .setDisplay("Pages can have buttons of their own!"))),
                // Second page, has two embeds.
                new SendableImpl().addEmbeds(
                        new EmbedImpl()
                                .setTitle("Embeds?")
                                .setDescription("No problemo."),
                        new EmbedImpl()
                                .setTitle("Another one, too!")
                                .setDescription("Messages can have multiple of these!")
                ),
                // Third page, has regular text and an embed.
                new SendableImpl().setText("Text and embeds at the same time?")
                        .addEmbeds(
                                new EmbedImpl()
                                        .setTitle("I betcha")
                                        .setDescription("Need more convincing? Too bad, I've got no more pages left."))
        );
    }
}
```

## For temporary books
Remember, the process is the same for temporary books, you are creating a `Book` object.

```java
Book book = new Book()
    .addPages(new SendableImpl("Easy")
    .build();
```

Since the process for temporary books is exactly the same, I will not specify again.