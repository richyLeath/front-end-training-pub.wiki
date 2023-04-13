## Understanding Synchronous code execution

Javascript is single threaded, e.g. runs synchronously so A, then B, then C
 
## Understanding ASynchronous code execution

The browser can run multi threaded so javascript can hand off work for the browser to do while continuing with the execution of its code.
Can use callbacks to get inform when the handed off work is completed. For example, when we add an eventListener to a button, we hand off the monitoring of the click to the browser and this will be called by the browser once it is clicked, the javascript can continue with its work waiting for this.

## Blocking code and the Event loop

Javascript processes code in the event loop (part of the host browser), synchronously running through the different code statements. If a callback is invoked by the browser while the javascript is still processing a code statement, it will put the callback on the message queue. 

Then when the javascript has finished its current code its processing, the event loop will then get the callback from the message queue and execute that by putting code in to the call stack.

Example: In the code below, when you click the button, the trackUserHandler callback will be added to the message queue until the result has been calculated and printed to the console, then it will be called and 'Clicked' will be printed.

```
function trackUserHandler() {
  console.log('Clicked!);
}

button.addEventListener('click', trackUserHandler);

let result = 0;

for (let i=0; i < 10000000000; i++)
{
  result += i;
}
console.log(result);
```

## Sync + Async code - The execution order

In the code below, the console log of 'Getting Position' will always be executed before the console of the returned position, however fast that occurs because the console log of 'Getting Position' is added to the call stack and will need to be cleared before the returned callback code can be added to the callstack.

```
function trackUserHandler() {
  navigator.geolocation.getCurrentPosition(
    posData => { console.log(posData) },
    errorData = {console.log(errorData) } );

  console.log('Getting Position...);
}

button.addEventListener('click', trackUserHandler);

console.log(result);
```

## Multiple callbacks 

Can have async callbacks nested inside other async callbacks. The setTimeout will called after the getCurrentPosition callback returns, then after 2 seconds the timeout callback will be envoked. 

```
function trackUserHandler() {
  navigator.geolocation.getCurrentPosition(
    posData => { 
      setTimeout(() => {console.log(posData)}, 2000),
    errorData = {console.log(errorData) } );

  console.log('Getting Position...);
}

button.addEventListener('click', trackUserHandler);

console.log(result);
```

## Intro to promises

Promises allow us to avoid callback hell where we have multiple nested callbacks.

Below, we setup 2 functions that each wrap async calls e.g. getCurrentPosition and setTimer, in a Promise, returning the Promise. The promises can then be called and chained (using then) by calling these.

Note: the **resolve **function passed in to every promise callback will accept any type and wherever we listen to the promise using **then**, we will get the date passed in to resolve. 

In the example for the call to getCurrentPosition, the success data (lat/lon) returned from the navigator will be passed on to the resolve, and hence available in the then section(we have now called it posData)

This **then** returns the call to setTimer(), which itself returns a promise so we can add another **.then** after to react to when the timer callback has returned. This is promise chaining.

```
const getPosition = (opts) => {

  const promise = new Promise((resolve, reject) => {
    navigator.geolocation.getCurrentPosition(success => {
    resolve(success);
    },
    error => {

    }, opts);
  });

  return promise;
}

const setTimer = duration => {
  const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Done!');
    }, duration);
  });
  return promise;
};


function trackUserHandler() {
  
  let positionData;

  getPosition()
  .then(posData => {
    positionData = posData;
    return setTimer(2000);
  })
  .then(data => {
     console.log(data, positionData); });

  console.log('Getting position...');
}

button.addEventListener('click', trackUserHandler);
```

### Handling errors

There can be conditions when there are errors or rejections, we can catch these conditions. Can either do this by adding a second argument to the then
or by adding a **.catch** to the Promise

Adding Second argument

```
getPosition()
  .then(posData => {
    positionData = posData;
    return setTimer(2000);
  },
  err => {
    console.log(err);
  }
)
```

Adding the .catch(). 
Note: the positioning of the .catch block matters. If you had 2 .then blocks, separated with a .catch block and an error occured in the first one, the catch block would handle this error before the second then block was executed. If the catch block was at the end of the 2 then blocks and we had an error in the first block, execution would jump straight to the catch, skipping the second then block.

```
getPosition()
  .then(posData => {
    positionData = posData;
    return setTimer(2000);
  })
  .catch(err => {
    console.log(err);
  })
.then(data => {
     console.log(data, positionData); 
  });
)
```

You can also add a finally block at the end if you want, this will always be executed, even after an error.

## Async/Await

A modern way of using promises is to use Async/Await which can only be used in functions (or anonymous functions).

This is done by adding the work async before the function 
e.g 

`async function trackUserHandler()`

This invisibly changes the internals of the function, making it return a Promise (implicitly, you don't return one yourself) and wrapping the entire code in the function in a Promise (again, implicitly).

Inside this function (and implicitly the Promise) you can add the keyword await to any other Promise. This will wait on the Promise to finish, returning any data. You then just do any other code execution after this.

```
async function trackUserHandler() {
  
  const posData = await getPosition();
  const timerData = await setTimer(2000);
   
  console.log(timerData , posData ); 
)
```

It should be noted that although the await causes a waiting within the function before it goes on to the next statement, when the first await is envoked, the execution will return out of the function to the calling code. Example, for the following code, the following output will occur

```
async function trackUserHandler() {

  console.log("In trackUserHandler");
  let positionData;
  let posData;
  let timerData;
  try {

    console.log("Calling getPosition");
    posData = await getPosition();
    console.log("Calling setTimer");
    timerData = await setTimer(2000);
  } catch (error) {
    console.log(error);
  }

  console.log("Showing timer and position data");
  console.log(timerData, posData);
}

console.log('Before Track function');
trackUserHandler();
console.log('After Track function');
```

* Before Track function // Called before the function
* In trackUserHandler // in the function
* Calling getPosition // in the function
* After Track function // After exiting the function, in the main flow
* Calling setTimer // back in the function after the getPosition returns
* Showing timer and position data // after the setTimer returns
* Done! GeolocationPosition {coords: GeolocationCoordinates, timestamp: 1681405294707}

For error handling, can just use standard try catch block

## Promise Race

If you want 2 promises to be called at the same time but only wait on the one that resolves first, can use Promise.race(). 
Note: The second promise isn't cancelled, its just ignored.

```
Promise.race([getPosition(), setTimer(1000)]).then(data => {
  // will console log the result of whichever of the 2 promises returns first
  console.log(data);
});
```

## Promise All
This can be used to call a number of promises and get back the data from all of them in an array when all the promises have finished.
Note: if there is an error in one of the promises, it will return with the error and won't wait on any unresolved promises.

```
Promise.all([getPosition(), setTimer(1000)]).then(promiseData => {
  // will console log the result of both the 2 promises e.g.  [Position, "Done!"]  
  console.log(promiseData);
});
```

## Promise allSettled

This is similar to Promise.all but waits until all the promises have resolved, even if one errors and then returns an array of objects that include the data and a report (e.g. showing if there was an error).

 




