# Use of Custom Metadata Types?
The cross-cutting concerns/aspects use custom metadata types to allow behaviour to be changed at run-time (behavioral). The behavioral aspect acts as the run-time configuration. For those famaliar with Microsoft [MEF](https://docs.microsoft.com/en-us/dotnet/framework/mef/) or [OSGi](https://en.wikipedia.org/wiki/OSGi), this was the behavior attempted to emulate.

## Three Custom Metadata Types Used?
There are three custom metadata types as shown in the image below.
![main-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/Custom-metadata-types.png)
First, _accc_Apex_Code_Configuration__mdt_, contains the concrete classes that implement the interfaces; this holds the names of the concrete classes. These concrete classes are then loaded by the object factory and exposed via the run-time engine. Second, _AcccCrossCuttingUtilityData__mdt_, holds singleton values such as, log-level, caching strategy turned on, etc.Third, _AcccDataCachingDataModel__mdt_, defines aspect of data caching. For example, provided a SOQL query, or certain parameters, determine if caching should occur. All these custom metadata types will be expounded upon below. 

## _accc_Apex_Code_Configuration__mdt_?
This metadata holds the concrete class names. To provide a bit more context, *ACCC* defines a core run-time interfaces. For example, logging (_ILogger_), caching (ICache), etc. These interfaces rely on an implementation. When the run-time is referenced, it uses a factory to load the concreteness/implementation by reading this custom metadata. It is this metadata which can be changed at run-time to vary the behavior (the underlying implementation). Additionally, a developer is able to define new concrete classes that adhere to the interface/behavior (see the four [different loggers](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Scenario-Walkthru-(Logging) )).
![config-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-code-config-cmdt.png)
The astute observer will also note there are three defined environments (_Production_,_Debug_,_Test_). These defined environments allows one to further alter which behavior will be used. For example, if you look at _test_ configuration below (outlined in red), you will see that the logging behaviour is defined to use _accc_ApexLogger_ (which writes to the system-debug log); while in a production environment, _accc_NoOpLogger_, is defined (which **DOES NOT** write out any data when called).
![config-ex-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-code-config-example-cmdt.png)
## AcccCrossCuttingUtilityData__mdt ?
This custom metadata type defines singleton values used to control finer details such as Log-Level, Caching Strategy On/Off, etc.
![data-single-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/Cross-cutting-utility-data.png)
For example, in the above configuration, the _production_ environment will log with **Finest** and invoke a caching strategy to determine whether a called SOQL expression should be cached.
## _AcccDataCachingDataModel__mdt_?
Determine how and when to cache is little more challenging. The approach used was to look at two values. First, the SOQL statement. Second, text within the SOQL statement ( via Regex).
![data-cache-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-data-caching-cmdt.png)
In the example below, caching strategy is  turn on for the _test_ environment, the caching strategy will be passed in the SOQL query along with the data tagged by name, _testName_. Along with the SQOL query, the cache strategy will look for the words **select id from account** . Because there is no Cache Partition selected a default cache partition is used; defaults to _work_.
![data-cache-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-data-caching-example-cmdt.png)
Caching Strategy interface is _accc_IApexCacheStrategyInvocation_. The implementation/concrete class is **accc_ApexCacheStrategyInvocation** . Note, the Time to live in milliseconds is **-1**; which translate to indefinitely. These values can be changed as needed and are checked for correctness when loaded. This is where the _accc_IFallbackResources_ comes into focus for classes and singleton values; default milliseconds, uses _AcccCrossCuttingUtilityData__mdt_ for reference.

[Next / Exception Handling](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Exception-Handling)