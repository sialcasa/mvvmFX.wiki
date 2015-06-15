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


### Testing Notifications

In some cases it's not easy to test the sending of notifications, in particular when using the `ViewModel.publish` method. The reason is that we take care that all notifications are send on the JavaFX application thread. The advantage of this guarantee is that in the View you don't have to care about where the notification may be send from. In general the View shouldn't bother about threading. 

The downside of this approach is that in a JUnit test there is typically no JavaFX Application thread running which can lead to exceptions like 'Toolkit not initialized` (see #263) when testing the ViewModel. Additionally it's possible that the test runs *green* even if the notification wasn't send because the assertion is done in the UI-thread after the JUnit thread has already finished. You would need to make the JUnit-Thread waiting for the UI-Thread. 

To simplify this we have developed a `NotificationTestHelper` that you should use in unit tests. The test helper implements the `NotificationObserver` interface and can subscribe notifications. It will record all received notifications and can be used for assertions afterwards:

```java
public class MyViewModel implements ViewModel {
    public static final String ACTION_KEY = "my-action";

    public void someAction() {
        ...
        publish(ACTION_KEY);
    }
}

// unit test
@Test
public void testSomething() {
    // given
    MyViewModel viewModel = new MyViewModel();
   
    NotificationTestHelper helper = new NotificationTestHelper();
    viewModel.subscribe(MyViewModel.ACTION_KEY, helper);
  
    // when
    viewModel.someAction();
 
    // then
    assertEquals(1, helper.numberOfReceivedNotifications());
}
```

The `NotificationTestHelper` takes care for the handling of the JavaFX Application Thread. Additionally the `numberOfReceivedNotifications` method is a blocking operation that will wait for other actions on the UI-Thread (like the publishing of notifications). 

Additionally you can use the `NotificationTestHelper` to test notifications send from other threads as well. In this case you will need to provide a timeout (in milliseconds) as constructor parameter. The test helper will wait for the given amout of millis until it checks how many notifications where received. 

