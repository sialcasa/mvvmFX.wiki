
The idea of MVVM is to separate the state and behaviour from the appearance and structure of the UI. 
To do this MVVM defines components with clear responsibilities and the releationship between this components.

#### View

The **View** defines *how* the UI looks like, what controls are used and what layout does the UI has. The View doesn't contain any logic. For example the View only knows that there is a button but not under which conditions this button is enabled or disabled and what really happens when the button is pressed.  

#### ViewModel

The **ViewModel** represents the state of the View. It has instance variables to hold all values for all controls of the view and other values that define the state of the UI. 
For example when the View has a button that is enabled or disabled under some conditions the ViewModel has a boolean property that indicates whether the button is enabled or disabled. 
But the *ViewModel* does **not** know any specific controls. It doesn't know if there is a normal button in the View or another action controls. It only defines when this action control is enabled or disabled.

The **ViewModel** contains all UI logic that is needed to define the current state of the UI. Additionally the *ViewModel* has the responsibility to mediate between the *View* and the *ViewModel*.

#### Model

What the **Model** looks like depands on the application you are building. You can think of it as "the rest of the application". The Pattern *MVVM* doesn't specify the Model in detail. Typically the Model will contain the business logic and the data persistence of your application. The only thing that is important is that the *Model* may not be UI specific.

#### Relationship between Model, View and ViewModel

The visibility between the components is clearly defined: The *View* knows the *ViewModel* but not the *Model*. The *ViewModel* knows the *Model* but **not** the *View*. The *Model* knows neither.

The *ViewModel* contains the state of the UI. This is implemented with so called "Properties" that support Data-Binding. The *View* knows the *ViewModel* and can bind itself to the state defined in the *ViewModel*. This way the *View* is updated automatically when the state in the *ViewModel* changes. 

The *View* can call methods on the *ViewModel* for example when a button is pressed. In this case the *ViewModel* decides what should happend when the method is called. For example the *ViewModel* could do some validation. In the end the *ViewModel* will call some action on the *Model*. The *Model* could be some kind of *Business Facade* that encapsulates the business logic to the outside. 


### Benefits of MVVM

The biggest benifit of MVVM is that the whole UI logic is encapsulated in a class (the *ViewModel*) that doesn't have UI specific dependencies. This means that you can write simple Unit-Test for the *ViewModel* without the need of bootstrapping the Application/UI. 
This shouldn't be underestimated: Testing the UI is typically a hard task because you will need integration tests in a classical development scenario. To verify that some actions in the UI are only possible under specific conditions in your test you will have to startup the application and use some sort of robot to click through the ui to reproduce the desired state and to trigger the actions that should be verified. To write this sort of test is time consuming and error prone. In addition most of the time it isn't easy to run this sort of test in an automated way because it takes a lot more time for the test execution and it needs a graphical environment installed. This can be a problem on build servers. 