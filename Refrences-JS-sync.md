### Public Static Methods

* [`sync.registerService()`](#syncregisterservice)
* [`sync.unRegisterService()`](#syncunregisterservice)
* [`sync.setEnabled()`](#syncsetenabled)
* [`sync.init()`](#syncinit)
* [`sync.getService()`](#syncgetservice)

### Properties

* List of public properties:
  * **`url`** URL of synchronization controller.
  * **`interval`** Synchronization interval in second.
  * **`requestMethod`** HTTP Request method for synchronization. only `"POST"`, `"post"`, `"GET"` and `"get"` are valid
* Properties Usage:
```js
sync.url           = "some-url.php";
sync.interval      = 5;
sync.requestMethod = "POST";
```
> Changing properties has no effects on in-process synchronization. You may see effects on next synchronize.

### Types
##### `sync.XHR`
| Property | Type | Description |
| --- | --- | --- |
| responseText | `string`<br>or<br>`null` | Message of received error that occurs in service listeners on server |
| status | `int`<br>or<br>`null` |  Status code of received error that occurs in service listeners on server |

---

### sync.registerService()
![](https://img.shields.io/badge/Returns-boolean-red.svg?style=flat-square)
###### *sync.registerService*'s body
```js
sync.registerService(sync.Service service)
```
Registers the given sync services. Returns `true` if service has been registered successfully, otherwise returns `false`.

###### *sync.registerService*'s parameters
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***service*** | `sync.Service` | *Required* | `undefined` | Service to be registered |

---

### sync.unRegisterService()
![](https://img.shields.io/badge/Returns-boolean-red.svg?style=flat-square)
###### *sync.unRegisterService*'s body
```js
sync.unRegisterService(string dataKey)
```
Un-Register sync services by data key of service. Returns `true` if service has been un-registered successfully, otherwise returns `false`.

###### *sync.unRegisterService*'s parameters
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***dataKey*** | `string` | *Required* | `undefined` | Data key of service to be un-registered |

---

### sync.setEnabled()
![](https://img.shields.io/badge/Returns-void-red.svg?style=flat-square)
###### *sync.setEnabled*'s body
```js
sync.setEnabled(boolean state)
```
Toggles state of synchronization by passing `true` or `false` into this method.

if you passed `false`, then synchronization and all of services and their listeners going to be stopped at the moment. And if you passed `true`, then synchronization and all of services and their listeners going to be started at the moment. 

###### *sync.setEnabled*'s parameters
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***state*** | `boolean` | *Required* | `undefined` | State of synchronization to be set |

---

### sync.init()
![](https://img.shields.io/badge/Returns-boolean-red.svg?style=flat-square)
###### *sync.init*'s body
```js
sync.init(string url, int [interval=3], string [requestMethod="POST"], boolean [state=undefined])
```
Initialize synchronization proccess. Returns current state as a `true` or a `false`.

###### *sync.init*'s parameters
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***url*** | `string` | *Required* | `undefined` | URL of synchronization controller in Back-end |
| ***interval*** | *`[int]`* | *Optional* | `3` | Synchronization interval in second |
| ***requestMethod*** | *`[string]`* | *Optional* | `"POST"` | HTTP Request method for synchronization. only `"POST"`, `"post"`, `"GET"` and `"get"` are valid|
| ***state*** | *`[boolean]`* | *Optional* | `true` | Synchronization state. `undefined`, `true` and `false` are valid|

---

### sync.getService()
![](https://img.shields.io/badge/Returns-sync.Service|undefined-red.svg?style=flat-square)
###### *sync.getService*'s body
```js
sync.getService(string dataKey)
```
Initialize synchronization proccess. If service was found, then returns it as a `sync.Service` otherwise returns `undefined`.

###### *sync.getService*'s parameters
| Name | Type | Necessity | Default | Descriptions |
| --- | --- | --- | --- | --- |
| ***dataKey*** | `string` | *Required* | `undefined` | data key of service that you seeking for |