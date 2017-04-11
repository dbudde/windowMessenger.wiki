**windowMessenger** is a script that allows communication between two windows. To see how this is possible, lets start with some quick and easy example code. For this example, it is assumed that there is a parent window and a child iFrame window. First you will need to include the **windowMessenger** script into your two windows like this.

`<script src="windowMessenger.js" data-autoregister="true"></script>`

Next, you will need to send a message from the parent window to the child iFrame window where it will be intercepted and handled. Code in the parent window could look something like this.

`$(window).messenger("post", "How are you today?");`

The code on the child iFrame may look something like this.

`$(window).on("messageReceived", function(ev, message, id) { alert(message); });`

You can see an extended example if you download the code base examples directory. You can also see the <a href="http://cfapplication.com/projects/windowMessenger/index.html" target="_blank">cross domain example</a> in action by clicking on the link.

## Automatic Registration
