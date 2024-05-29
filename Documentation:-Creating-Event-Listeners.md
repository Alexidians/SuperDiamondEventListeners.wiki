To create an event listener. you have to use the function.

lets create our example objects:
`var myelem = document.createElement("button")` and `var myobj = {}`

to add an event listener. you can use this:
`myobj.SDAddEventListener("Event1", "mycalledevent", function(data, event) { console.log("My Called Event was triggered. With data: ", data, " Event: "event); }, false);`
you can see that there are four parameters. the first one is the name of the event. your event will be stored via name. so it can be removed later. the second parameter is the event. this event listener will be triggered if the event is triggered. the third parameter is the function. that function will be called when the event is triggered. and the last and fourth parameter is whether to allow normal events. this is set to false as json objects dont have normal event listeners. thats why we created the example element object.

`myelem.SDAddEventListener("OnClick", "click", function(data, event) { console.log("Click event was triggered. With data: ", data, " Event: "event); }, true);`. here the data provided will be the event object. instead of event data. and the event text provided. will be the type of the event. here allownormal is true. now when the element is clicked. that function will be called. make sure that the object really supports normal event listeners when enabling allow normal. as it will attempt to initalize that allownormal event type. and if the object dosent support normal event listeners. an error will accour.