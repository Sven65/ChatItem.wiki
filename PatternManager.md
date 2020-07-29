The [PatternManager](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/util/PatternManager.html) is used for handling the regex patterns that the ChatItems plugin will handle

## Registering a new pattern

In order to register a new ChatPattern, you'll use the [RegisterPattern](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/util/PatternManager.html#registerPattern-xyz.mackan.ChatItems.types.ChatPattern.Type-java.lang.String-) method.


```java
PatternManager.registerPattern(ChatPattern.Type.HAND, "\\[myPattern\\]");
```

