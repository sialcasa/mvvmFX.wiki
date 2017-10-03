**MVVM** is a WPF ( **.NET** ) specific pattern. WPF and JavaFX does have parallels like Databinding and descriptive UI declaration (FXML/XAML). That is the reason we tried to adopt best practices of the development with WPF.

### Short overview ###
You have 2 options to implement MVVM with JavaFX. It depends whether you want to use JavaFX-Properties in your model or not. 

If **not**, you should go for the first image.

<img src="http://buildpath.de/mvvm/mvvm.png" alt="Drawing" width="200px" style="width: 200px;padding-left:20px;"/>
<img src="http://buildpath.de/mvvm/mvvm_2.png" alt="Drawing" width="200px" style="width: 200px;padding-left:60px;"/>

If **yes** go for the second image. If you use Properties in your model, you have the benefit of using their databinding and the observer mechanism.

[[MVVM-in-more-detail|MVVM-in-more-detail]]

### Further information ###

[Short description](http://msdn.microsoft.com/en-us/library/hh848246.aspx "Short Description")

[Long description](http://msdn.microsoft.com/en-us/magazine/dd419663.aspx "Long Description")


### How to implement ###
<img src="http://buildpath.de/mvvm/mvvm_steps.png" alt="Drawing" style="width: 500px;padding:50px;"/>