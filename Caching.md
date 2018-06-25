# Caching
![Caching](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/caching.png)

Caching implementation provides a finer grain of control in order to avoid _caching everything_ mentality. The goal was to encapsulate the behavior into **accc_ApexCacheMgr**. This will allow for an easier adoption and maintenance going forward. For example, a new feature in caching, [Cache Builder](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_interface_cache_CacheBuilder.htm)] provides a way to cache data without the need to check and add. However, the downside is that items which need to stay in cache may get expelled; this is where the caching strategy would come into play (though, at the time of this writing, the feature has not been include TBD).

# Concrete Classes

There are **five* salient classes.
The above code, can work differently, because of inheritance and custom metadata types. Here is how:
1. _accc_ApexCacheMgr_ is the runtime controller/engine/facade, that will hides one from more of the granular aspects of caching
1. There is one Org-level cache _accc_ApexCache_, which uses ORG level caching.
1. _accc_ApexLocalL1Cache_ uses a static _Map_ for reference to common values within a transaction.
1. _accc_ApexCachePolicyStrategy_, used to determine whether to cache the defined instance (based on SOQL and values using REGEX)
1. _accc_ApexCacheStrategyInvocation_, is the callee. It does the heavy lifting. It inherits from _accc_IApexCacheStaregyInvocation__, such that the user has finer control of this behavior. 

### accc_ApexCache Notes
The default is to use Cache Org and not session. This may change
 
 [Cache Setup](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_cache_Org.htm#apex_cache_Org_methods)
 
 ** !!!!!!!! Note: The cache MUST BE SETUP FIRST!!!**
 ** Partition for testing MUST have a _'work'_**
 
   The cache handler attempts to use the default cache partition _'local.work'_. However,
   different partitions may be setup; as such, there are methods to get/put/etc. aspects
   as related to the specific partition.
 
  ** Note, those partitions MUST first be setup prior to access. Otherwise, caching does not work!
 
  [Cache Partition Setup](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_cache_partition_setup.htm)
 