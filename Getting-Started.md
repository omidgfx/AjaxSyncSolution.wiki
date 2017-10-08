An overview of AjaxSyncSolution, how to download and use, basic templates and examples, and more.

AjaxSyncSolution helps you to sync many data using by only one **HTTP Request** per each synchronize.
This guide will help you to learn how to install and use AjaxSyncSolution.

## Table of Content
* [How AjaxSyncSolution works?](#how-ajaxsyncsolution-works)
* [Requirements](#requirements)
* [Include the assets](#include-the-assets)
* [Basic usage of Javascripts](#basic-usage-of-javascripts)
* [Basic usage of PHP](#basic-usage-of-php)

## How AjaxSyncSolution works?
if you need to have multiple sync requests in your page/project then AjaxSyncSolution will help you to collect them all as an Ajax Request, and then send them all through only one **HTTP Request** per each synchronize.
* Sync requests called <b>Sync Service</b> in our solution

**Sync service** is a class for creating multiple services for your synchronization. Each service must have a unique `dataKey`, so you can categorize them and rich them in your **PHP** script, they have their own request/response parameters.

request parameters can be created by a simple [`dataEmitter`](Refrences-JS-sync.Service#syncservicesetdataemitter) function in a service, and response parameters will be passed into  `on success` listener of each service.

[Read more](Refrences-JS-sync.Service#syncservicelistener) about service listeners...


## Requirements
[![jquery-1.12.4](https://img.shields.io/badge/JQuery-1.12.4-red.svg?style=flat-square)](https://code.jquery.com/jquery-1.12.4.min.js)

[JQuery](http://jquery.com): The officially supported JQuery for running AjaxSyncSolution is [jquery-1.12.4](https://code.jquery.com/jquery-1.12.4.min.js)

## Include the assets
Include the following lines of code in the `<head>` section of your HTML and make sure the address of <b>syncsolution.min.js</b> is right.

```html
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script src="syncsolution.min.js"></script>
```

## Basic usage of Javascripts
* create a service
```js
var myService = new sync.Service('myDataKey');
```
* create a `dataEmitter` for your service
```js
myService.setDataEmitter(function (service) {
    return {
        'param1': 10,
        'param2': 'My String'
    }
});
```
* set Listeners to your service
```js
myService.setListeners(
    {
        start     : function (service) { },
        success   : function (data, service, textStatus, jqXHR) { },
        error     : function (service, xhr) { },
        failedSync: function (service, jqXHR) { },
        complete  : function (service, jqXHR) { }
    });
```
* Register your service
```js
myService.register();
```

Service is created successfully, now we need to initialize sync to start synchronization by
```js
sync.init(string PHP_SCRIPT_ADDRESS, int INTERVAL_IN_SECONDS, string "POST"|"GET" REQUEST_METHOD, boolean STATE);
```
Example:
```js
sync.init('address/of/my/sync/controller.php', 3, 'POST', true);
````

Full Example for javascript:
```js
new sync.Service('myDataKey')
    .setDataEmitter(function (service) {
        return {
            'param1': 10,
            'param2': 'My String'
        }

    }).setListeners(
    {
        start     : function (service) {
            console.log("START ============ Service: " + service.dataKey);
            console.log(service);
            console.log("==================");
            },
        success   : function (data, service, textStatus, jqXHR) {
            console.log("SUCCESS ========== Service: " + service.dataKey);
            console.log(data);
            console.log("==================");
            },
        error     : function (service, xhr) {
            console.log("ERROR ============ Service: " + service.dataKey);
            console.log(xhr);
            console.log("==================");
        },
        failedSync: function (service, jqXHR) {
            console.log("FAILEDSYNC ======= Service: " + service.dataKey);
            console.log(jqXHR);
            console.log("==================");
        },
        complete  : function (service, jqXHR) {
            console.log("COMPLETE ========= Service: " + service.dataKey);
            console.log(jqXHR);
            console.log("==================");
        }
    }).register();

sync.init('sync.php', 3, 'POST', true);
```
## Basic usage of PHP
* import `SyncHelper.php` using
```php
require_once "SyncHelper.php";
```
* Create an instance of `Sync\Helper`:
```php
$syncHelper = new Sync\Helper();
```
* Create listener for each service that you created in your javascripts like this:
```php
$syncHelper->listen('myDataKey', function($requests) {
    if(key_exists('param1', $requests)) {
        $num = intval($requests['param1']);
        if($num == 15)
            throw new \Sync\ServiceException('message of error', -10);

        return ['number' => $num + 1];

    }

    return [];
});
```
* After you created all of your listeners, then you need to start synchronization in your php file by this code:
```php
$syncHelper->perform();
```
