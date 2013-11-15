###2 new Custom Application Type###
####__MvvmGuiceApplication__ instead of __javafx.Application__ for Guice support####

```
public class Starter extends MvvmGuiceApplication {

	public static void main(final String[] args) {
		launch(args);
	}

	@Override
	public void start(final Stage stage) throws Exception {
	}

	@Override
	public void initGuiceModules(List<Module> modules) throws Exception {
		//add Guice Modules if you want
	}

}
```
####__MvvmCdiApplication__ instead of __javafx.Application__ for CDI-Weld support####

```
public class Starter extends MvvmCdiApplication{
	
	public static void main(String...args){
		launch(args);
	}
}
```

in addition you have to provide an App class, which receives the StartUp Event of the weld-container

```
	public class App {

	// Get the MVVM View Loader
	@Inject
	private ViewLoader viewLoader;

	/**
	 * Listen for the {@link StartupEvent} and create the main scene for the
	 * application.
	 */
	public void startApplication(@Observes StartupEvent startupEvent) {
		Stage stage = startupEvent.getPrimaryStage();

		final ViewTuple tuple = viewLoader
				.loadViewTuple(MainContainerView.class);
		// Locate View for loaded FXML file
		final Parent view = tuple.getView();

		final Scene scene = new Scene(view);
		stage.setScene(scene);
		stage.show();
		}
	}
}
```
