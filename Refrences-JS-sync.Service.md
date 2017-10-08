### Public Constructors and Non-Static Methods

* Constructor: 
  * [`sync.Service()`](#constructor)
* Non-Static Methods:
  * [`sync.Service.setDataEmitter()`](#syncservicesetdataemitter)
  * [`sync.Service.setListeners()`](#syncservicesetlisteners)
  * [`sync.Service.setAlternative()`](#syncservicesetalternative)
  * [`sync.Service.register()`](#syncserviceregister)
  * [`sync.Service.unRegister()`](#syncserviceunregister)
  * [`sync.Service.setEnabled()`](#syncservicesetenabled)
  * [`sync.Service.getEnabled()`](#syncservicegetenabled)
  * [`sync.Service.getDataKey()`](#syncservicegetdatakey)

### Constructor
Create new sync service by given `dataKey`.
```js
sync.Service(string dataKey, boolean [enabled=true])
```
###### *Constructors*'s Parameters:
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***dataKey*** | `string` | *Required* | `undefined` | Name of your sync service, try to use a unique word in your entire project for this |
| ***enabled*** | `boolean` | ***Optional*** | `true` | |
>**`enabled`** will be `true` by every kind of data or values, unless you set it exact `false`.

Example:
```js
var mService = new sync.Service("myDataKey", false);
```

### Types
##### `sync.Service.Listener`
| Property | Type | Parameters | Parameters Type | |
| --- | --- | --- | :--- | --- |
| start | `function` | `service`<br>`request` | [`sync.Service`](#constructor)<br>`JSONObject\|*` | on each time synchronization system starting to synchronize |
| success | `function` | `data`<br>`service`<br>`textStatus` <br> `jqXHR` | `JSONObject\|*`<br>[`sync.Service`](#constructor)<br>`string`<br>[`JQuery.jqXHR`](http://api.jquery.com/jquery.ajax/) | Every time synchronization has done, if service listener on back-end doesn't throw any errors.<br>The `data` parameter, will pass server's response to your service |
| error | function | `service`<br>`xhr` | [`sync.Service`](#constructor)<br>[`sync.XHR`](Refrences-JS-sync#syncxhr) | on each synchronization, if service listener on back-end throws an errors. |
| failedSync | function | `service`<br>`jqXHR` | [`sync.Service`](#constructor)<br>[`JQuery.jqXHR`](http://api.jquery.com/jquery.ajax/) | When whole synchronization failed by any reason. |
| complete | function | `service`<br>`jqXHR` | [`sync.Service`](#constructor)<br>[`JQuery.jqXHR`](http://api.jquery.com/jquery.ajax/) | Every time synchronization been done, no matter what. |
##### How to create a `sync.Service.Listener`
```js
{
    start     : function (service, request) {    },
    success   : function (data, service, textStatus, jqXHR) {    },
    error     : function (service, xhr) {    },
    failedSync: function (service, jqXHR) {    },
    complete  : function (service, jqXHR) {    }
}
```

---

### sync.Service.setDataEmitter()
![](https://img.shields.io/badge/Returns-sync.Service-red.svg?style=flat-square)

Set data emitter function.
Returns current service as a `sync.Service` object

###### *sync.Service.setDataEmitter*'s Body:
```js
sync.registerService(function dataEmitter)
```
###### *sync.Service.setDataEmitter*'s Parameters:
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***dataEmitter*** | `function` | *Required* | `undefined` | A function to create a *data-set* as a request for your service |
> Data emitter function will be executed on each synchronization time, to create parameters that you want for your service.

> return value of a **data emitter function**, should be a JSON object, this JSON object will be converted to a `PHP Associated Array` in back-end.

###### *sync.Service.setDataEmitter*'s Example:
```js
myService.setDataEmitter(function () {
    var a = 50;
    return {
        param1: a,
        param2: 'My String',
        param3: [4, "My String In Array", {foo: 78, bar: a+a}],
        param4: {
            p4A: 44,
            p4B: "str " + a
        }
    };
});
```
> PHP will get the parameters as this Associated Array:
```php
[
    'param1' => 50,
    'param2' => 'My String',
    'param3' => [4, 'My String In Array', ['foo' => 78, 'bar' => 100]],
    'param4' => [
        'p4A' => 44,
        'p4B' => 'str 50'
    ]
]
```

---

### sync.Service.setListeners()
![](https://img.shields.io/badge/Returns-sync.Service-red.svg?style=flat-square)

Set data emitter function.
Returns current service as a `sync.Service` object

###### *sync.Service.setListeners*'s Body:
```js
sync.setListeners(sync.Service.Listener listeners)
```

###### *sync.Service.setListeners*'s Parameters:
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***listeners*** | [`sync.Service.Listener`](#syncservicelistener) | *Required* | `undefined` | A `Listener` to listen service events.<br>[Read more...](#syncservicelistener) |
> Don't know how to create a [`sync.Service.Listener`](#syncservicelistener)? So, Click [here](#how-to-create-a-syncservicelistener) please.

###### *sync.Service.setListeners*'s Example:
```js
myService.setListeners(
    {
        start     : function (service, request) {
            console.log("START ============ Service: " + service.getDataKey());
            console.log(service);
            console.log("==================");
        },
        success   : function (data, service, textStatus, jqXHR) {
            console.log("SUCCESS ========== Service: " + service.getDataKey());
            console.log(data);
            console.log("==================");
        },
        error     : function (service, xhr) {
            console.log("ERROR ============ Service: " + service.getDataKey());
            console.log(xhr);
            console.log("==================");
        },
        failedSync: function (service, jqXHR) {
            console.log("FAILEDSYNC ======= Service: " + service.getDataKey());
            console.log(jqXHR);
            console.log("==================");
        },
        complete  : function (service, jqXHR) {
            console.log("COMPLETE ========= Service: " + service.getDataKey());
            console.log(jqXHR);
            console.log("==================");
        }
    });
```

---

### sync.Service.setAlternative()
![](https://img.shields.io/badge/Returns-sync.Service-red.svg?style=flat-square)

Set alternative.

>If a number like `2` passed into this function, then synchronization system will run this service in every `2` times of synchronize.

Returns current service as a `sync.Service` object

###### *sync.Service.setAlternative*'s Body:
```js
sync.Service.setAlternative(int every)
```
###### *sync.Service.setAlternative*'s Parameters:

| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***every*** | `int` | *Required* | `undefined` |  |

###### *sync.Service.setAlternative*'s Example:
```js
myService.setAlternative(2);
```

---

### sync.Service.register()
![](https://img.shields.io/badge/Returns-sync.Service-red.svg?style=flat-square)

Register service on [`sync`](Refrences-JS-sync).
> This function uses [`sync.registerService()`](Refrences-JS-sync#syncregisterservice) to register itself.

Returns current service as a `sync.Service` object

###### *sync.Service.register*'s Body:
```js
sync.Service.register()
```
###### *sync.Service.register*'s Parameters:
> **This function has no parameters**
###### *sync.Service.register*'s Example:
```js
myService.register();
```
---

### sync.Service.unRegister()
![](https://img.shields.io/badge/Returns-sync.Service-red.svg?style=flat-square)

Un-Register service on [`sync`](Refrences-JS-sync).
> This function uses [`sync.unRegisterService()`](Refrences-JS-sync#syncunregisterservice) to un-register itself.

Returns current service as a `sync.Service` object

###### *sync.Service.unRegister*'s Body:
```js
sync.Service.unRegister()
```
###### *sync.Service.unRegister*'s Parameters:
> **This function has no parameters**
###### *sync.Service.unRegister*'s Example:
```js
myService.unRegister();
```
---

### sync.Service.setEnabled()
![](https://img.shields.io/badge/Returns-sync.Service-red.svg?style=flat-square)

Enables service by passing `true` and disables it by `false`

Returns current service as a `sync.Service` object

###### *sync.Service.setEnabled*'s Body:
```js
sync.Service.setEnabled(boolean state)
```
###### *sync.Service.setEnabled*'s Parameters:
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***state*** | `boolean` | *Required* | `undefined` | `true` will enables service and `false` will disables it |

###### *sync.Service.setEnabled*'s Example:
```js
myService.setEnabled(false);
```
---

### sync.Service.getEnabled()
![](https://img.shields.io/badge/Returns-boolean-red.svg?style=flat-square)

Returns current state of service as a `false` or a `true`

###### *sync.Service.getEnabled*'s Body:
```js
sync.Service.getEnabled()
```
###### *sync.Service.getEnabled*'s Parameters:
> **This function has no parameters**
###### *sync.Service.getEnabled*'s Example:
```js
var mServiceState = myService.getEnabled(); // returns a boolean
```
---

### sync.Service.getDataKey()
![](https://img.shields.io/badge/Returns-string-red.svg?style=flat-square)

Returns data key of service.

###### *sync.Service.getDataKey*'s Body:
```js
sync.Service.getDataKey()
```
###### *sync.Service.getDataKey*'s Parameters:
> **This function has no parameters**
###### *sync.Service.getDataKey*'s Example:
```js
var mServiceDataKey = myService.getDataKey();
```