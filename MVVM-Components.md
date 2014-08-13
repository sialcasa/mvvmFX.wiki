__de.saxsys.mvvmfx__

This package contains the interfaces and classes that are needed for the basic Model-View-ViewModel pattern.

### de.saxsys.mvvmfx.FxmlView

This interface has to be implemented as a marker for Views that are using FXML to describe ui. According to the [[Naming Conventions]] there has to be a FXML file with the same name as the class in the same package.

### de.saxsys.mvvmfx.JavaView

This interface has to be implemented as a marker for Views that are directly implementing the UI in java Code.
It's common that a View class implementing this interface does also extend from a JavaFX component class like `VBox` or `Control`.


### de.saxsys.mvvmfx.ViewModel

This interface has to be implemented by the ViewModel. There is no special naming convention for the ViewModel but it's recommended to match the name of the View. For example when your View is named "PersonView" a good name for the ViewModel would be "PersonViewModel".

### de.saxsys.mvvmfx.InjectViewModel

This annotation is used to tell the mvvmFX framework to inject the corresponding ViewModel into the View. 

The typical usage can be seen in this example:

```
public class PersonView implements FxmlView<PersonViewModel> {
    @InjectViewModel
    private PersonViewModel viewModel;
    ...
}
```

It is garanteed that the viewModel will be injected before the `initialize` method of the View is called. This is true for both the explicit `initialize` method that has to be implemented when you use JavaFX`s [javafx.fxml.Initializeable](http://download.java.net/jdk8/jfxdocs/javafx/fxml/Initializable.html) interface and the implicit `initialize` method that is based on naming conventions of the FXMLLoader (see [here](http://download.java.net/jdk8/jfxdocs/javafx/fxml/Initializable.html)).


### de.saxsys.mvvmfx.FluentViewLoader

This class provides a fluent API to load Views. For more informations see [[FluentViewLoader]].

### de.saxsys.mvvmfx.ViewTuple

The class `ViewTuple` is the result that you get when you load a view with the *FluentViewLoader*. 
This class contains references to the loaded codeBehind class, the ViewModel and the root node that can be added to the Scene-Graph of your application. 


