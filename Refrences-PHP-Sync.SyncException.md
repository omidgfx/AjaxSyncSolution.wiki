# The Sync\SyncException class
By [throwing](http://php.net/manual/en/language.exceptions.php) this exception in **any** [Service Listener](Refrences-PHP-Sync.Helper#synchelperlisten), the ["`failedSync` Event Listeners"](Refrences-JS-sync.Service#syncservicelistener) of [sync service**s**](Refrences-JS-sync.Service) that those sync services requested by client, will be executed in javascript.

**Extends [Exception](http://php.net/manual/en/class.exception.php).**<br>
<sup>Exception is the base class for all Exceptions in **PHP 5**, and the base class for all user exceptions in **PHP 7**.</sup><br><sup>Go to <http://php.net/manual/en/class.exception.php> for more information about `Exception` class.</sup>

## Constructor
```php
 public Exception::__construct ([ string $message = "" [, int $code = 500 [, Throwable $previous = NULL ]]] )
 ```
### Constructor's parameters
* message
  * The Exception message to throw.
* code
  * The Exception code.<div>Should be an **HTTP status code** from `4xx Client errors` class or `5xx Server errors` class. when the error you want to create causes the entire synchronization operation.<br><sup>Go to <https://en.wikipedia.org/wiki/List_of_HTTP_status_codes> for more information about HTTP status code.</sup></blockquote><br>Default value is `500` for `Internal Server Error`</div>
* previous
  * The previous exception used for the exception chaining.<br><div><blockquote>**Note:** Calling the constructor of class Sync\SyncException from a subclass ignores the default arguments, if the properties `$code` and `$message` are already set.</blockquote></div>
## Example
```php
throw new Sync\SyncException("Resource Not Found", 404, null);
```
