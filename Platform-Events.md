How does it works?
==================

Defining a set of common interfaces and custom metadata within the Platform
Event framework allows one to change/augment aspects at different
levels/granularity. First, let’s define some of the salient components and their
functions before we walk through a code-snippet.

Note: Use of Big Object for platform event repo -- controlled via custom metadata

Static Class Diagram
--------------------
![Platform Event Static Diagram](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/platform_event_complete.png)

Salient Components
------------------
![Platform Event Static Classes](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/platform_event_process.png)

_Figure 1 Static Class Diagram_

The static class diagram above brings this into more clarity and will help to understand the relationships.

The Platform Event Wrapper provides six basic components:

| Component                   | Function                                                                                                                       |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| accc_IEventHandler           | Defines the behavior for a Publisher or Consumer                                                                               |
| accc_IPlatformEventModel     | Is a container for handling publish or subscription service                                                                    |
| accc_PlatformEvtBuilder      | Builds the model based on custom metadata, if defined, or uses defaults                                                        |
| accc_IProcessEventHandlers   | Container of handlers (log, success, error, alert)                                                                             |
| accc_PlatformEventAttrs      | Attributes used to manage logging (high-volume or standard), alerts, retries, validations, etc. of the publish/consume process |
| accc_PlatformEvtMdtDataModel | Provides a wrapper around the custom-metadata (DAO, Data Access Object), *accc_Platform_Event_Binding__mdt*                     |



Platform Event Model
--------------------

The Platform Event Model, *accc_IPlatformEventModel*, defines the behavior for
processing platform events for publish or consumption. Note, the sequence diagram below has a prefix of **evt_** which has since changed to **accc_**. Wherever you see the _evt__ prefix, substitute _accc__.

![Sequence Diagram](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/platform_event_sequence.png)

_Figure 2 Platform Event Model_

Code Snippet / Example
----------------------

This code snippet, publishes an event, *pe_test__e*.

**Steps 1 – 6** are described as follows (Step 1, is optional),

|   | Code                                                                                  | Comment                                                                                                                                                                                                                                                                                                                                                                            |
|---|---------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | **accc_PlatformEventAttrs** attributes = new accc_PlatformEventAttrs();                 | Create the default attributes (optional). See Platform Attributes                                                                                                                                                                                                                                                                                                                  |
| 2 | **accc_PlatformEvtBuilder** builder = new accc_PlatformEvtBuilder(‘_pe_test__e_','test'); | Create a platform event builder. The event name, ‘*pe_test__e’,* along with the environment, ‘test’, is looked up in the custom metadata. The custom metadata may contain, five handlers. Handlers are classes that perform the following: (1) Log instrumentation information (2) Error information, that may occur (3) Log Success (4) Alert of steps being performed. (5) Store event |
| 3 | **accc_IEventHandler** publisher = builder.buildPublisher();                           | From step 2, the builder knows if there are any special handlers (other than the default) defined in the custom metadata. Publisher follow the process log, check, alert and publish.                                                                                                                                                                                              |
| 4 | **accc_IPlatformEventModel** model = builder.build(publisher,attributes);             | From step 3, we can build the model. The model holds the four handlers, the event handler (publisher) and attributes that control the behavior.                                                                                                                                                                                                                                    |
| 5 | **List\<pe_test__e\>** pe=new List\<pe_test__e\> {new pe_test__e ()};                 | Create the collection of events to publish                                                                                                                                                                                                                                                                                                                                         |
| 6 | **model.process(pe)**);                                                               | Publish the event, returning true, if successful; otherwise false.                                                                                                                                                                                                                                                                                                                 |


**Steps 1 – 5** are described for consuming an event (within a Trigger Handler) are as follows (Step 1, is optional),

|   | Code                                                                                  | Comment                                                                                                                                                                                                                                                                                                                                                                            |
|---|---------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | **accc_PlatformEventAttrs** attributes = new accc_PlatformEventAttrs();                 | Create the default attributes (optional). See Platform Attributes                                                                                                                                                                                                                                                                                                                  |
| 2 | **accc_PlatformEvtBuilder** builder = new accc_PlatformEvtBuilder(‘pe_test__e','test'); | Create a platform event builder. The event name, ‘*pe_test__e’,* along with the environment, ‘test’, is looked up in the custom metadata. The custom metadata may contain, five handlers. Handlers are classes that perform the following: (1) Log instrumentation information (2) Error information, that may occur (3) Log Success (4) Alert of steps being performed. (5) Store event |
| 3 | **accc_IEventHandler** consumer = builder.buildConsumer();                           | From step 2, the builder knows if there are any special handlers (other than the default) defined in the custom metadata. Consumer follow the process log, check, alert and consume.                                                                                                                                                                                              |
| 4 | **accc_IPlatformEventModel** model = builder.build(consumer,attributes);             | From step 3, we can build the model. The model holds the four handlers, the event handler (consumer) and attributes that control the behavior.                                                                                                                                                                                                                                    |
| 5 | **model.process(pe)**);                                                               | Consume the event, returning true, if successful; otherwise false.                                                                                                                                                                                                                                                                                                                 |

The important take away in the above two examples are:
* The behavior of consumer or publisher, to the developer, is the same (consistent)
* Important details (control and behavior) are managed by the framework
* Even though salient details are abstracted away, the developer can still utilize Platform Event Attributes to vary the behavior
* The surface area allows for easier and consistent usage avoiding common mistakes (i.e. Bulking, Event Batch Size, Logging, Exception Handling, etc.)

Custom Metadata
===============

In the custom metadata type below (**Apex Code Configurations),** three
environments (based on the ‘*Label’*) are defined with three different runtime
environments.

1.  **[DEBUG]** *a Sandbox (not running in a Unit Test)*

2.  **[PROD]** *Not a sandbox and not a Test procedure*

3.  **[TEST]** *i.e. Test.IsRunning*

Platform Attributes
===================

Platform attributes class, *accc_PlatformEventAttrs*, helps control functionality
of the process of publishing and subscription. The table below breaks down the
attributes and purpose. The names are defined in the class,
*PlatformEventAttrs.cls,* and shown bellows.

| Name                  | Value                                                            | Comment                                                                                                                                                                                                                                                        |
|-----------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SERIALIZE_EVENTS_s    | Boolean                                                          | If true, converts the incoming List of events into JSON. The JSON is passed into the log handler for processing.                                                                                                                                               |
| EVENT_LOGGING_s       | enum EventLogging { ALL, ON_ERROR, ON_SUCCESS, ON_LOG }          | What information to log |                                                                                                                                                                                                                                  
| RETRY_COUNT_s         | **Integer**, the value between 1 and 9 (inclusive), default is 5 | Number of retries; the default is 5. Retries occur ONLY for subscribers. Within a trigger there may be an occurrence (due to latency) that had not occurred. Thus, an *EventBus.RetryException* can be thrown. The consumer will handle up-to the retry-count. |
| EVENT_PROCESSING_BATCH_SIZE_s         | **Integer**, the value between 1 and 2000 (inclusive), default is 200 | Size of event collection handled by a consumer; the default is 200. Retries occur ONLY for consumer within a trigger if the number of incoming events is larger that the defined batch size. If it is an *setResumeCheckpoint* will be set for the trigger to be called again. This is advantageous for when you run into limits (SOQL, CPU, HEAP). The consumer will handle up-to the retry-count. |
| CHECK_EVENT_NAME_s    | Boolean, default true                                            | Checks to determine if the event name passed in is correct.                                                                                                                                                                                                    |
| ADD_INSTRUMENTATION_s | Boolean, default is true                                         | Gather instrumentation (start-time, end-time). The information is passed along to the log handler                                                                                                                                                              |
|  EVENT_STORING_s            |  Boolean, default is true                      |   Store event into Big Object                                                                                                                                                                                                                                                             |
|                       |                                                                  |                                                                                                                                                                                                                                                                |
Figure 4 Default Attributes

Users can change the behavior with the use of a Map\<String,Object\>. In fact,
the defaults are defined below.

Custom Metadata
===============

The Platform Event Wrapper uses a custom metadata,
*accc_Platform_Event_Binding__mdt*, to lookup the event information. The
information contains the following fields:

| Label           | API Name           | Type                             | Comment                                                                                                                                                                |
|-----------------|--------------------|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Active          | Active__c          | Checkbox                         | Allow execution. If inactive the event is not handled (published or consumed)                                                                                          |
| Alert Handler   | Alert_Handler__c   | Text(255)                        | The alert handler will be called at various steps performed by the consumer or the publisher                                                                           |
| Consumer        | Consumer__c        | String                           | The consumer is how one decides to consume an event. There are hooks to override behavior, as needed.                                                                  |
| Environment     | Environment__c     | Picklist (test,debug,production) | Which environment this event will run in                                                                                                                               |
| Error Handler   | Error_Handler__c   | String                           | The error handler will be called at various steps of errors/exception that occur in the consumer or the publisher                                                      |
| High Volume     | High_Volume__c     | Boolean                          | Is this a high-volume? If true, then it is common to save the incoming event in JSON and passed to the log handler                                                     |
| Log Handler     | Log_Handler__c     | String                           | The log handler will be called in the consumer or the publisher with instrumentation data                                                                              |
| Pulisher        | Pulisher__c        | String                           | The publisher to invoke. The default publisher, _accc_DefaultPEPublisher_, provides a consistent process for publishing. There are hooks to override behavior, if needed. |
| Success Handler | Success_Handler__c | String                           | The success handler will be called if no errors or exceptions that occur in the consumer or the publisher                                                              |
| Store Handler | Store_Handler__c | String                           | The store handler will be called to store event(s) from the consumer or the publisher                                                              |

Notes
=====

* **Event Batch Size** This allows one to set the default event processing batch size. Note, if you know you will have **Large** data volume consider increasing the event batch size as well as the retry count such that the retry-count times the event processing (RETRY_COUNT * EVENT_BATCH_SIZE >= 2000) batch size is greater or equal to 2000. 2000 is the maximum number of events a consumer will receive.
* Retry Count is at **MOST** 10. The Retry Count is incremented each time a trigger throws an *EventBus.RetryException*. As a result more events **may** be included in the incoming collection. Do **NOT** assume the collection count is static.
* If you can possibly accept the postponing of work, i.e. asynchronous, consider the using the class _accc_SyncAsyncWriter_ as it will ensure the IO (Write) will occur in the current transaction; if not, it will **Queue** the write (Upsert). _Note, you can force the class to **Only** perform the write in the current transaction_. But, if you do force it, and it determines it **cannot** successfully execute the request, it will throw an exception!

# How does can ACCC control Platform Events
ACCC allows the user to set the attribute (EVENT_PROCESSING_BATCH_SIZE_s) to a batch size ( not exceeding 2000) for processing a collection. If the incoming collection within the called trigger ( see pe_test__c trigger sample) is greater than the user's batch size, the system uses **setResumeCheckpoint()** and Not **EventBus.RetryableException**. It will simply slice the collection into user specified batch size, process the records and exit the trigger. Subsequent calls will be invoked with the incoming collection starting at the LAST REPLAY ID processed successfully ( assuming user did NOT cause an exception). Why use setResumeCheckpoint()?
* Any DML is **NOT** rolled back like EventBus.RetryableException
* We **slice** the data into the Batch chunk specified by the invoker (controlled via attributes)
* When the trigger fires AGAIN, **only** the event messages after the one with the specified replay ID are resent (plus any that may have fired during processing)
 
# Writing to Big Object
In order for a define Platform Event to write to the Big Object (**accc_Org_Events__b**), there first **has to be an entry in the ACCC Platform Event Binding** metadata. Once that is done, and you use the default attributes ( which stores and serializes); then you should see the results in the Big Object [assuming permission is set]. The example below shows how the _ACCC_Log_Entry__e_ entry will cause a write to the Big Object.

![PE to Big Object](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/accc_pe_to_bo.png)

# Platform Events Document
Further documentation can be found in [platform events document](https://github.com/bjanderson70/sf-platform-events/blob/master/PE-Framework.pdf)


[Next / Runtime Environment](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/ACCC-Runtime-(Simple-View))