__de.saxsys.mvvmfx.utils.sizebinding.SizeBindingBuilder__

We often had the case, that an element should have the same size or at least the width of another element. You would have to do it on this way:

```java
ScrollPane a = new ScrollPane();
VBox b = new VBox();

a.minWidthProperty().bind(b.widthProperty());
a.minheightProperty().bind(b.heightProperty());
a.maxWidthProperty().bind(b.widthProperty());
a.maxheightProperty().bind(b.heightProperty());
```

With the SizeBindingBuilder class you can do things like:

```java
SizeBindingBuilder.bindSize().from(a).to(b);

SizeBindingBuilder.unbindSize().of(b);

SizeBindingsBuilder.bindWidth().from(b).to(a);

SizeBindingsBuilder.bindHeight().from(a).to(b);
```

With the fluent-api you can bind and unbind the `size` or only the `height`/`width` of two components to each other.
