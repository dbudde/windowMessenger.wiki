As the README file says, **windowMessenger** is a script that allows communication between two windows. Now lets show how that is possible. For this example, it is assumed that there is a parent window and a child iFrame window. First you will need to include the **windowMessenger** script into your two windows like this.

`<script src="windowMessenger.js" data-autoregister="true"></script>`

Next, you will need to send a message from the parent window to the child iFrame window where it will be intercepted and handled. Code in the parent window could look something like this.

`$(window).messenger("post", "How are you today?");`

The code on the child iFrame may look something like this.

`$(window).on("messageReceived", function(ev, message, id) { alert(message); });`

