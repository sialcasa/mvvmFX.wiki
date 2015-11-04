Internationalization and ResourceBundles are part of every big application. MvvmFX supports developers with the handling of resourceBundles.

## Global ResourceBundles

You can define a global ResourceBundle that is used for all views in the whole application. This is done with the static method `MvvmFX.setGlobalResourceBundle(ResourceBundle bundle)`. 

```java
public class MyApp extends Application {

    public void start(Stage stage) throws Exception {
        ResourceBundle bundle = ResourceBundle.getBundle("myapp");

        MvvmFX.setGlobalResourceBundle(bundle);

        Parent root = FluentViewLoader.fxmlView(MyView.class).load().getView();
        stage.setScene(new Scene(root));
        stage.show();
    }
}
```

## Provide ResourceBundle when loading a view.
The fluent API of the `FluentViewLoader` provides the possibility to use a resourceBundle for
the view that is loaded. 

```java
FluentViewLoader.fxmlView(MyView.class).resourceBundle(bundle).load();
``` 
This bundle will be merged with the global resourceBundle (if any) so that a view has access to both the global resources and the per-view resources. Durring the merge the per-view resourceBundle has a higher priority then the global one. This means that if there is a value with the key "mykey" in the global and in the per-view bundle, the value from the global bundle will be lost and only the value from the per-view bundle will be available.


## Use a specific ResourceBundle for an included FXML file.
When using FXML it is possible to include other FXML files (via `fx:include`). You can define resourceBundle in the `fx:include` tag that will be used when the sub FXML file is loaded.

Beispiel aus [Contacts-Example](https://github.com/sialcasa/mvvmFX/blob/develop/examples/contacts-example/src/main/resources/de/saxsys/mvvmfx/examples/contacts/ui/main/MainView.fxml#L10):

```xml
<fx:include source="../menu/MenuView.fxml" resources="menu"/>
```

Again the included resourceBundle will be merged with the global and per-view resourceBundle.

## Injection of ResourceBundles
Like with standard JavaFX it is possible to inject the ResourceBundle in the "controller" class (in mvvmFX terms the "view" class or "codeBehind"). This is possible with mvvmFX too. 

Additionally you can inject the ResourceBundle into your ViewModel. To do this you need to use the annotation `@InjectResourceBundle`.

