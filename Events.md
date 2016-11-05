You can create events the same way as when your using JDA alone. [Learn more here](http://jda.readthedocs.io/en/latest/pages/events.html).

However, the registration is different.
```java
bot.getEventManager().registerEvent(object);
```
*"object" being an [EventListener](http://home.dv8tion.net:8080/job/JDA/Promoted%20Build/javadoc/net/dv8tion/jda/hooks/EventListener.html), a [ListenerAdapter](http://home.dv8tion.net:8080/job/JDA/Promoted%20Build/javadoc/net/dv8tion/jda/hooks/ListenerAdapter.html) or an object with at least one method annotated [SubscribeEvent](http://home.dv8tion.net:8080/job/JDA/Promoted%20Build/javadoc/index.html?net/dv8tion/jda/hooks/SubscribeEvent.html).*

Example: Print received messages in the console.
```java
public class MessageEvent extends ListenerAdapter {

	@Override
	public void onMessageReceived(MessageReceivedEvent event) {
		String message = event.getMessage().getContent();
		Logger_.info(message);
	}
}
```
```java
bot.getEventManager().registerEvent(new MessageEvent());
```
