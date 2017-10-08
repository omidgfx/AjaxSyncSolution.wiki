# The Sync\Helper class
Representation of synchronization
## Sync\Helper Public Non-Static Methods and Constructors
<ul>
<li>Constructors
<ul><li><code>Sync\Helper::<a href="#synchelper__construct">__construct()</a></code></li></ul>
</li>
<li>Non-Static Methods
<ul>
  <li><code>Sync\Helper::<a href="#synchelperlisten">listen()</a></code></li>
  <li><code>Sync\Helper::<a href="#synchelperperform">perform()</a></code></li>
</ul>
</li>
</ul>

---

### Sync\Helper::__construct()
Creates a new Synchronize Helper object — Returns new [Sync\Helper](#the-synchelper-class) object.
#### Sync\Helper::__construct() *Description*
```php
public Sync\Helper::__construct()
```
#### Sync\Helper::__construct() *Parameters*
> This function has no parameters.
#### Sync\Helper::__construct() *Return Values*
Returns new [Sync\Helper](#the-synchelper-class) object.
#### Sync\Helper::__construct() *Errors/Exceptions*
* Throws [Sync\SyncException](Refrences-PHP-Sync.SyncException) on re-perform.
#### Sync\Helper::__construct() *Examples*
```php
$mSyncHelper = new Sync\Helper();
```
---

### Sync\Helper::listen()
Creates a new service listener.
#### Sync\Helper::listen() *Description*
```php
public void Sync\Helper::listen(string $dataKey, callable $callback)
```
&nbsp;&nbsp;&nbsp;<sup>Go to <http://php.net/manual/en/language.types.callable.php> to read more about callables.</sup>
#### Sync\Helper::listen() *Parameters*
* ***dataKey***
  * dataKey of service
* ***callback***
  * A callable for calling whenever a service with dataKey name receives by server, and returns a response for that service or throws a `Sync\SyncException`
#### Sync\Helper::listen() *Return Values*
`void`
#### Sync\Helper::listen() *Errors/Exceptions*
> None
#### Sync\Helper::listen() *Examples*
```php
$mSyncHelper = new Sync\Helper();
$mSyncHelper->listen('myDataKey', function($requests) {
    return ['key' => 'some value'];
});
```
```php
$mSyncHelper = new Sync\Helper();
$mSyncHelper->listen('myDataKey', function($requests) {
    $response = [];
    if(key_exists('param1', $requests)){
        $p1 = intval($requests['param1']);
        if($p1 < -10) throw new Sync\ServiceException('Given parameter should be larger than -10', -2);
        $response['response1'] = $p1 - 1;
    }
    return $response;
});
```
---

### Sync\Helper::perform()
Start syncing process and calls every service listeners they have been requested by client then returns an array contains responses for each requested services.
> **IMPORTANT** *Call this function after all of your listeners, cause you will not be able to call it again for same instance.*
#### Sync\Helper::perform() *Description*
```php
public array Sync\Helper::perform([ boolean $printResponse = true ])
```
#### Sync\Helper::perform() *Parameters*
* ***printResponse***
  * if `$printResponse` is not given, or **TRUE** then response array that just created would be printed as a JSON and following headers would be sent to client:<table><thead><tr><th colspan="2">Header list when `perform` function prints the response</th></tr><tr></tr><tr><th>*Header*</th><th>*Value*</th></tr></thead><tbody><tr></tr><tr><td>Pragma</td><td>no-cache</td></td><tr><td>Cache-Control</td><td>no-cache, must-revalidate</td></td><tr><td>Keep-Alive</td><td>timeout=5, max=100</td></td><tr><td>Content-Type</td><td>application/json</td></td><tr><td>Content-Length</td><td>LENGTH OF CREATED JSON</td></td></tbody></table>
  * if `$printResponse` is **FALSE** then response array would not be printed.
#### Sync\Helper::perform() *Return Values*
Returns the requested services responses as an `Array`.<br>
The response array is an associated array with following pattern:

```php
[
    '_er' => [ // This key would be created when at least one of service listeners throws a ServiceException 
        'dataKey1' => ['responseText' => 'SOME TEXT', 'status' => 404]
    ],
    '_ok' => [ // This key would be created when at least one of service listeners returns any kind of success response 
        'dataKey2' => [
            // some response
        ]
    ]
];
```

#### Sync\Helper::perform() *Errors/Exceptions*
* Throws [Sync\SyncException](Refrences-PHP-Sync.SyncException) if this function calls more than once per each instance.
#### Sync\Helper::perform() *Examples*
```php
$mSyncHelper = new Sync\Helper();
$mSyncHelper->listen('myDataKey', function($requests) {
    return ['key' => 'some value'];
});
$response = $mSyncHelper->perform(false);
```
```php
$mSyncHelper = new Sync\Helper();
$mSyncHelper->listen('myDataKey', function($requests) {
    $response = [];
    if(key_exists('param1', $requests))
        $response['response1'] = intval($requests['param1']) - 1;

    return $response;
});
$response = $mSyncHelper->perform(); // it will prints response as a JSON object
```