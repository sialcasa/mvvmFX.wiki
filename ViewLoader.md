__de.saxsys.jfx.mvvm.viewloader__

The __ViewLoader__ loads tuples of a given FXML file. The tuple carries the code behind part (controller class) and the loaded __node__ which is represented by the FXML.

You have two options to use the __ViewLoader__
##### Use ViewLoader with resource path#####
```
@Inject
private ViewLoader viewLoader;

[…]

viewLoader.loadViewTuple("resource/path/to/FXML")
```
##### Use ViewLoader by a given code behind class#####
The FXML File which is related to the code behind part has to be in the corresponding resource folder and has to have the same name like the code behind!

If the code behind class is __de.saxsys.PersonView__ the FXML has to be in the resource folder __de/saxsys__ and has to be named __PersonView.fxml__.

```
@Inject
private ViewLoader viewLoader;

[…]

viewLoader.loadViewTuple(CodeBehind.class);
```
