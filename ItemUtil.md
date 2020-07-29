The [ItemUtil](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/util/ItemUtil.html) class contains various utility functions.

## Turning an ItemStack into a ChatComponent

In order to do this, use the [ItemUtil.getItemComponent](https://mackan.xyz/ChatItem/xyz/mackan/ChatItems/util/ItemUtil.html#getItemComponent-org.bukkit.inventory.ItemStack-java.lang.String-) method.


```java
ItemStack item = new ItemStack(Material.DIAMOND_AXE);

ItemUtil.getItemComponent(item);
```

