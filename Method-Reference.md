**windowMessenger** is a jQuery UI based widget and is directly placed on the window object. Calls to the **windowMessenger** widget will look similar to this.

`$(window).messenger("methodName", arg1, arg2);`

The rest of this section provides information on the public method and events reference for **windowMessenger**.

## Methods

### addTrustedOrigin(origin) - returns widgetReference
Adds an origin to the **windowMessenger** widget as a trusted origin from which messages can be received. Origins are typically both protocol and domain (ex: http://www.domain.com) and require an exact match. This method can also accept just the domain (ex: www.domain.com) and will allow for acceptance of messages regardless of protocol. Partial domain matches do not work (ex: domain.com matching sub.domain.com), but may be a feature in the future. This method is called for each window registered using _registerWindow()_ and adds the origin to the trusted origins. It is recommended not to add "*" to the trusted origins, as this will allow any window message through.

#### Arguments
* **origin** - (string / required) The origin to add to the trusted origins.

#### Usage
    $(window).messenger("addTrustedOrigin", "http://www.domain.com");
    
    $(window).messenger("addTrustedOrigin", "www.domain.com");
<br>

### execute(method, args, windowName) - returns widgetReference
Executes a method that is present in another window or passes a function to be executed in the other window.

#### Arguments
* **method** - (string or function / required) Either the name of the method to execute on the receiving window or an actual function to execute in the receiving window.
* **args** - (array / required) An array of arguments to pass to the method to be executed.
* **windowName** - (string / optional / default: 'default') The registered name of the window to execute the method at. If not present, the 'default' window is used.

#### Usage
    $(window).messenger("execute", "openDialogOnWindow", [title, message]);
    
    $(window).messenger("execute", function(m) { alert(m); }, [message], "frame02");
<br>

### getTrustedOrigins() - returns array
Returns an array of the currently registered trusted origins.

#### Usage
    var trustedOrigins = $(window).messenger("getTrustedOrigins");
<br>

### getWindow(windowName, windowOnly) - returns window/windowWrapper
Retrieves a registered window by the **windowName**. If the window does not exist, then nothing is returned.

#### Arguments
* **windowName** - (string / required) The registered name of the window to retrieve.
* **windowOnly** - (boolean / optional / default: true) Whether to return the window object only or the internal object wrapper.

#### Usage
    $(window).messenger("getWindow", "adsWindow");
<br>

### isRegistered(windowName) - returns boolean
Returns whether a particular window name has already been used to register a window.

#### Arguments
* **windowName** - (string / required) The window name to test and see if it exists.

#### Usage
    $(window).messenger("isRegistered", "adsWindow");
<br>

### post(message, identifier, windowName) - returns widgetReference
Posts a message to another window. Messages posted to another window can be intercepted in the other window by hooking into the **window** _messageReceived_ event.

#### Arguments
* **message** - (any / required) - Any object (string, boolean, date, number, array, object) that the browser _postMessage_ method allows to be sent. Complex objects that cannot be divorced from the owning window (such as the **window** object itself) cannot be passed through to another window.
* **identifier** - (string / optional / default: '') - An optional identifier to pass with the posted message to help the event handler on the receiving window identify the post.
* **windowName** - (string / optional / default: 'default') - The name of the registered window to post the message to. If not supplied, the 'default' window will be used.

#### Usage
    $(window).messenger("post", "Greetings!");
    
    $(window).messenger("post", 12, "refresh");
    
    $(window).messenger("post", {id: 12, name: "John Doe"}, "customer");
    
    $(window).messenger("post", 2, "refreshAd", "adsWindow");
<br>

### registerWindow(windowName, win, origin, isDefault) - returns widgetReference
Registers a window for use with the **windowMessenger** widget. If the window name was previously used, then the new window will not be registered.

#### Arguments
* **windowName** - (string / required) - The name to use to reference the registered window.
* **win** - (window object / required) - A reference to the window object to be registered.
* **origin** - (string / optional / default: '&#42;') - The origin of the window to be communicated with. It is highly recommended for security purposes to use the window's actual origin rather than '&#42;' for any.
* **isDefault** - (boolean / optional / default: false) - Whether the window should be considered the default window when using methods like _execute()_ and _post()_. The first registered window always gets set to be the default until a new default window is registered.

#### Usage
    $(window).messenger("parent", window.parent, "http://www.cfapplication.com", false);
    
    $(window).messenger("sibling", $("adsWindow")[0].contentWindow, "http://www.cfapplication.com", true);
<br>

## Events

### messageReceived
The _messageReceived_ event is fired when the _post()_ method is called and a message is received from another window that is listed in the trusted origins. A function handler passed to _messageReceived_ can expect three arguments.

* **event** - The event itself.
* **message** - Whatever object was passed as the message when _post()_ was called.
* **id** - An optional ID that can be passed to identify the message being sent.

#### Usage
    $(window).on(
        "messageReceived",
        function(ev, message, id)
        {
            if (id === "debug")
            {
                console.log(message);
            }
            else
            {
                alert(message);
            }
        }
    );
<br>