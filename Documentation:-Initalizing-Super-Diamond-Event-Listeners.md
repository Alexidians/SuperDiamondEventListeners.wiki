so before we use it. we have to initalize it for the object. there are two ways to do it. one of them only works with the `this` object.

first. lets make the example objects:
`var myobj = {}` and `var myobj2 = {}`

1.the first way is asking to update the object and overwriting it:
`myobj = InitalizeSDEventListeners(myobj)`
this wont work with the `this` object. as we cant overwrite it. the second way will work with the `this` object.

2.Call on the object and make the function directly modify the object.
`ThisInitalizeSDEventListeners.call(myobj2);`