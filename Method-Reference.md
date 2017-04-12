**windowMessenger** is a jQuery UI based widget and is directly placed on the window object. Calls to the **windowMessenger** widget will look similar to this.

`$(window).messenger("methodName", arg1, arg2);`

The rest of this section provides information on the public method reference for **windowMessenger**.

## Methods

### execute(method, args, windowName)
Executes a method that is present in another window or passes a function to be executed in the other window.

#### Arguments
* **method** - (string or function / required) Either the name of the method to execute on the receiving window or an actual function to execute in the receiving window.
* **args** - (array / required) An array of arguments to pass to the method to be executed.
* **windowName** - (string / optional) The registered name of the window to execute the method at. If not present, the 'default' window is used.

#### Usage
    $(window).messenger("execute", "openDialogOnWindow", [title, message]);
    
    $(window).messenger("execute", function(m) { alert(m); }, [message], "frame02");
<br>

### getWindow(windowName, windowOnly)
Retrieves a registered window by the **windowName**. If the window does not exist, then nothing is returned.

#### Arguments
* **windowName** - (string / required) The registered name of the window to retrieve.
* **windowOnly** - (boolean / optional / default: true) Whether to return the window object only or the internal object wrapper.

#### Usage
    $(window).messenger("getWindow", "adsWindow");
<br>

### isRegistered(windowName)
Returns whether a particular window name has already been used to register a window.

#### Arguments
* **windowName** - (string / required) The window name to test and see if it exists.

#### Usage
    $(window).messenger("isRegistered", "adsWindow");
<br>

### post(message, identifier, windowName)
Posts a message to another window. Messages posted to another window can be intercepted in the other window by hooking into the **window** _messageReceived_ event.

#### Arguments
* **message** - (any / required) 
* **identifier** - (string / required) 
* **windowName** - (string / optional / default: 'default') 

#### Usage
    $(window).messenger("post", );
<br>