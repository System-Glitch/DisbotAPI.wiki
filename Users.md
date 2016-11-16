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

##Metadata