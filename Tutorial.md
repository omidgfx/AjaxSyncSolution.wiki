## Table of Content

* [Description](#description)
* [Requirements](#requirements)
* **Step 1**: [Define a place for the project](#step-1)
* **Step 2**: [Download the package](#step-2)
* **Step 3**: [Copy the required files to the project directory](#step-3)
* **Step 4**: [![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b3/Echo_link-blue_icon.svg/16px-Echo_link-blue_icon.svg.png)](#step-4)
  * **Section 1:** [Create HTML and include the assets](#step-41-create-html-and-include-the-assets)
  * **Section 2:** [Create a viewport for displaying the data](#step-42-create-a-viewport-for-displaying-the-data)
  * **Section 3:** [Do some magic with CSS for prettifying the page](#step-43-do-some-magic-with-css-for-prettifying-the-page-optional) (Optional)
  * **Section 4:** [Create a <script> tag](#step-44-create-a-script-tag)
  * **Section 5:** [Create a Synchronization Service](#step-45-create-a-synchronization-service)
  * **Section 6:** [Set the data emitter function to the service](#step-46-set-the-data-emitter-function-to-the-service)
  * **Section 7:** [Set event listeners of the service](#step-47-set-event-listeners-of-the-service)
  * **Section 8:** [Register the service](#step-48-register-the-service)
* **Step 5**: [![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b3/Echo_link-blue_icon.svg/16px-Echo_link-blue_icon.svg.png)](#step-5)
  * **Section 1:** [Create sync controller PHP file](#step-51-create-sync-controller-php-file)
  * **Section 2:** [Import Synchronization Helper class](#step-52-import-synchronization-helper-class)
  * **Section 3:** [Copy prepared number related data into the project](#step-53-copy-prepared-number-related-data-into-the-project)
  * **Section 4:** [Create a Sync\Helper object](#step-54-create-a-synchelper-object)
  * **Section 5:** [Create a service listener](#step-55-create-a-service-listener)
  * **Section 6:** [PERFORM synchronization](#step-56-perform-synchronization)
* **Step 6**: [Execute](#step-6)


## Description
This tutorial will teach you how to create a synchronization service and respond to it correctly through the server. So sit tight because you are going to learn something very useful.

In this tutorial, We'll create a simple project that has a synchronization service to send a random number to the server every 10 seconds, and then PHP finds the data assigned to that number, and responds those data to the synchronization service.

**I have selected *"Top 20 Motivational Quotes"* from [realbuzz.com](https://www.realbuzz.com/articles-interests/fitness/article/top-20-motivational-quotes/), to be the number related data in the project.**   
## Requirements
* A PHP web server like *WAMP Server*, *XAMPP*, *EasyPHP*, *LAMP*, etc.
* Any Text editor like *Windows Notepad*, *Notepad++*, *Textmate*, etc.
* **JQuery 1.12.4** or any *JQuery 1.1x.x*<blockquote><sup><https://code.jquery.com/jquery-1.12.4.min.js></sup></blockquote>
* AjaxSyncSolution (currently v1.0) package.<br><sup><https://github.com/pejmanchatrrooz/AjaxSyncSolution/archive/master.zip></sup>
---

## Step 1
### Define a place for the project
Create a new directory under your web server root directory and rename it to **`sync_solution`**

>I'm using *WAMP Server* so my web server root directory is **`C:\wamp\www`**.<br>The URL of my project would be *`http://127.0.0.1/sync_solution`*

<sup>Go to <https://en.wikipedia.org/wiki/Webserver_directory_index> to learn about web server root directory.<br>You can find the location of your web server root directory in your web server documentations.</sup>

## Step 2
### Download the package
Download AjaxSyncSolution (currently v1.0) package.<br><sup><https://github.com/pejmanchatrrooz/AjaxSyncSolution/archive/master.zip></sup>

## Step 3
### Copy the required files to the project directory 
Extract downloaded AjaxSyncSolution package, and then:
1. Copy `syncsolution.min.js` from `src\js` directory into **`sync_solution`**[![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ac/VisualEditor_-_Icon_-_Help.svg/16px-VisualEditor_-_Icon_-_Help.svg.png)](#step-1).
2. Copy `SyncHelper.php` from `src\php` directory into **`sync_solution`**[![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ac/VisualEditor_-_Icon_-_Help.svg/16px-VisualEditor_-_Icon_-_Help.svg.png)](#step-1).
## Step 4
### Step 4.1: Create HTML and include the assets
Navigate to **`sync_solution`**[![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ac/VisualEditor_-_Icon_-_Help.svg/16px-VisualEditor_-_Icon_-_Help.svg.png)](#step-1), then create a file `index.html` .

Open created `index.html` file in your text editor, then copy following code in it:
```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script type="text/javascript" src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
    <script type="text/javascript" src="syncsolution.min.js"></script>
</head>
<body>

</body>
</html>
```

### Step 4.2: Create a viewport for displaying the data
As we mentioned before, our number related data, are some quotes.

Each quote was said by a person, so you need 3 units for displaying this kind of data, one for each part of the quote
1. Quote's number
2. Quote's text
3. Name of the person who the quote belongs to

Copy following `HTML` into the [`index.html`](#step-41-create-html-and-include-the-assets) between **`<body>`** and **`</body>`** .
```html
<div class="quote">
    <h2 id="number"></h2>
    <h3 id="text"></h3>
    <h4 id="name"></h4>
</div>
``` 
> `<h2 id="number"></h2>` for **Quote's number**<br>
> `<h3 id="text"></h3>` for **Quote's text**<br>
> `<h4 id="name"></h4>` for **Name of the person who the quote belongs to**

### Step 4.3: Do some magic with CSS for prettifying the page (*Optional*)
This section is not required, but please do it just for the sake of beauty.

Copy following code and paste it right before **`<\head>`** in the [`index.html`](#step-41-create-html-and-include-the-assets) .
```html
<style>
    .quote,.quote:before{font-family:sans-serif}.quote{font-size:12px;margin:20px auto;border:2px solid #80a83d;background:#daf9d3;color:#80a83d;width:400px;position:relative;padding:10px;border-radius:8px}.quote:before{position:absolute;left:-.5em;content:'“';top:0;font-size:120px;float:left}#name,#number,#text{margin:0}#number{font-size:12px;float:left;margin:4px 8px 0 0;padding:4px 6px;background:#80a83d;color:#fff;border-radius:5px}#name{text-align:right;color:#81a673;margin-top:16px;padding-top:8px;border-top:4px dotted #cfebc8}
</style>
```
>#### **SO FAR, THE MAIN FRAME HAS BEEN MADE.**

### Step 4.4: Create a <script> tag

Copy following code and paste it right before **`<\head>`** in the [`index.html`](#step-41-create-html-and-include-the-assets) .
```html
<script type="text/javascript">
    
</script>
``` 

### Step 4.5: Create a Synchronization Service
A synchronization service is a [**`sync.Service`**](Refrences-JS-sync.Service) object.

Copy following code into [**`<script>`**](#javascript-tag) tag, between **`<script type="text/javascript">`** and **`</script>`** .
###### `quoteService` object
```js
var quoteService = new sync.Service("quote_service");
```
> *"quote_service"* is [`quoteService`](#quoteservice-object)'s data key.</sup>

### Step 4.6: Set the data emitter function to the service
> <sup>The **data emitter function** should return a JSONObject as a service's request on each synchronize.</sup>

According to the [project's description](#description), a random number needed to be sent to the server and server will response the quote that related with the number.

So the  data emitter should create a random number and put that number in a JSONObject to be the [**`quoteService`**](#quoteservice-object)'s request on each synchronize.

<sub>Copy following code into [**`<script>`**](#javascript-tag) tag in the line after [**`var quoteService = new ...`**](#quoteservice-object):</sub>
```js
quoteService.setDataEmitter(function () {
    var rand = Math.floor(Math.random() * 20) + 1; // <- We've got 20 quotes so this code generates a random number between 1 to 20
    return {'random_quote': rand};
});
```

### Step 4.7: Set event listeners of the service
On each time synchronize different events happens in synchronization services and synchronization system execute an event listener that is related by happened event. Let's create these kind of event listeners.  

[Read more](Refrences-JS-sync.Service#syncservicelistener) about synchronization service event listeners

<sub>Copy following code in [**<script>**](#javascript-tag) tag, right before **`</script>`** :</sub>
```js
quoteService.setListeners(
    {
        start     : function (service, request) {
            console.log("Start Synchronization.\tService: " + service.getDataKey());
        },
        success   : function (data, service, textStatus, jqXHR) {
            console.log("Synchronized successfully.\tService: " + service.getDataKey());
            // set data to html elements
            document.getElementById('number').innerText = data['quote']['number'];
            document.getElementById('text').innerText   = data['quote']['text'];
            document.getElementById('name').innerText   = data['quote']['name'];
        },
        error     : function (service, xhr) {
            console.log("An error occurred in service.\tService: " + service.getDataKey());
        },
        failedSync: function (service, jqXHR) {
            console.log("An error occurred in whole synchronization process.\tService: " + service.dataKey);
        },
        complete  : function (service, jqXHR) {
            console.log("Synchronization completed.\tService: " + service.getDataKey());
        }
    });
```
### Step 4.8: Register the service

<sub>Copy following code in [**<script>**](#javascript-tag) tag, right before **`</script>`** :</sub>
```js
quoteService.register();
```
Initialize `sync` like this:

<sub>Copy following code in [**<script>**](#javascript-tag) tag, in the line after **`quoteService.register();`** :</sub>
```js
sync.init('sync_controller.php', 10);
```

## Step 5
### Step 5.1: Create sync controller PHP file
Navigate to **`sync_solution`**[![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ac/VisualEditor_-_Icon_-_Help.svg/16px-VisualEditor_-_Icon_-_Help.svg.png)](#step-1), then create a file `sync_controller.php` .

Open created `sync_controller.php` file in your text editor then create a **`<?php ?>`** tag in it:
###### <?php tag:
```php
<?php

?>

```

### Step 5.2: Import Synchronization Helper class
Import [`SyncHelper.php`](#step-3) into [**`sync_controller.php`**](#step-5) by [`require_once`](http://php.net/manual/en/function.require-once.php) function.

<sub>Copy following code into [**`sync_controller.php`**](#step-5), between **`<?php`** and **`?>`** :
```php
require_once "SyncHelper.php";
```

### Step 5.3: Copy prepared number related data into the project 
We prepared the **number related data** as a PHP array, so please just copy it in the line after **`require_once "SyncHelper.php";`** :
```php
$quotes = [ 1  => [ 'text' => "It's not the size of the dog in the fight, but the size of the fight in the dog.", 'name' => "Archie Griffen" ], 2  => [ 'text' => "Nothing lasts forever. Not even your troubles.", 'name' => "Arnold H Glasgow" ], 3  => [ 'text' => "There are only two ways to live your life. One is as though nothing is a miracle. The other is as though everything is a miracle", 'name' => "Albert Einstein" ], 4  => [ 'text' => "Take chances, make mistakes. That's how you grow. Pain nourishes your courage. You have to fail in order to practice being brave.", 'name' => "Mary Tyler Moore" ], 5  => [ 'text' => "Being strong means rejoicing in who you are, complete with imperfections.", 'name' => "Margaret Woodhouse" ], 6  => [ 'text' => "If you don’t go after what you want, you’ll never have it. If you don’t ask, the answer is always no. If you don’t step forward, you’re always in the same place.", 'name' => "Nora Roberts" ], 7  => [ 'text' => "I've missed more than 9,000 shots in my career. I've lost almost 300 games. Twenty-six times I've been trusted to take the game-winning shot and missed. I've failed over and over and over again in my life. And that is why I succeed.", 'name' => "Michael Jordan" ], 8  => [ 'text' => "The only place you find success before work is in the dictionary.", 'name' => "May V Smith" ], 9  => [ 'text' => "You're going to fail your way to success, you have nothing to be ashamed of so keep your head up. It’s much easier to come up with excuses of why you can't do it. If you do what is easy your life will be hard.", 'name' => "Les Brown" ], 10 => [ 'text' => "A life spent making mistakes is not only more honorable, but more useful than a life spent doing nothing.", 'name' => "George Bernard Shaw" ], 11 => [ 'text' => "Nobody can make you feel inferior without your consent.", 'name' => "Eleanor Roosevelt" ], 12 => [ 'text' => "It took me a long time not to judge myself through someone else's eyes.", 'name' => "Sally Field" ], 13 => [ 'text' => "I quit being afraid when my first venture failed and the sky didn't fall down.", 'name' => "Allen H Neuharth" ], 14 => [ 'text' => "Hope never abandons you, you abandon it.", 'name' => "George Weinberg" ], 15 => [ 'text' => "The only thing keeping you from getting what you want is the story you keep telling yourself about why you don't have it. People who are willing to die to succeed will tend to succeed.", 'name' => "Tony Robbins" ], 16 => [ 'text' => "People are like stained-glass windows. They sparkle and shine when the sun is out, but when the darkness sets in their true beauty is revealed only if there is light from within. ", 'name' => "Elisabeth Kübler-Ross" ], 17 => [ 'text' => "Nothing splendid has ever been achieved except by those who dared believe that something inside of them was superior to circumstance.", 'name' => "Bruce Barton" ], 18 => [ 'text' => "Aerodynamically the bumblebee shouldn't be able to fly, but the bumblebee doesn't know that so it goes on flying anyway.", 'name' => "Mary Kay Ash" ], 19 => [ 'text' => "The secret is in not giving up, of all the greats they didn't quit. If you quit I guarantee you're gonna fail, but you don't know what's gunna happen if you don't give in.", 'name' => "Eric Thomas" ], 20 => [ 'text' => "Just decide; what's it's gonna be, who you're gonna be and how your gonna do it, and then from that point, the universe will get out of your way.", 'name' => "Will Smith" ] ]; 
```

### Step 5.4: Create a [Sync\Helper](Refrences-PHP-Sync.Helper#synchelper__construct) object

<sub>Copy following code into [**`sync_controller.php`**](#step-5) in the line after **`$quotes = [ 1  => [ 'text' =>...`** :</sub>
```php
$helper = new \Sync\Helper();
```

### Step 5.5: Create a service listener
Create a [service listener](Refrences-PHP-Sync.Helper#synchelperlisten) for [`quoteService`](#quoteservice-object) :

<sub>Copy following code into [**`sync_controller.php`**](#step-5), in the line before **`?>`** :</sub>

```php
$helper->listen('quote_service', function($request) {
    global $quotes;
    $response = [];
    if(key_exists('random_quote', $request)) {
        $number            = intval($request['random_quote']);
        $response['quote'] = [
            'number' => $number,
            'text'   => $quotes[ $number ]['text'],
            'name'   => $quotes[ $number ]['name'],
        ];
    } else throw new \Sync\ServiceException('Invalid Number');

    return $response;
});
```
### Step 5.6: **PERFORM** synchronization
<sub>Copy following code into [**`sync_controller.php`**](#step-5), in the line before **`?>`** :</sub>
```php
$helper->perform();
```

## Step 6
#### Execute
Run the project in a browser by opening project's URL.
Project's url must be an address like this:
><http://127.0.0.1/sync_solution>

---
#### All Done.

You can download this tutorial source code from [here](https://github.com/pejmanchatrrooz/AjaxSyncSolution/tree/master/tutorial-project)