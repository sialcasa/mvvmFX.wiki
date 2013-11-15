### ListenerCleaner ###
__de.saxsys.jfx.mvvm.utils.ListenerCleaner__

This class is used for housekeeping of listeners. If you have an element which registers Listeners to a long living Property you have to remove the listener by hand when you want to throw the element away.

You can use the Interface ICleanable to make your element cleanable. You should call the clean function of the element, when you remove it from the scene graph / throw it away. 

```
public class CustomPane extends Pane implements ICleanable{

@Inject
ListenerCleaner cleaner;

	public CustomPane(SomeLongLiving longLiving){
		ChangeListener<Double> listener = new ChangeListener().......
	
		longLiving.fooProperty().addListener(listener);
		cleaner.put(longLiving.fooProperty(),listener);
	}
	
	@Override
	public void clean(){
		//Kills all Listeners
		cleaner.clean();
	}

}
```