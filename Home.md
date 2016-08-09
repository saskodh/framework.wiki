#Welcome to the Framework wiki!


###[Work in progress...]


***

# Table of Contents

1. [Getting started](#getting-started)
  1. [Setting up a project](#setting-up-a-project)
1. [The IoC container](#the-ioc-container)
  1. [The Application context](#the-application-context)
    1. [Initializing the application context](#app-context-initializing)
  1. [Configuration class](#configuration-class)
    1. [Component scan](#component-scan)
    1. [Property source](#property-source)
    1. [Importing configurations](#importing-configurations)
    1. [Activating profiles](#activating-profiles)
  1. [Component class](#component-class)
    1. [Profiles](#profiles)
    1. [Qualifiers](#qualifiers)
    1. [PostConstruct and PreDestroy](#postconstruct-and-predestroy)
  1. [Dependency injection](#dependency-injection)
    1. [Insert](#insert)
    1. [Autowire](#autowire)
    1. [Value](#value)
  1. [Environment](#environment)
  1. [Post processors](#post-processors)
1. [The Web](#the-web)
  1. [The Dispatcher](#the-dispatcher)
  1. [Controller class](#controller-class)
    1. [Request mapping](#request-mapping)
    1. [View handling](#view-handling)
  1. [Interceptors](#interceptors)
1. [Data Access](#data-access)
  1. [Caching](#caching)
1. [Testing](#testing)

***

# [Getting started](#getting-started)

Framework is a JavaScript framework inspired by [Spring](https://spring.io/) and based on [EcmaScript6](http://es6-features.org/), [TypeScript](https://www.typescriptlang.org/), [node.js](https://nodejs.org/) and [Express.js](https://expressjs.com/). It implements many of Spring's features, like Inversion of Control (IoC), component scanning, dependency injection, MVC, decorators (annotations in java) and more. Developers familiar with java/Spring web programming will have an easy time using Framework.

##[Setting up a project](#setting-up-a-project)
- git clone https://github.com/saskodh/framework.git // clone the project from GitHub
- cd framework // go inside the project folder
- npm install // install the dependencies
- npm run build // run the build (from shell, in windows cmd will fail)	

After a successful build the files will be compiled in the ./dist directory. Before you start touching files it's recommended to start the TypeScript compiler in 'watch' mode with the provided tsconfig.json.
- tsc -w 
- or enable TypeScript compiler from your IDE (ex. WebStorm)
		
Probably at the same time you would want to test the code in a separate npm project that declares the framework as a dependency (and that's also recommended). To be able to do that we need to declare the framework project as local npm dependency. We can do that with running the following commands:
- cd ./framework/dist/src
- npm link
- cd ./framework-showcase
- npm link @sklechko/framework
- cd "path/yourProject"
- npm link @sklechko/framework

Or If you want to start off of the showcase project, here is how to start it:
- git clone https://github.com/saskodh/framework-showcase.git // clone the project from GitHub
- cd framework-showcase // go inside the project folder
- npm install
- typings install
- npm link @sklechko/framework
- npm run start

***

# [The IoC container](#the-ioc-container)

## [The Application context](#the-application-context)
Every Framework application requires an instance of `ApplicationContext` to function.

### [Initializing the application context](#app-context-initializing)
The application context is initialized by its constructor and its `start()` method.  
The constructor does the following things:
- Initializes the dispatcher (which creates the Router)
- Gets the data out of the `@Configuration()` class
- Initializes the `Environment` with all its different properties and profiles.
- Loads the components with component scan.

`applicationContext.start()` is an async method and it does the following things:
- Initializing the components
- Wiring the components
- Running post construction
- Running post processors

## [Configuration class](#configuration-class)

Note: All other configuration-related decorators need to be put above the `@Configuration()` decorator.
### [Component scan](#component-scan)
In order to do the component scan on your `@Component()` classes, you need to put the `@ComponentScan(path)` decorator on the `@Configuration()` class. `path` is the root directory from witch to do the component scan. It scans recursively into sub-directories. The scanning itself takes place during the initialization of the application context.

Note: Please use `__dirname` when you want to specify a relative path.  
Note: Make sure NOT to component scan over the Framework files, which usually happens when you component scan on your project root.
### [Property source](#property-source)
In order to import properties from a JSON file, you need to put the `@Propertysource(path)` decorator on the `@Configuration()` class. `path` is the path to the JSON file. The properties get imported during the initialization of the application context and they end up as the `Environment.applicationProperties`.

Note: Please use `__dirname` when you want to specify a relative path.  
Note: Be careful of the order of your `@PropertySource()` and `@Import()` decorators, as they are executed bottom-up and if you have properties with the same key, the topmost decorator overrides the rest.
### [Importing configurations](#importing-configurations)
For modularizing configurations the `@Import()` decorator is used. It allows for loading components, propertySources and componentScans from other configuration classes. The arguments should be the other configuration classes.

Here is the example from the [Frmework-showcase](https://github.com/saskodh/framework-showcase/blob/master/src/app/AppConfig.ts)
```
@Import(ControllersConfig, RepositoriesConfig, ServicesConfig)
@PropertySource(__dirname+'/../resources/app.properties.json')
@Configuration()
export class AppConfig {}
```
### [Activating profiles](#activating-profiles)

## [Component class](#component-class)
The `@Component()` decorator is similar to Spring's `@Bean` annotation. It is put on classes to mark them as components, which are processed by the `@ComponentScan()` and initialized and wired with `applicationContext.start()`.

Note: All other component-related decorators need to be put above the `@Component()` decorator.
### [Profiles](#profiles)

### [Qualifiers](#qualifiers)

### [PostConstruct and PreDestroy](#postconstruct-and-predestroy)

Note: Don't forget to do `applicationContext.registerExitHook()` if you want to use `@PreDestroy()`.
## [Dependency injection](#dependency-injection)
Dependency injection (DI) is a process whereby objects define their dependencies, that is, the other objects they work with, only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse, hence the name Inversion of Control (IoC), of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of classes, or the Service Locator pattern.

Code is cleaner with the DI principle and decoupling is more effective when objects are provided with their dependencies. The object does not look up its dependencies, and does not know the location or class of the dependencies. As such, your classes become easier to test, in particular when the dependencies are on interfaces or abstract base classes, which allow for stub or mock implementations to be used in unit tests.
###[Insert](#insert)
`@Insert()` is the decorator mostly used for dependency injection. It must be put on a property in a class which is a `@Component()`. The wiring can either be done in two ways
- By type-checking the class of the property. Keep in mind that interfaces are only present in TypeScript and are removed during transpiling to JS, so this way doesn't work for them.
- With a token (a Symbol object) as a parameter to the `@Inject()`, which is also provided to the `@Component()` that needs to be injected with the [`@Qualifier()` decorator](#qualifiers).
```
let token = Symbol('token');
@Qualifier(token)
@Component()
class MyClass {}

@Component()
class MyOtherClass {
    @Insert()
    propertyWiredByType: MyClass;
    @Insert(token)
    propertyWiredByToken;
    //...
}
```
If `@Insert()` is used on a property which is not an Array<T>, then it might throw errors "No such component", when no component is found, or "Ambiguous injection" when multiple are found. 

If `@Insert()` is used on a property which is an Array<T>, then an array will be injected of all components that match the token (Symbol) passed to the `@Insert()`. In this case a token must be passed to the decorator, as type-checking doesn't work. This is useful for example in the observer pattern.
```
let observerToken = Symbol('token');
interface IObserver {
    notify();
}

@Qualifier(observerToken)
@Component()
class ConcreteObserverA {...}
// more observers

@Component()
class Subject {
    @Insert((observerToken)
    observers: Array<Observer>;

    notifyObservers(){
        for (let observer in observers)
            observer.notify();
    }
    //...
}
```
###[Autowire](#autowire)
`@Autowire()` is just an alias of `@Insert()` when it takes no parameters, so it can only be used with type-check wirings.
###[Value](#value)
`@Value()` is used to inject property values (from all kinds of property sources, according to their order) into properties of a `@Component()` class. The key for the property needs to be passed to the decorator as an argument. If the property exists a string is injected, if it doesn't then the property is undefined.
##[Environment](#environment)
The `Environment` is an abstraction integrated in the application context that models two key aspects of the application environment: profiles and properties. It is available via `applicationContext.getenvironment()`.

A profile is a named, logical group of component definitions to be registered with the container only if the given profile is active. Components may be assigned to a profile via annotations. The role of the Environment object with relation to profiles is in determining which profiles (if any) are currently active, and which profiles (if any) should be active by default.

Properties play an important role in almost all applications, and may originate from a variety of sources: properties files, node properties, system environment variables, process properties, decorators. The role of the Environment object with relation to properties is to provide the user with a convenient service interface for configuring property sources and resolving properties from them.
##[Post processors](#post-processors)

***

# [The Web](#the-web)
Framework projects are usually based on the MVC pattern and use Express.js as a webApp, although the user can choose to use something else. Framework exposes an express router (`applicationContext.getRouter()`) which the user can integrate into his application. From the [showcase](https://github.com/saskodh/framework-showcase/blob/master/src/app/WebAppInitializer.ts):
```
this.app = express();
//...
if (applicationContext) {
    await applicationContext.start();
    initializer.getApplication().use(applicationContext.getRouter());
}
//...
initializer.getApplication().listen(this.PORT, function () {
    resolve(true);
});
```
##[The Dispatcher](#the-dispatcher)

##[Controller class](#controller-class)
A `@Controller()` class is a `@component()` which handles the HTTP requests, according to the MVC pattern.
###[Request mapping](#request-mapping)
The `@RequestMapping()` decorator can be put either on a `@Controller()` class or on its methods. When it is put on the class it is used to set the prefix for the paths on all RequestMappings on its methods. When it is put on a method it registers the method to the specified path and `RequestMethod`

Here is the example from the [Frmework-showcase](https://github.com/saskodh/framework-showcase/blob/master/src/app/controllers/TodoController.ts)
```
@RequestMapping({ path: '/todos' })
@Controller()
export class TodoController {

    //...

    @RequestMapping({ path: '/getAll', method: RequestMethod.GET })
    async getAllTodos() {
        return await this.todoService.getAll();
    }

    @RequestMapping({ path: '/:id', method: RequestMethod.GET})
    async getTodo(request: Request) {
        let id = request.params.id;
        return await this.todoService.get(id);
    }
    //...
}
```
Notice the extraction of arguments from the URL path in the example.
###[View handling](#view-handling)
The view handling is done with the `@View()` decorator. `@View()` can only be used above `@RequestMapping()` and it forces the dispatcher to do `response.render(viewName, methodResult)` instead of `response.json(methodResult)`. `viewName` is the argument passed to the `@View()` decorator, if nothing is passed, then the method name is used.  
Here is the example from the [Frmework-showcase](https://github.com/saskodh/framework-showcase/blob/master/src/app/controllers/GreetingsController.ts)
```
@View("sayHi")
@RequestMapping({ path: '/sayHello/:name', method: RequestMethod.GET })
async sayHello (request: Request) {...}

@View()
@RequestMapping({ path: '/hi', method: RequestMethod.GET })
async sayHi() {...}
```
Keep in mind you need to set up the view-handling properties of the application yourself. [showcase example](https://github.com/saskodh/framework-showcase/blob/master/src/app/WebAppInitializer.ts):
```
//view setup
this.app.set('views', path.join(__dirname, '../views'));
this.app.set('view engine', 'ejs');
```
##[Interceptors](#interceptors)
An `@Interceptor()` class is a `@Component()` which has methods for intercepting a HTTP request. The `Interceptor` interface defines the three methods (`preHandle(...)`, `postHandle(...)`, `afterCompletion(...)`), but it doesn't have to be implemented, as the interceptor might only use some methods. Although it is recommended to use at least one method from the `Interceptor` interface on classes decorated with `@Interceptor()`.

`preHandle(request, response)` is called *before* the actual handler is executed.  
When this method returns true or undefined, the handler execution chain will continue; when it returns false, then the Dispatcher assumes the interceptor itself has taken care of requests (and, for example, rendered an appropriate view) and does not continue executing the other interceptors and the actual handler in the execution chain.

`postHandle(request, response)` is called *after* the actual handler is executed.

`afterCompletion(request, response)` is called after the complete request has finished.

// TODO: change link URL one interceptors are merged in master  
Here is the example from the [Frmework-showcase](https://github.com/saskodh/framework-showcase/blob/FS%2311_Interceptors/src/app/interceptors/TestInterceptor.ts)

```
@Interceptor()
export class TestInterceptor implements Interceptor {

    preHandle(request, response) {
        if(request.originalUrl === '/hi'){
            response.preHandleProperty = 'interceptor preHandling works!';
        }
    }

    postHandle(request, response) {
        if(request.originalUrl === '/hi'){
            response.$$frameworkData.model.postHandleProperty = 'interceptor postHandling works!';
        }
    }

    afterCompletion(request, response) {
        if(request.originalUrl === '/hi'){
            console.log('interceptor afterCompletion works!');
        }
    }
}
```
***

#[Data Access](#data-access)

##[Caching](#caching)

***

# [Testing](#testing)