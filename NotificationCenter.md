### Notifications ###
__de.saxsys.mvvmfx.utils.notifications__

This package provides an observer mechanism that you can use to send notifications which are identified by a string throught all of the application. You can pass objects with an notification.

#####Use the notification mechanism to notify the **View** from a **ViewModel**####

Sometimes you want to trigger something in the View from the ViewModel. For this reason the ViewModel Interface offers two Default Methods, which can be used to communicate from the ViewModel to the View using internally the NotificationCenter.

`ViewModel#publish` and `ViewModel#subscribe`


```
public class MyViewModel implements ViewModel {
    public void someAction() {
	publish(PersonLoginViewModelNotifications.OK.getId(), PersonLoginViewModelNotifications.OK.getMessage());
    }
}

public class MyView implements FxmlView<ViewModel> {

    @InjectViewModel viewModel;
    
    viewModel.subscribe(PersonLoginViewModelNotifications.OK.getId(), (key, payload) -> {
			String message = (String) payload[0];
			Alert alert = new Alert(AlertType.INFORMATION);
			alert.setTitle(message);
			alert.setContentText(message);
			alert.show();
    });
}
```

#####Listen globally for a notification####
```
@Inject
private NotificationCenter notificationCenter;

[...]

notificationCenter.subscribe("someNotification",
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

notificationCenter.publish("someNotification");

notificationCenter.publish("someNotification","arg1",new CustomArgTwo());
```