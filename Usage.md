# Using ChatItems in your plugin

## Build Tool Setup

See [BuildTools](BuildTools.md)

## Getting the API part of the Plugin

```java
ChatItemsAPI chatItemsAPI = ChatItems.getApi();
```

## Setting the ChatItems plugin to not handle chat

This is useful if you want to implement your own chat event handlers to send messages.

```java
ChatItems.setHandleChat(false);
```

