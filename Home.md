As the README file says, **windowMessenger** is a script that allows communication between two windows. Now lets show how that is possible. For this example, it is assumed that there is a parent window and a child iFrame window. First you will need to include the **windowMessenger** script into your two windows like this.

`<script src="windowMessenger.js" data-autoregister="true"></script>`

Next you will need to send a message from the parent window and have the child iFrame window intercept and do something with the message.


