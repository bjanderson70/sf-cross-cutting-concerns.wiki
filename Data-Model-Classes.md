# Data Model Classes
![Data Model Classes](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/datamodeling.png)
The Data model encapsulates the custom metadata types. This will allow easier maintenance and change to the underlying implementation (think View-Model, DAO).

The salient classes are:
* _accc_CrossCuttingConfigMgr_ : provides a wrapper around the configuration information
* _accc_CrossCuttingUtilityDataModel_ : defines the cross-cutting classes
* _accc_CrossCuttingConfigDataModel_ : cross-cutting configuration
* _accc_DataCachingDataModel_ : data caching attributes

## accc_CrossCuttingConfigMgr
Manages the cross cutting concerns via custom MDT. The Configuration is broken down as follows (name/value pairs), and subject to augmentation:
 ```
       Label (Category) --> name/value pairs:
                  Cache Class, Value
                  Exception Handling Class, Value
                  Fallback Resources Class, Value
                  Logging Class, Value
 
       Where Label is the category such as 'debug', 'production', etc.
 
       The ASSUMPTION is that the following is true:
 
          Cache Class inherits from _accc_ICache_,
          Exception Handling Class inherits from _accc_IExceptionHandler_,
          Fallback Resources Class inherits from _accc_IFallbackResources_
          Logging Class inherits from _accc_ILogger_
 
      For example,
 
      'debug' --> map <string,string> :
                                      'cacheClass' : 'accc_ApexCache',
                                      'loggerClass': 'accc_ApexLogger'
                                          :
                                          :
      'production' --> map <string,string> :
                                      'cacheClass' : 'accc_ApexSessionCache',
                                      'loggerClass': 'accc_ApexObjectLogger'
                                          :
                                          :
 
```
## accc_CrossCuttingUtilityDataModel
External representation of the data utility metadata. Providing a
 * wrapper around the internal data mapper allows one to vary the metadata w/o having to change ALL dependencies. [Added layer of indirection to adjust for change]
The DAO looks like:
```
public class CrossCuttingUtilityInformation extends accc_BaseMdtDataModel.BaseDataModelInformation {

        public boolean assertTypeIsSoft;
        public String environmentClass;
        public integer maxNumberOfItemsInChunks;
        public boolean triggersAreEnable;
        public boolean useCachingStrategy;
        public LoggingLevel loglevel;
        public boolean showCrossCuttingConcernsInfo;
        public boolean traceFlagOn;

    }// end of CrossCuttingUtilityInformation
```
## accc_CrossCuttingConfigDataModel
This model holds the classes (concrete). The data model defines the following DAO:
```
//
// NOTE: In the future this may change to just be a Map<String,String> as this may be too brittle
//
CrossCuttingConfigInformation extends accc_BaseMdtDataModel.BaseDataModelInformation {

        public string cacheClass;
        public String exceptionHandlerClass;
        public String fallbackResourcesClass;
        public String loggingClass;
        public String logFormatterClass;
        public String cacheStrategyClass;
        public String cacheStrategyInvocationClass;
        public String configurationClass;
        public String exceptionFormatterClass;
        public String exceptionPolicyHandlerClass;
        public String previousTransactionResultResourceClass;
        public String sendEmailChannelClass;
        public String runtimeEnvironmentClass;
        public String factoryClass;

    } // end of CrossCuttingConfigInformation
```
## accc_DataCachingDataModel
Defines attributes of the Data Caching Model. The DAO (data cache information - view representation , allows for changes) looks like:
```
	public class CacheInformation extends accc_BaseMdtDataModel.BaseDataModelInformation {

		public Boolean isCachingEnabled;
		public String containFields;
		public integer timeToLiveMS;
		public string category;
		public string cachePartition;

	} // end of CacheInformation
```
The attributes above allow you to determine if caching is supported, what fields it contains (REGex), time to live, category, and cache partition, respectively.

[Next / Common](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Common)