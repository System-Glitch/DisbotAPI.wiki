Commands are triggered by users on the Discord channel by using a prefix, a command name and possibly arguments.

##Creating a command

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
*Note: you can use the [Discord markdown](https://support.discordapp.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-) in messages. You can also use the tag **<!cmd>** which will be replaced by the command name in the final message.*

Once you're done with the executor, you need to assign it to your **Command**.
```java
demoCommand.setExecutor(new DemoExecutor(bot));
```

##CommandManager

##Permissions