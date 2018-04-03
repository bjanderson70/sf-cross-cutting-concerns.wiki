# Exception Handling
![ExceptionHandling](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/exceptionhandling.png)

## Debug Scenario
In production your code should be stable, well tested and functioning. However, this sometimes is not the case. You don’t wish to run the debugger in production nor are you certain where things are breaking.
The two aspects that come into play are (1) Exception Handling (2) Logging. These two aspects are common aspects, if handled correctly, can make most debugging efforts easier.
## Exception Handling 
Properly wrapping challenging code in a try/catch block is the first step. Please note, handling an exception with an exception handler is NOT always needed. Exception handling is primarily designed to simplify exception handling and management at your application or layer boundaries. The information below provides a high-level view.
### High-Level Exception Scenario
In this bad scenario below an exception is caught and not handled.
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
The above code uses the exception handler to process the exception. The processing of the exception means:
* Wrap the exception,
* Replace the exception,
* Allow the exception to propagate,
* Log the exception and re-throw a different (user-friendly) exception
There are additional parameters to the exception handler however, for simplicity, the exception is logged and handled (which can be changed).

## Process or HandleException?
The Exception Handling block provides one way for you to manage exceptions. You can use the **Process **method to execute any method in your application, and have the block automatically perform management and throwing of the exception. At this time, the more granular control over the process, _HandleException_ method, has not yet been implemented.

## Using the Process Method
The Process method has several overloads that make it easy to execute functions. Typically, you will use the Process method in one of the following ways:
* To execute a method that accept the exception parameter :
```Java
try{
       :
     // some code
       :
   } catch (Exception excp){
      accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp);
   }
```
* To execute a method that accept the exception parameter and exception policy :
```Java
try{
       :
     // some code
       :
   } catch (Exception excp){
      accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp,accc_ApexExceptionPolicyEnum.Data);
   }
```
The exception policy is used to help the policy determine if the exception should be translated into a business friendly exception or allow the exception to propagate. The default exception policy is **TOP**.