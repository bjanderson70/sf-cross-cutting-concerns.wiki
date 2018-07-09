# Caching
![Caching](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/caching.png)

Caching implementation provides a finer grain of control in order to avoid _caching everything_ mentality. The goal was to encapsulate the behavior into **accc_ApexCacheMgr**. This will allow for an easier adoption and maintenance going forward. For example, a new feature in caching, [Cache Builder](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_interface_cache_CacheBuilder.htm)] provides a way to cache data without the need to check and add. However, the downside is that items which need to stay in cache may get expelled; this is where the caching strategy would come into play (though, at the time of this writing, the feature,[Cache Builder](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_interface_cache_CacheBuilder.htm)], has not been include TBD).

# Concrete Classes

There are **five* salient classes.
The above code, can work differently, because of inheritance and custom metadata types. Here is how:
1. _accc_ApexCacheMgr_ is the runtime controller/engine/facade, that hides one from the granular aspects of caching
1. There is one Org-level cache handler, _accc_ApexCache_, which uses ORG level caching.
1. _accc_ApexLocalL1Cache_ is a wrapper to a central static _Map_ for reference to common values within a transaction.
1. _accc_ApexCachePolicyStrategy_, used to determine whether to cache the defined instance (based on SOQL and values using REGEX)
1. _accc_ApexCacheStrategyInvocation_, is the callee. It does the heavy lifting by determining if caching is possible based on flags, SOQL or parameters. It inherits from _accc_IApexCacheStaregyInvocation__, such that the user has finer control of this behavior, i.e., allows *you* to write/define the appropriate behavior. 

### accc_ApexCache Notes
The default is to use Org-level and not session cache. This may change
 
 [Cache Setup](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_cache_Org.htm#apex_cache_Org_methods)
 
 **!!!!!!!! Note: The cache MUST BE SETUP FIRST!!!**
 **Partition for testing MUST have a _'work'_**
 
   The cache handler attempts to use the default cache partition _'local.work'_. However, different partitions may be setup; as such, there are methods to get/put/etc. aspects related to the specific partition.
 
  **Note**, those partitions MUST first be setup prior to access. Otherwise, caching does not work!
 
  [Cache Partition Setup](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_cache_partition_setup.htm)
 
## How to use the Cache Manager, accc_ApexCacheMgr
The Cache manager encapsulates all behavioral logic related to cache management.
The caching manager uses the run-time environment to determine the,
+ cache strategy
+ cache invocation
+ cache resources

Instead of using all the different cache mechanisms, this class,_accc_ApexCacheMgr_, manages those aspect for you. Whether to cache or not, simply call the following:
```
 accc_ApexCacheMgr mgr = new accc_ApexCacheMgr() ; // default ctor, uses caching strategy
 SomeData data= new SomeData();
           :
 Boolean wasCached = mgr.cache('Data',data); // cache data
  	   :
  	   :
 // assuming the data 'wasCached' == true
 // now, retrieve the data from cache
 data = mgr.cache('Data','somedata');
```

If you decide  not us to use the caching strategy, simply do the following:
```
        // define my label ( how you reference the data )
	String label = 'myCacheLabel';
        // here is my data
	Object result = 'mydata I want to cache';
        // placeholder
        Object myExpected = null;
	final String expected = null;
	// do not use caching strategy -- note, this can be controlled in the custom metadata
	accc_ApexCacheMgr mgr = new accc_ApexCacheMgr(false);
	// cache the data
	Boolean wasCached = mgr.cache(label, result);
        // get the cache data -- should be 'mydata I want to cache'which means result == myExpected 
	myExpected = mgr.cache(label);
```
[Next / Factory and Runtime](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Factory-and-Runtime)