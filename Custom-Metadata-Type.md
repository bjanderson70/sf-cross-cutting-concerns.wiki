![logo](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logo.png)
# Welcome to the sf-cross-cutting-concerns custom metadata section!

### Version 0.9.5.0

## Use of Custom Metadata Types?
The cross-cutting concerns/aspects use custom metadata types to allow behavior to be changed at run-time (behavioral). The behavioral aspect acts as the run-time configuration. For those famaliar with Microsoft [MEF](https://docs.microsoft.com/en-us/dotnet/framework/mef/) or [OSGi](https://en.wikipedia.org/wiki/OSGi), this was the behavior attempt to emulate.

## Three Custom Metadata Types?
There are three custom metadata types as shown in the image below.
![main-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/Custom-metadata-types.png)
First, _accc_Apex_Code_Configuration__mdt_, contains the concrete classes that implement the interfaces; this holds the names of the concrete classes. These concrete classes are then loaded by the object factory and exposed via the run-time engine. Second, _AcccCrossCuttingUtilityData__mdt_, holds singleton values such as, log-level, caching strategy turned on, etc.Third, _AcccDataCachingDataModel__mdt_, defines aspect of data caching. For example, provided a SOQL query, or certain parameters, determine if caching should occur. All these custom metadata types will be expounded upon below. 

## _accc_Apex_Code_Configuration__mdt_?
This metadata holds the concrete class names. To provide a bit more context, ACCC defines a core run-time interfaces for example, logging (_ILogger_), caching (ICache), etc. These interfaces rely on an implementation. When the run-time is referenced, it uses a factory to load the concreteness/implementation by reading this custom metadata. It is this metadata which can be changed at run-time to vary the behavior (the underlying implementation). Note, a developer is able to define addition concrete classes that adhere to the interface/behavior.
![config-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-code-config-cmdt.png)
The astute observer will also note there are three defined environments (_Production_,_Debug_,_Test_). These defined environment allows one to further alter which behavior will be used. For example, if you look at _test_ configuration below (outlined in red), you will see that the logging behavior is defined to use accc_ApexLogger (which writes to the system-debug log); while in a production environment, accc_NoOpLogger, is defined (which **DOES NOT** write out any data when called).
![config-ex-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-code-config-example-cmdt.png)

