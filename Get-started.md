I encourage you to read the [introduction](https://github.com/lutzseverino/discord-books/wiki/Introduction) before getting started.

## Instantiating the library
Some settings are available to us while instantiating, we can choose to tweak them or leave everything by default.

### Databases
Though the library might seem simple, we still need to store the books somewhere, and that means a database is required.

By default, everything is stored in a hash map, both temporary and permanent. This is fine for permanent books, – as long as you don't have thousands of them – but not so much for temporary ones. At some point, you will need to reboot your program to avoid memory to fill up.

You change databases by calling the `#setDatabase()` and `#setTemporaryDatabase()` methods.

```java
DiscordBooks discordBooks = new DiscordBooks()
        .setDatabase(new JedisDB())
        .setTemporaryDatabase(new GuavaDB());
```

If you don't want to think for your own database implementation, you can use one of the extra provided ones.

#### Extra default implementations
* guava (GuavaDB)
* redis (JedisDB)

You may add them to your project:
```xml
<dependency>
    <groupId>com.lutzseverino.discordbooks</groupId>
    <artifactId>discord-books-database-DB</artifactId>
    <version>VERSION</version>
</dependency> 
```
Remember to change `DB` and `VERSION` accordingly.

#### Create your own
It's possible that the extra provided ones aren't enough, luckily, creating your own is very easy. Simply implement the `BookDB` interface.

For instance, this is the default hash map implementation.
```java
public class MapDB implements BookDB {
    private final Map<String, Book> map = new HashMap<>();

    @Override public Book get(String key) {
        return map.get(key);
    }

    @Override public void set(String key, Book value) {
        map.put(key, value);
    }
}
```