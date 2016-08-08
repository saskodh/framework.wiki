#Welcome to the Framework wiki!


###[Work in progress...]


***

# Table of Contents

1. [Getting started](#getting-started)
  1. [Setting up a project](#setting-up-a-project)
1. [The IoC container](#the-ioc-container)
  1. [The Application context](#the-application-context)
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
    1. [Value](#vaue)
  1. [Environment](#environment)
  1. [Post processors](#post-processors)
1. [The Web](#the-web)
  1. [The Dispatcher](#the-dispatcher)
  1. [Controller class](#controller-class)
    1. [Request mapping](#request-mapping)
    1. [View handling](#view-handling)
  1. [Interceptors](#interceptors)
    1. [Pre handle](#pre-handle)
    1. [Post handle](#post-handle)
    1. [After completion](#after-completion)
1. [Data Access](#data-access)
  1. [Caching](#caching)
1. [Testing](#testing)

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