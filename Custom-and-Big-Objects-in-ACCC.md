# Custom and Big Objects
The framework uses two objects.
1. Custom Object, **AcccApplicationLog__c**
2. Big Object, **accc_Org_Events__b**

When these two objects get installed, the Field Level Security (FLS) is **NOT** set on some fields. Part of the reason for this was by design. _Why_? Every one has different needs and I cannot presume to know the different flavors. As such, each consumer will need to adjust the **FLS** of each field per object. I follow the Least Privilege view on these objects.

## Big Object Fields

The main field in **accc_Org_Events__b** is _Event_Json__c_. Consumers will need to adjust the visibility of this field per profile. 

For example, after going into a specific profile (Admin), the following shows **ALL** fields available for access.
![Big Object](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/AcccBigObjPerm.png)

![Big Object](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/accc_bo.png)


***

The fields you will need to adjust the FLS are:

![FLS](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/accc_bo_fields.png)


***

For example, adjust the field, _Event_Json__c_:

![event](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/accc_bo_fls.png)

## Custom Object

The Custom Object for logging is _AcccApplicationLog__c_. This logger is used by the **accc_ApexObjectLogger**. The fields which a consume needs to adjust per profile are shown below. For example, some fields, _Exception__c,IntegrationPayload__c,StackTrace__c,Statistics__c,Message__c_, can expose details pertinent to the consumer which you may wish to control visibility. By default, there is NO visibility.

Fields to adjust the FLS:

![Custom Object Fields](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/accc_co_log.png)

[Return Home](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki)

