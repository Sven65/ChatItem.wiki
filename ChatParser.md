The [ChatParser](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/util/ChatParser.html) class contains the method for parsing a message into [StringPosition](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/types/StringPosition.html)s

## Getting a list of StringPositions

You might want a list of all the locations of the patterns in a string. For that, use the [getStringPosition](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/util/ChatParser.html#getStringPositions-java.lang.String-) method.

```java
String message = "Look at my item! [i]";

List<StringPosition> positions = ChatParser.getStringPositions(message);
```