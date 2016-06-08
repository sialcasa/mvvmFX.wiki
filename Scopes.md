**This feature is currently in beta state. It was released as part of version 1.5.0 so that interested users can test the feature and provide feedback. Keep in mind that maybe some parts of the API may change in the future.**

### What are Scopes in mvvmFX?
A Scope in mvvmFX is a data context between ViewModels. They are used to decouple dependant ViewModels from each other. 

Scopes are classes that implement the marker interface 'de.saxsys.mvvmfx.Scope'. At runtime an instance of a scope can be injected into interested ViewModels so that they can work on the same data while not being dependent on each other.
Different parts of the application can use *different* instances of the *same* Scope type. An example for this is a component that can be reused in many places of the application. The component itself may be composed of multiple sub-components that share the same Scope instance. This scope instance has to be separated from the scope instance that is used by the component and it's subcomponents in another place of the application. 



###API - Use @Inject or the ScopeStore

```java
public class MasterDetailScope implements Scope {
    private StringProperty selectedElementId = new SimpleStringProperty();

    public StringProperty selectedElementIdProperty() {
        return selectedElementId;
    }
}
```

```java
public class MasterViewModel implements ViewModel {

    @InjectScope
    private MasterDetailScope scope;

    private ObservableList<String> allElementIds = ...

    public void initialize (){
        scope1.myScopeStringProperty().addListener(b,oldValue,newValue)->System.out.println(newValue));
        scope2.myScopeBooleanProperty().addListener(b,oldValue,newValue)->System.out.println(newValue));
    }

    pub
}
```

```java
public class SomeViewModel2 implements ViewModel {
    private TestScope scope1;
    private TestScope scope2;

    SomeViewModel2 (){
        //Global Instance of the Scope-type will returned 
        scope1 = ScopeStorage.get(TestScope.class);

        //returns the scope for this ID
        scope2 = ScopeStorage.get(TestScope.class, "cooldId2");
		
        //The property changes will cause a Syso in SomeViewModel1
        scope1.myScopeStringProperty().set("Communicate to other ViewModels");
        scope2.myScopeBooleanProperty().set(true); 
    }
}
```

#Examples

A good example are Master/Detail Views where you have ViewModels for Master and Detail. In this case you have to transport the information of the current selection from the Master-ViewModel to the Detail-ViewModel. 

```java
public class PersonMasterDetailScope implements Scope {

    public ObjectProperty<Person> displayedPerson = new SimpleObjectProperty<>();
    //Some logic which sets the displayed person - for example when the user chooses an element in the master list
    ...
}
```    

```java
public class PersonMasterViewModel implements ViewModel {
	
    @InjectScope
    private TestScope scope;

    ObjectProperty<Person> selectedPerson = new SimpleObjectProperty<>();

    public PersonMasterViewModel () {
        ...
        scope.displayedPerson.bind(selectedPerson);
        ...
    }	
}
```

```java
public class PersonDetailViewModel implements ViewModel {
	
    @InjectScope
    private TestScope scope;

    public PersonDetailViewModel () {      
        scope.displayedPerson.addListener((b,o,newSelectedPerson)->initViewModelWithPerson(newSelectedPerson));
    }	
}
```