Commands are triggered by users on the Discord channel by using a prefix, a command name and possibly arguments.

## Creating a command

To create a command, you need two objects: a **Command** and a **CommandExecutor**.
```java
Command demoCommand = new Command("demo");
```
*Note: remember, the command name must be specified **without** the command prefix.*

Next, create a new class extending **CommandExecutor**.
```java
public class DemoExecutor extends CommandExecutor {

	public DemoExecutor(Disbot disbot) {
		super(disbot);
	}

	@Override
	public boolean onCommand(DiscordUser user, Guild guild, MessageChannel channel, String[] args, List<User> mentionedUsers) {
		channel.sendMessage("Pong");
		return true;
	}

}
```
The *onCommand()* method should return false if the command is not correctly used so the bot can send a message describing how to use it to the user. This message can be changed through the **Command** object. Commands with arguments should always override the default usage message.
```java
demoCommand.setUsageMessage("**<!cmd> usage**: &demo args");
```
_Note: you can use the [Discord markdown](https://support.discordapp.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-) in messages. You can also use the tag **<!cmd>** which will be replaced by the command name in the final message._

Once you're done with the executor, you need to assign it to your **Command**.
```java
demoCommand.setExecutor(new DemoExecutor(bot));
```

Finally, you need to register your command through the **CommandManager**.

## CommandManager

You can get the **CommandManager** thanks to your **Disbot** instance.
```java
bot.getCommandManager();
```

In order to register a command, simply call the *registerCommand()* and pass your **Command** object as parameter.
```java
bot.getCommandManager().registerCommand(demoCommand);
```

You can change the **command prefix** from the **CommandManager**. The maximum length is 16 character. Spaces and special characters are allowed. **Case sensitive**. It is recommended to oveeride the default prefix in order to avoir conflicts with other bots.
```java
bot.getCommandManager().setCommandPrefix("prefix");
```

When a user uses a command that doesn't exists (or not registered), a message saying that the command is unknown will be sent. You can override the default message.
```java
bot.getCommandManager().setUnknownCommandMessage("Unknown command: <!cmd>");
```

The **<!cmd>** tag works here aswell.

## Permissions

By default, everyone can use commands. But you can set permissions on your commands in order to manage the access to the users.
```java
demoCommand.setPermission("permission.node");
```

By default, users have no permissions. You can create **super users** who will have **all** permissions.
```java
bot.addSuperUser(user);
```

There is a built-in command allowing to manage permissions easily: `perm [add|remove|clear] [@user] [permission]`

This command requires a permission named *"permissions"*. Of course, super users can use it.

**Remember**, permissions are guild relative. If the bot is in two guilds or more at once and a user is part of these guilds, his permissions will be different on each guild! However, super users have all permissions on all guilds.

If you want to manage permissions in your code, you need to use **DiscordUser** objects. You can get them from the **UserManager**.
```java
bot.getUserManager().getDiscordUser(guild, user);
//OR
bot.getUserManager().getDiscorduserById(guild, user);
```
*Note: because permissions and metadata are guild relative, you need to give a guild as argument when getting a user.*

Once you have your *DiscordUser*, you can start working with its permissions. There are three methods:
```java
discordUser.addPermission("permission.node");
discordUser.removePermission("permission.node");
discordUser.hasPermission("permission.node");
```

You know everything about permissions! Now, let's move on to the [metadata](./Users#metadata).