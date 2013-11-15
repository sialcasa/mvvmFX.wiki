
__de.saxsys.jfx.mvvm.base__

This package contains the base classes for a __View__ and a __ViewModel__. The __View__ is the code behind (Controller class) of a __FXML__ file and implements the interface __javafx.fxml.Initializable__. Every __View__ does have a reference to exactly one __ViewModel__ which is declared by using generics.

Example for a __View__ and the belonging __ViewModel__

```
public class PersonView extends View<PersonViewModel>{
...
}
```
__If you create View the belonging ViewModel will be created automatically. You can get the instance by using getViewModel() on the View Class__

```
public class PersonViewModel implements ViewModel{
...
}
```

__de.saxsys.jfx.mvvm.base.viewmodel.util__

__de.saxsys.jfx.mvvm.base.viewmodel.util.itemlist__

This class provides a __ItemList__ which maps from an Object representation to a String. You can use this to map lists from the model to the view on an abstract way. In addition there is a __SelectableItemList__ which provides an addition funcitonality to select an index by setting the index value __OR__ an object in the object list.
__ incomplete documentation __ 