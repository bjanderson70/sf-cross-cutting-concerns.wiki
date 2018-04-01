![logo](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logo.png)
# Welcome to the sf-cross-cutting-concerns wiki!

### Version 0.9.0.1

## What is it?
The cross-cutting concerns/aspects consist of security,caching, exception handling, logging, etc. These aspects transcend into other concerns (i.e., layers). In a simple layered architecture you have three common layers: Presentation, Business and Data. The cross-cutting concerns are applicable throughout the architecture layers and it affects the entire application. For example: logging, exception handling and caching are the concerns which are needed in almost every module of an application, hence they are cross-cutting concerns.

## What is the value?
Without some framework, or extensible tools, cross-cuttingconcerns are piecemealed, forgotten, or a mish-mash of incongruous parts.Development often forgets these aspects because it is boring or just an after-thought.When you do need these aspects you patch only a portion or where there is aproblem; but not consistently through-out. The foundations become tenuous andleft neglected.

The value lies in being consistent, reliable, reusable and flexible; understanding one size does not fit all.

## Why do it?
In many object orient languages you will find solid frameworkswhich support these aspects, for example, Java’s Spring, Hibernate, C#’s Spring.Net,NHibernate, just to name a few.  However, I did not find the same in Apex.I found some aspects but not dedicated to JUST cross-cutting concerns. Second, I consider these aspects as foundational; where others consider them … boring, not sexy, or not important.

Cross-cutting Concerns (CCC) attempts to provide functionality that is was arduous in Apex than in other **STOOLs** (Static Object Oriented Languages). The goal was to apply [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)) principles to allow flexibility to change and reuse.

## How does it works?
Defining a set of common interfaces and custom metadata withinthe CCC framework allows one to change/augment aspects at different levels/granularity.The best way to understand the value is with a concrete example.

For example, if we look at a common concern, such as Logging, one can see the two values eluded to earlier. First, there is the logging interface, ILogger. The interface allows a myriad of logging behavior. For example, Logging supports four different functionalities

1. Logging to System.Debug (_accc_ApexLogging->accc_ILogger_)
1. Logging to a custom object, Application_Log (_accc_ApexObjectLogging -> accc_ApexLogging_)
1. Logging via Platform Events (_accc_ApexPublishEventLogger->accc_ApexLogging_)
1. Turning off Logging (_accc_ApexNoOpLogger->accc_ApexLogging_)

![logging](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logging.png)

Second, there is the use of custom metadata. CCC frameworkuses two important aspects, **(1)** an Object Factory (accc_ApexObjectFactory) and **(2)** aRuntime environment (accc_ApexBaseRuntimeEnvironment).These two classes (which also have a defined interface) allow one to seed (viaa custom metadata object) the object factory with the supported interface.

Thus, you can change the runtime behavior of Logging. At this time, CCC supportsthree runtime environments:

* **Debug** (i.e. Are you in a Sandbox?)
* **Test** (i.e., Are you running in a Test (**Test.isRunning**)?)
* **Production**(neither item 1 nor 2)