##UserManager

The **UserManager** allows to get **DiscordUser** by a JDA **User** instance or their ID. Because **DiscordUser** are Guild-relative, you need to give a guild as argument when getting a user.

First, let's get the **UserManager** from your **Disbot**.
```java
bot.getUserManager();
```

Now, here is how to get a **DiscordUser**:
```java
bot.getUserManager().getDiscordUser(guild, user);
//OR
bot.getUserManager().getDiscorduserById(guild, user);
```
_Note : guild and user being respectively instances of JDA **Guild** and **User**._

You can now edit a user permissions from **DiscordUser**. Remember that a **DiscordUser** is Guild-relative so these modifications will only take account for the guild you got the instance from. There are three methods:
```java
discordUser.addPermission("permission.node");
discordUser.removePermission("permission.node");
discordUser.hasPermission("permission.node");
```

In order to add, edit or remove metadata from a user, use **UserData**.

##Metadata

You can get the **UserData** attached to a user from its **DiscordUser** instance. Remember that metadata are also guild-relative.
```java
discordUser.getuserData();
```

**UserData** basically holds a bunch of getter and setter for the different data types. Metadata work with a key/value system so you can use it like a HashMap. If the key already exists, the value will be overriden.
```java
data.setString("key", "value");
data.setInt("key" , 42);
//...
```

When you want to get a value, you need to specify a key and ensure that the type is correct or an exception will be thrown.
```java
data.getString("key");
data.getBoolean("key");
data.getShort("key");
//...
```
If the value doesn't exists, default values are returned:
* String: null
* Numbers: -1
* float and double: NaN

You can remove a value using `data.remove("key");`

Finally, you get check if a value exists:
```java
data.hasKey("key");
```