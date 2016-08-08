#Welcome to the Framework wiki!


###[Work in progress...]


***

# Table of Contents

1. [Getting started](https://github.com/saskodh/framework/wiki/Home#getting-started)
  1. [Setting up a project](https://github.com/saskodh/framework/wiki/Home#setting-up-a-project)
1. [The IoC container](https://github.com/saskodh/framework/wiki/Home#the-ioc-container)
  1. [The Application context](https://github.com/saskodh/framework/wiki/Home#the-application-context)
  1. [Configuration class](https://github.com/saskodh/framework/wiki/Home#configuration-class)
    1. [Component scan](https://github.com/saskodh/framework/wiki/Home#component-scan)
    1. [Property source](https://github.com/saskodh/framework/wiki/Home#property-source)
    1. [Importing configurations](https://github.com/saskodh/framework/wiki/Home#importing-configurations)
    1. [Activating profiles](https://github.com/saskodh/framework/wiki/Home#activating-profiles)
  1. [Component class](#component-class)
    1. [Profiles](https://github.com/saskodh/framework/wiki/Home#profiles)
    1. [Qualifiers](https://github.com/saskodh/framework/wiki/Home#qualifiers)
    1. [PostConstruct and PreDestroy](https://github.com/saskodh/framework/wiki/Home#postconstruct-and-predestroy)
  1. [Dependency injection](https://github.com/saskodh/framework/wiki/Home#dependency-injection)
    1. [Insert](https://github.com/saskodh/framework/wiki/Home#insert)
    1. [Autowire](https://github.com/saskodh/framework/wiki/Home#autowire)
    1. [Value](https://github.com/saskodh/framework/wiki/Home#vaue)
  1. [Environment](https://github.com/saskodh/framework/wiki/Home#environment)
  1. [Post processors](https://github.com/saskodh/framework/wiki/Home#post-processors)
1. [The Web](https://github.com/saskodh/framework/wiki/Home#the-web)
  1. [The Dispatcher](https://github.com/saskodh/framework/wiki/Home#the-dispatcher)
  1. [Controller class](https://github.com/saskodh/framework/wiki/Home#controller-class)
    1. [Request mapping](https://github.com/saskodh/framework/wiki/Home#request-mapping)
    1. [View handling](https://github.com/saskodh/framework/wiki/Home#view-handling)
  1. [Interceptors](https://github.com/saskodh/framework/wiki/Home#interceptors)
    1. [Pre handle](https://github.com/saskodh/framework/wiki/Home#pre-handle)
    1. [Post handle](https://github.com/saskodh/framework/wiki/Home#post-handle)
    1. [After completion](https://github.com/saskodh/framework/wiki/Home#after-completion)
1. [Data Access](https://github.com/saskodh/framework/wiki/Home#data-access)
  1. [Caching](https://github.com/saskodh/framework/wiki/Home#caching)
1. [Testing](https://github.com/saskodh/framework/wiki/Home#testing)


***

# [Getting started](#getting-started)

Framework is a JS framework inspired by [Spring](https://spring.io/) and based on [ES6](http://es6-features.org/ "EcmaScript 6"), [TS](https://www.typescriptlang.org/ "TypeScript"), [node.js](https://nodejs.org/) and [Express.js](https://expressjs.com/). It implements many of Spring's features, like IoC, component scanning, dependency injection, MVC, decorators (annotations in java) and more. Developers familiar with java/Spring web programming will have an easy time using Framework.

##[Setting up a project](https://github.com/saskodh/framework/wiki/Home#setting-up-a-project)

***

# [The IoC container](#the-ioc-container)

## [The Application context](#the-application-context)

## [Configuration class](#configuration-class)

### [Component scan](#component-scan)

Note: make sure NOT to component scan over the Framework files, which usually happens when you component scan on your project root.
### [Property source](#property-source)

### [Importing configurations](#importing-configurations)

### [Activating profiles](#activating-profiles)

## [Component class](#component-class)
The `@Component` decorator is similar to Spring's `@Bean` annotation. It is put on classes to mark them as components, which are processed by the `@ComponentScan` and initialized and wired with `applicationContext.start()`.
### [Profiles](#profiles)

### [Qualifiers](#qualifiers)

### [PostConstruct and PreDestroy](#postconstruct-and-predestroy)

## [Dependency injection](#dependency-injection)

###[Insert](#insert)

###[Autowire](#autowire)

###[Value](#vaue)

##[Environment](#environment)

##[Post processors](#post-processors)

***

# [The Web](#the-web)

##[The Dispatcher](https://github.com/saskodh/framework/wiki/Home#the-dispatcher)

##[Controller class](https://github.com/saskodh/framework/wiki/Home#controller-class)

###[Request mapping](https://github.com/saskodh/framework/wiki/Home#request-mapping)

###[View handling](https://github.com/saskodh/framework/wiki/Home#view-handling)

##[Interceptors](https://github.com/saskodh/framework/wiki/Home#interceptors)

###[Pre handle](https://github.com/saskodh/framework/wiki/Home#pre-handle)

###[Post handle](https://github.com/saskodh/framework/wiki/Home#post-handle)

###[After completion](https://github.com/saskodh/framework/wiki/Home#after-completion)

***

#[Data Access](#data-access)

##[Caching](#caching)

***

# [Testing](#testing)