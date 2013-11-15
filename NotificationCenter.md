### Notifications ###
__de.saxsys.jfx.mvvm.notifications__

This package provides an observer mechanism that you can use to send notifications which are identified by a string throught all of the application. You can pass objects with an notification.


#####Listen for a notification####
```
@Inject
private NotificationCenter notificationCenter;

[...]

notificationCenter.addObserverForName("someNotification",
			new NotificationObserver() {
			
			@Override
			public void receivedNotification(String key, Object... objects) {
				System.out.println("Received Notification: "+ key + "With object count:" +objects.length);
			}
		}
	);
```
##### Send a notification #####
```
@Inject
private NotificationCenter notificationCenter;

[...]

notificationCenter.postNotification("someNotification");

notificationCenter.postNotification("someNotification","arg1",new CustomArgTwo());
```