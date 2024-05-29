here we will talk about calling events. first we need our example objects.

`var myobj = {}`

to call an event. use the function `myobj.SDCallEvent("mycalledevent", {message: "hi!"})`. this has two parameters. the first one is the event type. and the second one is the data provided by event. if you have allowNormal enabled for that event listener. you can call it via dispatchEvent with customevent