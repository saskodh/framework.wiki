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

###[Insert](#insert)

###[Autowire](#autowire)

###[Value](#value)
`@Value()` is used to inject property values into properties of a `@Component()`. The key for the property needs to be passed to the decorator as an argument.
##[Environment](#environment)
The `Environment` is an abstraction integrated in the application context that models two key aspects of the application environment: profiles and properties.

A profile is a named, logical group of component definitions to be registered with the container only if the given profile is active. Components may be assigned to a profile via annotations. The role of the Environment object with relation to profiles is in determining which profiles (if any) are currently active, and which profiles (if any) should be active by default.

Properties play an important role in almost all applications, and may originate from a variety of sources: properties files, node properties, system environment variables, process properties, decorators. The role of the Environment object with relation to properties is to provide the user with a convenient service interface for configuring property sources and resolving properties from them.
##[Post processors](#post-processors)

***

# [The Web](#the-web)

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
```
Notice the extraction of arguments from the URL path in the example.
###[View handling](#view-handling)
The view handling is done with the `@View()` decorator. `@View()` can only be used above `@RequestMapping()` and it forces the dispatcher to do `response.render(viewName, methodResult)` instead of `response.json(methodResult)`. `viewName` is the argument passed to the `@View()` decorator, if nothing is passed, then the method name is used.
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