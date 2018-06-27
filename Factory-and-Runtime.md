# Factory and Runtime
![Factory and Runtime](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/factory.png)
The Factory and Run-time classes are the glue of the framework. The most salient classes are :
* accc_ApexObjectFactory - responsible for loading the configuration and supplying functions to create and insert
* accc_ApexRunEnvironmentSingleton - responsible for supporting the common interface contract

## accc_ApexObjectFactory 
This concrete class inherits from accc_IApexFactory. The basic methods are _create_ and _add_. The concrete classes that support the interfaces are loaded via _initializeBase_.

```
  private void initializeBase() {

        // this is static data, grab it ONCE
        if (  accc_ApexObjectFactory.theObjectCollection.size() == 0 ) {
            // what environment we are working in ('debug','production',etc)
            String environment = accc_ApexEnvironment.getEnvironment();
            // don't use singleton, 'accc_ApexRunEnvironmentSingleton' chicken-egg issue
            accc_CrossCuttingConfigMgr configMgr =  new accc_CrossCuttingConfigMgr(environment);
            // if we have the cc configuration manager, let us get all the creators
            List<accc_ApexClassInstanceMgr> items = configMgr.getInstanceCreators() ;
            // add these creators to our static lookup
            for (accc_ApexClassInstanceMgr classInstance : items) {
                this.addToCollection(classInstance);
            }
        }

    } // end of initializeBase
```
 The concrete class uses __accc_CrossCuttingConfigMgr_ is responsible to pulling in the custom metadata, and creating the instance creators. Instance creators encapsulate the functionality to instantiate a class. A _accc_ApexClassInstanceMgr _ holds the interface name, class name, reference name. The lookup uses either the reference name or the class name. __accc_CrossCuttingConfigMgr_  uses fallback resources to ensure the interface applies to the concrete class. This is important because *accc_ApexRunEnvironmentSingleton* which uses accc_ApexObjectFactory (Has-A) only returns interfaces.

## accc_ApexObjectFactory 