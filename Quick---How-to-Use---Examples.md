![logo](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logo.png)
# How to use this framework?
The framework is meant to be flexible to your needs. However, the are many moving parts that include inheritance, configuration (custom-metadata), various behaviors, etc. This section is not about augmenting or enhancing; but rather, how to use it now.

## Logging in code
The most common ask will be logging. There are already **four** [loggers](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Logging). Which logger you use is touched in section, **How to change**. The common ( and consistent) way to log information is shown below:

```
accc_ApexEnvironment.getRuntimeEnvironment().logger().write('Entered');
```
The method,_write_, shown in the example above, uses the default LogLevel (**DEBUG**). The LogLevel defines the amount of additional information written out.  The write behaviour can vary based on it's underlying concrete class and which environment (test,debug,production). The important fact is ... **it does not change nor need to be commented out based on environment!!**

The other methods are

| Method | Comment | Example |
| - | - | - |
| trace | trace messages behaves like a write,but only if trace flag is on | accc_ApexEnvironment.getRuntimeEnvironment().logger().trace('Entered');
| info | info, sets the LogLevel to **INFO** | accc_ApexEnvironment.getRuntimeEnvironment().logger().info('Entered');
| warn | warn, sets the LogLevel to **WARN** | accc_ApexEnvironment.getRuntimeEnvironment().logger().warn('warning mesg');
| error| error, sets the LogLevel to **ERROR** | accc_ApexEnvironment.getRuntimeEnvironment().logger().error('Error encountered');
| fine | fine, sets the LogLevel to **FINE** | accc_ApexEnvironment.getRuntimeEnvironment().logger().fine('granular detail');
| finer| finer, sets the LogLevel to **FINER** | accc_ApexEnvironment.getRuntimeEnvironment().logger().finer('Finer detail');
| finest| finest, sets the LogLevel to **FINEST** | accc_ApexEnvironment.getRuntimeEnvironment().logger().finest('Finest detail');
| write|  write the message; you have to set the specific LogLevel via _loglevel_; the default is **DEBUG** | accc_ApexEnvironment.getRuntimeEnvironment().logger().write('Finest detail');

The logger is defined at run-time. You can control which logger you use and in which environment (_test_,_production_,_debug_)  via the custom metadata. 

## Use of Trace
If you browse through the code you will see me use **trace*. This allows me to see values; but only if _tracing_ is enabled. It is does not give me **ALL** data information (as found with _finest_) but provide a way to perform quick checks.
```
public boolean cacheValue(String nameOrLabel, string soqlQuery) {
		accc_ApexEnvironment.getRuntimeEnvironment().logger().trace('Entered nameOrLabel=' + nameOrLabel + ', soqlQuery=' + soqlQuery );

		if ( string.isBlank(nameOrLabel) ||
		        string.isBlank(soqlQuery) ) {
			return false;
		}

		accc_DataCachingDataModel.CacheInformation cacheInfo = this.findCacheStrategy(nameOrLabel);

		return this.regexSoqlQueryCheck(soqlQuery, cacheInfo);
	} // end of cacheValue
```
## How to Change
The type of logger used is based on environment (_test_,_production_,_debug_) 

* **Debug** (i.e. Are you in a sandbox?)
* **Test** (i.e., Are you running in a Test (**Test.isRunning**)?)
* **Production** (neither item 1 nor 2)

This information is controlled in the custom metadata **accc_Apex_Code_Configuration__mdt**.
![config-ex-cmdt](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/apex-code-config-example-cmdt.png)
The example above, if you look at _test_ configuration above (outlined in red), you will see that the logging behavior is defined to use _accc_ApexLogger_ (which writes to the system-debug log); while in a production environment, _accc_NoOpLogger_, is defined (which **DOES NOT** write out any data when called).
