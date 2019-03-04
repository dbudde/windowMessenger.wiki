**windowMessenger** is a script that allows communication between two windows. To see how this is possible, lets start with some quick and easy example code. For this example, it is assumed that there is a parent window and a child iFrame window. First you will need to include the **windowMessenger** script into your two windows like this.

`<script src="windowMessenger.js" data-autoregister="true"></script>`

Next, you will need to send a message from the parent window to the child iFrame window where it will be intercepted and handled. Code in the parent window could look something like this.

`$(window).messenger("post", "How are you today?");`

The code on the child iFrame may look something like this.

`$(window).on("messageReceived", function(ev, message, id) { alert(message); });`

Additional information and code references can be found in the following sections. Each section contains important information on code use and security, so please review each section.

* [Dependencies](#dependencies)
* [Code Examples & Reference](#code-examples--reference)
   * [Method Reference](https://github.com/dbudde/windowMessenger/wiki/Method-Reference)
* [Automatic Registration](#automatic-registration)
* [Enable Execute](#enable-execute)
* [Trusted Origins](#trusted-origins)
* [Window Security](#window-security)
<br />

## Dependencies
**windowMessenger** is a jQuery UI based widget and because of this it has a dependency requirement that jQuery and jQuery UI be loaded in order for it to function. **windowMessenger** uses jQuery UI's widget structure for it's coding framework, but does not use any other portion of jQuery UI and has some limited usage of jQuery selectors, which means it should be compatible with several versions back of jQuery and jQuery UI. **windowMessenger** has only been tested with jQuery 2.2.4 and jQuery UI 1.12.1.
<br />

## Code Examples & Reference

Code examples are available in the project repository under `/example/cross-domain/` and `/example/local/`. Both examples demonstrate communication between a parent window and a child iFrame.

* **Cross-Domain** - The cross domain example demonstrates how two windows on different domains can communicate back and forth. This example uses [Automatic Registration](#automatic-registration) which makes use of the any origin (&#42;) in order to facilitate communication between windows since the example does not know the domains involved. Do **NOT** use [Automatic Registration](#automatic-registration) in production systems. Read the section information to understand the security issues.

   Click the link to view a demonstration of the example: <a href="http://cfapplication.com/projects/windowMessenger/index.html" target="_blank">Cross Domain Example</a>

* **Local** - The local example contains files that can be ran on your local machine or on your own website. This example expects the files to be contained on the same domain and contains code demonstrating how the window origin is added.

The [Method Reference](https://github.com/dbudde/windowMessenger/wiki/Method-Reference) is available [here](https://github.com/dbudde/windowMessenger/wiki/Method-Reference).
<br />

## Automatic Registration
Automatic registration is the process by which the **windowMessage** widget attempts to locate the parent or child windows of the current window. Automatic registration can be turned on by adding a data attribute to the **windowMessenger** script tag like this (`<script src="windowMessenger.js" data-autoregister="true"></script>`). When automatic registration is turned on, the following will occur:

* The widget will register a 'parent' window if there is one for the current window and it will be named 'parent'. It can be retrieved with `$(window).messenger("getWindow", "parent");`.
* The widget will register a 'top' window if there is one present for the current window that is not the same window as 'parent' and it will be named 'top'. It can be retrieved with `$(window).messenger("getWindow", "top");`.
* The widget will register any iFrame based child windows if there are any present in the current window and they will be named according to load order 'child#' (ex: child1, child2, child3). These can be retrieved with `$(window).messenger("getWindow", "child1");`.

Now with all that said, **IT IS NOT RECOMMENDED** to use automatic registration, because it uses the any origin (&#42;) in order to communicate between the unknown windows. This feature works well for testing, but it is a security risk to allow communication from any origin.
<br />

## Enable Execute
**windowMessenger** gives a window the ability to run methods on another window or execute code directly to another window by way of the [execute()](https://github.com/dbudde/windowMessenger/wiki/Method-Reference#executemethod-args-windowname---returns-widgetreference) method. This is an extremely powerful feature, but it also has the security risk that if the [Trusted Origins](#trusted-origins) are mismanaged, that it makes it easier for scripting attacks to occur.

If you do not need the ability to pass code execution between windows and prefer to just use the [post()](https://github.com/dbudde/windowMessenger/wiki/Method-Reference#postmessage-identifier-windowname---returns-widgetreference) method to pass messages between windows, then it is possible to disable the [execute()](https://github.com/dbudde/windowMessenger/wiki/Method-Reference#executemethod-args-windowname---returns-widgetreference) method.  The following code demonstrates how to disable code execution.

`<script src="windowMessenger.js" data-enableexecute="false"></script>`
<br />

## Trusted Origins
Trusted origins refers to browser windows with an origin that is allowed to send messages to the current window. The **windowMessenger** maintains a list of trusted origins so that when messages are received, it can determine if the message should be allowed to execute code or trigger the _messageReceived_ event. There are three ways to add to the trusted origins list.

1. Trusted origins can be listed directly on the **windowMessenger** script tag. Multiple origins can be listed as a comma separated list. Ex:

`<script src="windowMessenger.js" data-trustedorigins="http://www.cfapplication.com"></script>`

`<script src="windowMessenger.js" data-trustedorigins="cfapplication.com,www.cfapplication.com"></script>`

2. Trusted origins can be added one at a time using the _addTrustedOrigin()_ method. Ex:

`$(window).messenger("addTrustedOrigin", "cfapplication.com")`

3. Trusted origins are automatically added based on the origin submitted with a call to _registerWindow()_. Ex:

`$(window).messenger("registerWindow", "parent", window.parent, "cfapplication.com", true);`
<br />

## Window Security

This is a brief description of items to be aware of with browser window security and how it relates to **windowMessenger**. In order for there to be communication between windows, there must be a Sending window that will send a message and there must be a Receiving window that will receive a message. The security around sending a message should occur in both windows.

#### Sending Window
Security is handled on the sending window by the 'origin' that is sent with the message. Behind the scenes, **windowMessenger** uses the browser window's built in `receivingWindow.postMessage(message, targetOrigin, [transfer])` to send the message. If the origin that is passed with the `postMessage()` call does not match the origin of the Receiving Window, then the browser will not dispatch the message. The origin to be used with a given window is set during the [registerWindow()](https://github.com/dbudde/windowMessenger/wiki/Method-Reference#registerwindowwindowname-win-origin-isdefault---returns-widgetreference) call.

#### Receiving Window
The Receiving Window relies on the [Trusted Origins](#trusted-origins) to determine which messages are allowed through and which are not. The Receiving Window technically does not need the Sending Window to be registered with it using the [registerWindow()](https://github.com/dbudde/windowMessenger/wiki/Method-Reference#registerwindowwindowname-win-origin-isdefault---returns-widgetreference) method, but it does need the Sending Window's origin added to the [Trusted Origins](#trusted-origins). Without the Sending Window's origin being added to the [Trusted Origins](#trusted-origins), the Receiving Window will not process the message.

Good security reference(s):
* [Security-Reviewing Uses of postMessage()](https://gist.github.com/jedp/3005816)