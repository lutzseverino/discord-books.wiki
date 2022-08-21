We need to call the `#addActionableRows()` method, so action rows can be displayed.

## ActionableRow
An `ActionableRow` is simply a container for an `Actionable` list. We can create these using the static `#of()` method.

## Create and rows
Now you can add the row you populated before alongside any other rows you may want to add. This is, again, the only way to have control over the order of the rows.

```java
public class Example extends Book {
    public Example() {
        super("example");

        // {...}

        // Adding the rows.
        addActionableRows(
                // Top to bottom.
                getClickableRow(),
                ActionableRow.of(
                        new ClickableImpl(Clickable.Style.SECONDARY)
                                .setId("example-secondary")
                                .setDisplay("More rows?"),
                        new ClickableImpl(Clickable.Style.SUCCESS)
                                .setId("example-success")
                                .setDisplay("Easy task!")
                ),
                ActionableRow.of(
                        new SelectableImpl("select", new SelectableImpl.OptionImpl("Menus too!", "Amazing")
                                .setDefault(true)
                        )
                )
        );
    }
}
```

Notice, we are manually adding the navigation row with `#getClickableRow()`. No navigation will be displayed if we don't do this.