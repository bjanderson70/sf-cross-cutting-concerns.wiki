![logo](https://github.com/bjanderson70/sf-cross-cutting-concerns/blob/master/imgs/logo.png)
# How to use this framework?
The framework is meant to be flexible to your needs. However, the are many moving parts that include inheritance, configuration (custom-metadata), various behaviors, etc. This section is not about augmenting or enhancing; but rather, how to use it now.

## Logging in code
The most common ask will be logging. There are already **four** [loggers](https://github.com/bjanderson70/sf-cross-cutting-concerns/wiki/Logging). Which logger you use is touched in section, **How to change**. The common ( and consistent) way to log debug information is shown below:

```
accc_ApexEnvironment.getRuntimeEnvironment().logger().debug('Entered');
```
The method,_debug_, shown in the example above, sets the LogLevel. The LogLevel defines the amount of additional information written out. The other methods are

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

The logger is defined at run-time. You can control which logger you use and in which environment (test,production,debug) via the custom metadata. 

## How to Change