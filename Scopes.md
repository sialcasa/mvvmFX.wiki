```
public class PersonMasterDetailScope implements Scope {
	public ObjectProperty<Person> displayedPerson = ...

}    ```

`public class PersonMasterViewModel implements ViewModel {
	
	@InjectScope
	private TestScope scope;

	ObjectProperty<Person> selectedPerson = ...

	public ScopedViewModelA() {
	        ...
		scope.displayedPerson.bind(selectedPerson);
	        ...
	}	
}`

`public class PersonDetailViewModel implements ViewModel {
	
	@InjectScope
	private TestScope scope;

	ObjectProperty<Person> selectedPerson = ...

	public ScopedViewModelB() {
	        
		scope.displayedPerson.addListener((b,o,newSelectedPerson)->initViewModelWithPerson(newSelectedPerson));
	        
	}	
}`