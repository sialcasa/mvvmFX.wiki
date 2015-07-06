## de.saxsys.mvvmfx.FluentViewLoader

The `FluentViewLoader` class provides a fluent API to load views. You can use it for both [FxmlView](http://sialcasa.github.io/mvvmFX/javadoc/1.3.0/mvvmfx/de/saxsys/mvvmfx/FxmlView.html)s and [JavaView](http://sialcasa.github.io/mvvmFX/javadoc/1.3.0/mvvmfx/de/saxsys/mvvmfx/JavaView.html)s. The result of the loading is a [ViewTuple](http://sialcasa.github.io/mvvmFX/javadoc/1.3.0/mvvmfx/de/saxsys/mvvmfx/ViewTuple.html) that contains the loaded codeBehind, viewModel and the root element. 

### Load a fxml based view

For views that extend from `de.saxsys.mvvmfx.FxmlView`:

```java
ViewTuple viewTuple = FluentViewLoader.fxmlView(MyViewClass.class).load();

Parent root = viewTuple.getView();
```

### Load a java based view
For views that extend from `de.saxsys.mvvmfx.JavaView`:

```java
ViewTuple viewTuple = FluentViewLoader.javaView(MyViewClass.class).load();

Parent root = viewTuple.getView();
```

### Load a view with a ResourceBundle

```java
ResourceBundle resources = ...;
ViewTuple viewTuple = FluentViewLoader.fxmlView(MyViewClass.class).resourceBundle(resources).load();

Parent root = viewTuple.getView();
```

There are other parameters for special use cases like creating a custom controll with the fx:root-Element. This can be seen in the Example [helloworld-fx-root-example](https://github.com/sialcasa/mvvmFX/tree/develop/examples/mini-examples/fx-root-example). 