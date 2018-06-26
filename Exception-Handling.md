# Exception Handling
![ExceptionHandling](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/exceptionhandling.png)

## Common Scenario
In production your code should be stable, well tested and functioning. However, this sometimes is not the case. You don’t wish to run the debugger in production nor are you certain where things are breaking.
The two aspects that come into play are (1) Exception Handling , and (2) Logging. These two aspects are common aspects, if handled correctly, can make most debugging/triage efforts easier.
## Exception Handling 
Properly wrapping challenging code in a try/catch block is the first step. Please note, handling an exception with an exception handler is NOT always needed. The primary goal is to simplify exception handling and management at your application and/or layer boundaries. The information below provides a high-level view.
### High-Level Exception Scenario
In this bad scenario below an exception is caught but not handled.
```java
static void someFunction(String param1, Object param2)
{
    try {
        // do some work
        this.dowork(param1, param2);
    } catch (Exception excp) {
      // do nothing
    }
}
```
In the above scenario catching an exception without proper handling does not provide help when a problem arises. Sometimes methods/function that use a try/catch block will return a value that provides a clue; however, in non-return methods, it leaves a gap. Instead, a simple change provides the needed information.
```java
static void someFunction(String param1, Object param2)
{
    try {
        // do some work
        this.dowork(param1, param2);
    } catch (Exception excp) {
         accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp);
    }
}
```
The above code uses the exception handler to process the exception. The processing of the exception could mean:
* Wrap the exception,
* Replace the exception,
* Allow the exception to propagate,
* Log the exception and/or re-throw a different (user-friendly) exception

There are additional parameters to the exception handler; however, for simplicity (common scenario), the exception is logged and handled (which can be changed).

## Process or HandleException?
The Exception Handling block would normally contain to methods to handle exceptions (1) **process** and (2) *handleException**. Currently, **process** is the only method available. You use the **process** method to execute a method from your application, and have the block automatically perform management (such as, log and rethrowing of the exception). At this time, the more granular control over the process, _handleException_ method, has not yet been implemented (TBD).

## Using the Process Method
The Process method has several overloads that make it easy to execute functionality. Typically, you will use the **process** method in one of the following ways:
* To execute a method that accepts the exception parameter :
```Java
try{
       :
     // some code
       :
   } catch (Exception excp){
      accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp);
   }
```
* To execute a method that accepts the exception parameter and exception policy :
```Java
try{
       :
     // some code
       :
   } catch (Exception excp){
      accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp,accc_ApexExceptionPolicyEnum.Data);
   }
```
The exception policy is used to help the policy determine if the exception should be translated into a business friendly exception. The default exception policy is **TOP**.
## Exception Policy
Exception Policy is a demarcation of layers (Global/Top,Business, ServiceData, UI). Common techniques will use the demarcation to help the receiver determine how to handle the exception. For example, handling an exception in the UI/Presentation, it is not a good practice to show the user the raw exception. Instead, you would want to log and replace the exception with a non-obtrusive (secure conscious) message. Whereas, handling an exception in the data layer, you may log and rethrow the same message as the higher layer (i.e. Service) may take corrective actions (i.e. use a Circuit Breaker). There are many ways to handle this; the policy (enumeration) was use to provide better context. There are currently, **five** enumerations/policies defined.
1. **Top** -- Global layer (i.e. Common)
1. **UI** -- Presentation Layer
1. **Data** -- Data Layer
1. **Business** - Business Layer
1. **Service** -- Service Layer
## Additional Behavior
One of the defined steps in the default exception handler (though, not implemented) is to notify personnel,_notifyAppropriatePersonnel_. At the time of this writing this **protected virtual** method awaits a child implementation. The default concrete implementation, **accc_ApexExceptionHandler**, could be sub-classed by, i.e., **accc_ApexExceptionWithNotificationHandler**. Then override the _notifyAppropriatePersonnel_ method with some exponential backoff to email/sms/?? the appropriate personnel. 