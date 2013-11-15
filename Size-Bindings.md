### SizeBindings ###
__de.saxsys.jfx.mvvm.utils.SizeBindings__

We often had the case, that an element should have the same size or at least the width of another element. You would have to do it on this way:

```
a.minWidthProperty().bind(b.widthProperty());
a.minheightProperty().bind(b.heightProperty())
a.maxWidthProperty().bind(b.widthProperty());
a.maxheightProperty().bind(b.heightProperty())
```

With the SizeBindings class you can do instead things like

```
SizeBindings.bindSize(a,b);
```
