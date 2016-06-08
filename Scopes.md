**This feature is currently in beta state. It was released as part of version 1.5.0 so that interested users can test the feature and provide feedback. Keep in mind that maybe some parts of the API may change in the future.**

### What are Scopes in mvvmFX?
A Scope in mvvmFX is a data context between ViewModels. They are used to decouple dependant ViewModels from each other. 

Scopes are classes that implement the marker interface 'de.saxsys.mvvmfx.Scope'. At runtime an instance of a scope can be injected into interested ViewModels so that they can work on the same data while not being dependent on each other.
Different parts of the application can use *different* instances of the *same* Scope type. An example for this is a component that can be reused in many places of the application. The component itself may be composed of multiple sub-components that share the same Scope instance. This scope instance has to be separated from the scope instance that is used by the component and it's subcomponents in another place of the application. 



###Example usage in a Master-Detail view

We want to create a master-detail component. In the 'MasterView' there may be a ListView that shows many elements and the user can select a specific element. The 'DetailView' then updates itself and shows details of the selected element. To do this we first create a scope class that contains the information that has to be shared between both components, in our example the id of the selected element.

```java
public class MasterDetailScope implements Scope {
    private StringProperty selectedElementId = new SimpleStringProperty();

    public StringProperty selectedElementIdProperty() {
        return selectedElementId;
    }
}
```

In the 'MasterViewModel' we will have an observable list of all available elements that can be visualized by the 'MasterView' in form of a javaFX ListView or some other component. Additionally our 'MasterViewModel' needs to provide a Property for the selected element so that the View can change the selection based on the user interaction.
In this example we create a wrapper method for the property of the scope. **Do not pass the Scope instance itself to the View. Views shouldn't know about such implementation details**.

```java
public class MasterViewModel implements ViewModel {

    @InjectScope
    private MasterDetailScope scope;

    private ObservableList<String> allElementIds = ...

    // bind to the selected item in the ListView
    public StringProperty selectedElementIdProperty() {
        return scope.selectedElementIdProperty();
    }

    // may be bound to a ListView in the view component
    public ObservableList<String> allElementIds() {
        return allElementIds;
    }
}
```

In the 'DetailViewModel' we listen for changed of the selected id and load new data when the user changes the selection so that the 'DetailView' can show the new informations.

```java
public class DetailViewModel implements ViewModel {
    @InjectScope
    private MasterDetailScope scope;
    
    public void initialize() {
        scope.selectedElementIdProperty().addListener((obs, oldV,newV) -> {
            // load data for the selected id
        }
    }
    ...
}
```

To define where the scope is available we have to define a **ScopeProvider**. This is done by using the annotation 'de.saxsys.mvvmfx.ScopeProvider' on a ViewModel class. After that the Scope is available in this ViewModel and all ViewModels that are below the ViewModel in the hierarchy. By defining a new ScopeProvider in another part of the application you can separate the Scope visibility for different parts of the application.


**ParentView.fxml
```xml
<?xml version="1.0" encoding="UTF-8"?>
...
<HBox fx:controller="ParentView">
    <children>
        <fx:include source="MasterView.fxml" />
        <fx:include source="DetailView.fxml" />
    </children>
</HBox>
```

**ParentViewModel.java**
```java
@ScopeProvider(scopes = {MasterDetailScope.class})
public class ParentViewModel implements ViewModel {
}
```

Both 'MasterView'/'MasterViewModel' and 'DetailView'/'DetailViewModel' are children of 'ParentView'/'ParentViewModel'. We declare 'ParentViewModel' as a *ScopeProvider* of 'MasterDetailScope'.
This way both 'MasterViewModel' and 'DetailViewModel' will get the same instance of 'MasterDetailScope' injected so they can both act on the same data while not having any dependency to each other. If in the future another component is added that needs informations of the 'MasterDetailScope' it can be done without having to change any code in either 'MasterViewModel' or 'DetailViewModel'. 

