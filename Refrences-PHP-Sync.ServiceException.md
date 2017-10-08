# The Sync\ServiceException class
By [throwing](http://php.net/manual/en/language.exceptions.php) this exception in a [Service Listener](Refrences-PHP-Sync.Helper#synchelperlisten), the ["`error` Event Listener"](Refrences-JS-sync.Service#syncservicelistener) of the [sync service](Refrences-JS-sync.Service) that this exception thrown in its service listener, will be executed in javascript, in case that the service requested by client.

**Extends [Exception](http://php.net/manual/en/class.exception.php).**<br>
<sup>Exception is the base class for all Exceptions in **PHP 5**, and the base class for all user exceptions in **PHP 7**.</sup><br><sup>Go to <http://php.net/manual/en/class.exception.php> for more information about `Exception` class.</sup>

## Constructor
```php
 public Exception::__construct ([ string $message = "" [, int $code = NULL [, Throwable $previous = NULL ]]] )
 ```
### Constructor's parameters
* message
  * The Exception message to throw.
* code
  * The Exception code.
* previous
  * The previous exception used for the exception chaining.<br><div><blockquote>**Note:** Calling the constructor of class Sync\ServiceException from a subclass ignores the default arguments, if the properties `$code` and `$message` are already set.</blockquote></div>
## Example
```php
throw new Sync\ServiceException("Resource Not Found In Service", -150, null);
```

