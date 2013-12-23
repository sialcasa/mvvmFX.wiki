### What is Dependency Injection?

Dependency Injection is a design pattern that answers the question of how a class get references to instances of other classes it depends on. Instead of creating the instances by yourself (with the `new` operator) or getting them from a [factory](https://en.wikipedia.org/wiki/Factory_pattern) or [service locator](https://en.wikipedia.org/wiki/Service_locator_pattern), the references are passed into the class from outside, for example as a constructor parameter.

You can implement this design pattern by hand but there are also many frameworks available like [CDI](http://www.cdi-spec.org/), [Guice](http://code.google.com/p/google-guice/), [Spring Framework](http://projects.spring.io/spring-framework/) and [EJB](https://en.wikipedia.org/wiki/Enterprise_JavaBeans).

MvvmFX supports CDI and Guice as dependency injection frameworks out of the box. Other frameworks can be plugged in into mvvmFX but it's also possible to use mvvmFX without dependency injection at all. 


#### CDI/Weld Support

There is an [mvvmFX extension for CDI](https://github.com/sialcasa/mvvmFX/tree/develop/mvvmfx-parent/mvvmfx-cdi) available. To add CDI support you need to add the maven dependency:
    
    <dependency>
        <groupId>de.saxsys</groupId>
        <artifactId>mvvmFX-cdi</artifactId>
        <version>${mvvmfx-version}</version>
    </dependency>
    
This uses JBoss Weld as CDI implementation. 

Your application class should extend from `de.saxsys.jfx.mvvm.cdi.MvvmfxCdiApplication`.

Example:


    public class Starter extends MvvmfxCdiApplication{

        public static void main(String...args){
            launch(args);
        }
    
        @Inject
        private ViewLoader viewLoader;
    
        @Override
        public void start(Stage stage){
           // your code to initialize the view.
        }
    }
    
Another example can be seen at [mvvmfx-cdi-starter](https://github.com/sialcasa/mvvmFX/tree/develop/examples/mvvmfx-cdi-starter).


#### Guice Support

There is an [mvvmFX extension for Guice](https://github.com/sialcasa/mvvmFX/tree/develop/mvvmfx-parent/mvvmfx-guice) available. To add Guice support you need to add the maven dependency:

    <dependency>
        <groupId>de.saxsys</groupId>
        <artifactId>mvvmFX-guice</artifactId>
        <version>${mvvmfx-version}</version>
    </dependency>
    
This extension is based on [fx-guice](https://github.com/cathive/fx-guice). 


Your application class should extend from `de.saxsys.jfx.mvvm.guice.MvvmfxGuiceApplication`.

Example:


    public class Starter extends MvvmfxGuiceApplication {

        public static void main(final String[] args) {
            launch(args);
        }

        @Inject
        private ViewLoader viewLoader;

        @Override
        public void startMvvmfx(final Stage stage) throws Exception {
            // your code to initialize the view
        }

        @Override
        public void initGuiceModules(List<Module> modules) throws Exception {
            // add your guice modules here
        }
    }

    
Another example can be seen at [mvvmfx-guice-starter](https://github.com/sialcasa/mvvmFX/tree/develop/examples/mvvmfx-guice-starter).

#### Other Dependency Injection Frameworks

To plug in other dependency injection frameworks you have to use the `MvvmFX.setCustomDependencyInjector` method to set a callback of type `javafx.util.Callback<Class<?>,Object>`. 

This callback gets a class type as parameter and has to return an instance of the given type. Your implementation of this callback should return an instance that is created and managed by your dependency injection framework. This callback will be called when a fxml file is loaded to get an instance of the specified Code-Behind class (specified by the `controller` attribute).


#### No Dependency Injection

When no dependency injection framework is used nothing has to be done. In this case the code behind classes are instantiated by the FXMLLoader.


### What is the reason that mvvmFX needs special handling of dependency injection frameworks?

MvvmFX is based on the usage of FXML as view description technology. In the fxml file you specify the "Code behind" part of the View with the `controller` attribute.
By default this controller classes are instantiated by javafx's FXMLLoader to be able to inject view controls. 
To combine this with your dependency injection framework you need to tell the FXMLLoader where it can get controller instances. Internally this is done by FXMLLoader's
`setControllerFactory` method which is encapsulated by mvvmFX.



### Do I need Dependency Injection to use mvvmFX?

No, while dependency injection has many advantages you aren't forced to use it. MvvmFX can be used without dependency injection frameworks. 
