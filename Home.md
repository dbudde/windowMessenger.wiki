**windowMessenger** is a script that allows communication between two windows. To see how this is possible, lets start with some quick and easy example code. For this example, it is assumed that there is a parent window and a child iFrame window. First you will need to include the **windowMessenger** script into your two windows like this.

`<script src="windowMessenger.js" data-autoregister="true"></script>`

Next, you will need to send a message from the parent window to the child iFrame window where it will be intercepted and handled. Code in the parent window could look something like this.

`$(window).messenger("post", "How are you today?");`

The code on the child iFrame may look something like this.

`$(window).on("messageReceived", function(ev, message, id) { alert(message); });`

You can see an extended example if you download the code base examples directory. You can also see the <a href="http://cfapplication.com/projects/windowMessenger/index.html" target="_blank">cross domain example</a> in action by clicking on the link.

## Automatic Registration
Automatic registration is the process by which the **windowMessage** widget attempts to locate the parent or child windows of the current window. Automatic registration can be turned on by adding a data attribute to the **windowMessenger** script tag like this (`<script src="windowMessenger.js" data-autoregister="true"></script>`). When automatic registration is turned on, the following will occur:

* The widget will register a 'parent' window if there is one for the current window and it will be named 'parent'. It can be retrieved with `$(window).messenger("getWindow", "parent");`.
* The widget will register a 'top' window if there is one present for the current window that is not the same window as 'parent' and it will be named 'top'. It can be retrieved with `$(window).messenger("getWindow", "top");`.
* The widget will register any iFrame based child windows if there are any present in the current window and they will be named according to load order 'child#' (ex: child1, child2, child3). These can be retrieved with `$(window).messenger("getWindow", "child1");`.