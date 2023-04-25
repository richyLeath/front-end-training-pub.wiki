## Redux with React

Need to install following libraries: _npm install redux react-redux_

The react-redux is required to allow the redux to work with react correctly.

## What is redux

It provides a way of storing state at a global level. Its an alternative to using context, requiring less wrapping using providers and is designed for more extensive use than context.

## How does it work

First create a store.
Then create reducers, this is a function that will be used to modify the state in the store.
To know about the state in the store, need to subscribe to the store for that state.
To actually modify the state in the store, send an action that will be read by the reducer to do the update.

## Simple example using createStore (now deprecated)

### Creating the reducer and the store
First need to create the reducer. This can accept different action types and update the state accordingly.
For the parameters **state ** is the previous state of the state, action is the action being invoked. 
This reducer has been setup so it knows the action will have a type property, which will indicate the type of action.
The state will be an object with a counter property.

Once the reducer is defined, the createStore function can be called to create the store with this reducer.

```
import {createStore} from 'redux';

const counterReducer = (state = {counter: 0}, action) => {

  if (action.type === 'increment') {
    return {counter: state.counter + 1};
  }

  if (action.type === 'decrement') {
    return {counter: state.counter - 1};
  }

  return state;
};

const store = createStore(counterReducer);

export default store;
``` 

### Providing access to the store

The store can be accessed by using the <Provider> made available from 'react-redux': 

`import { Provider } from 'react-redux';`

Need to import the store so it knows which store we are using e.g. if I created my store in store/index.js

`import store from '.store/index';`

Then use the Provider to wrap the highest level component you want the store to be available at, showing which store this provides for

```
root.render(
  <Provider store={store}>
    <App />
  </Provider>);
```

## Using Redux Data in React Components

Where you need to use the state kept in the store, you can use the useSelector hook. This accepts a function which takes the state as a parameter and will return a part of the entire redux state (the part you care about for this component). If that part of the state changes, the code containing the useSelector hood will be revaluated so you are always using the most currect state.

```
import { useSelector } from 'react-redux';
import classes from './Counter.module.css';

const Counter = () => {

  const counter = useSelector(state => state.counter);
  const toggleCounterHandler = () => {};

  return (
    <main className={classes.counter}>
      <h1>Redux Counter</h1>
      <div className={classes.value}>{counter}</div>
      <button onClick={toggleCounterHandler}>Toggle Counter</button>
    </main>
  );
};

export default Counter;
```

## Dispatching Actions From Inside Components

Within the component, we can use the useDispatch hook to provide us with a dispatch function for updating the store. We then call that dispatch method, ensuring we identify (in this case by setting the type='increment') what code should be invoked in the resolver.

```
const dispatch = useDispatch();

 const incrementHandler = () => {
    dispatch({type: 'increment'});
  }

 <button onClick={incrementHandler} className={classes.counter_button}>Increment</button>

```

## Adding payloads to actions

We often want to pass data to the resolver to use with updating the state. This is just done by adding another property to the action.

```
const counterReducer = (state = {counter: 0}, action) => {

  if (action.type === 'increase') {
    return {counter: state.counter + action.amount};
  }
```

```
const increaseHandler = () => {
    dispatch({type: 'increase',
              amount: 5});
  }

<button onClick={increaseHandler} className={classes.counter_button}>Increase by 5</button>
```

## Adding additional state

The redux store can hold multiple bits of state, which can then be accessed in the same way.

In the store, you setup the reducer to have and use the new state. Note: the existing state handling needs to also handle the additional state.

```
const initialState = {counter: 0,
                      showCounter: true};

const counterReducer = (state = initialState, action) => {

  if (action.type === 'toggle') {
    return {counter: state.counter,
            showCounter: !state.showCounter};
  }

  if (action.type === 'increase') {
    return {counter: state.counter + action.amount,
           showCounter: state.showCounter};
  }

```

The showCounter state can then be accessed and used by using the useSelector hook
```
const show = useSelector(state => state.showCounter);


{show && <div className={classes.value}>{counter}</div>}
```

## How to work with Redux correctly.

IMPORTANT: Always must create a new object to be returned from the reducer, never update the state that is provided. Otherwise potential errors will occur.

## Redux Toolkit

Provides functionality that helps with using redux.

npm install @reduxjs/toolkit 

## Creating a slice

A slice is a part of the state. You would put related parts of the state together in a slice and have different parts of state in separate slices. You do this by using the toolkit function createSlice.
This takes a name for the slice, the initial state and the reducers. 
The reducers are named functions: The make use of internal code which allows you to make calls which appear to update the provided existing state directly. The internal code will then insure that actual copies of the state are made but from a user perspective, it allows you to manipulate the provided state object.

```
import {createSlice} from '@reduxjs/toolkit'

const initialState = {counter: 0,
                      showCounter: true};

const counterSlice = createSlice ({
  name: 'counter',
  initialState: initialState,
  reducers: {
    increment(state) {
      state.counter++;
    },
    decrement(state) {
      state.counter--;
    },
    increase(state, action) {
      state.counter += action.payload;
    },
    toggle(state) {
      state.showCounter = !state.showCounter;
    }
  }

}
) ;                     
```

## Using the slice

To add the slice to the store, we use the configureStore (rather than the createStore) function to add reducers to the store.

To add a single reducer:

```
const store = configureStore({
  reducer: counterSlice.reducer
});
```

To add multiple reducers i.e. reducers from multiple stores, can add an object where the different reducers are passed alongside any property names. Behind the scenes, the reducers will be merged in to a single reducer.

```
const store = configureStore({
                reducer: {counter: counterSlice.reducer,
                          other: otherSlice.reducer}
                });
```

## Actions in redux toolkit

When using the toolkit, you don't need to create the actions (with the type property needed to indentify which reducer method to call) yourself, reduce toolkit automatically provides these and does the type setting behind the scenes. You can then export these actions for use

`export const counterActions = counterSlice.actions;`

To then use the actions, we import the counterActions and call methods on them, named the same as the reducers, which will return an action object which can be used in the dispatch method.

```
const toggleCounterHandler = () => {
    dispatch(counterActions.toggle());
  };
```

If you have data to pass in the action to the reducer, you just pass this as an argument to the function. Behind the scenes, this will be added to the action object as a property named payload. Therefore the reducer itself should refer to data it uses via the payload property.

```
const increaseHandler = () => {
    dispatch(counterActions.increase(5));
  }
```

## Working with multiple slices

To work with multiple slices, you just need to pass an object as the reducer property when you configure the store. Each of the slices should have a named key to the slice reducer.

```
const store = configureStore({
  reducer: {counter: counterSlice.reducer,
            authentication: authenticationSlice.reducer 
  }
}
);
``` 

You just use this named key when you want to access the state.

`const loggedIn = useSelector(state => state.authentication.isAuthenticated);`

# Side effects and async code

Side effects and async code can't be written inside reducers (Its not allowed). There are a couple of methods to get around this.

## Using useEffect
The reducer can be left as before to do all the logic required of updating the state. Then a useEffect hook reacts to the change in this state and does the side effect/async code with the state.

```
const cart = useSelector((state) => state.cart);

  useEffect(() => {
    fetch(
      'https://react-http-training-bdb29-default-rtdb.europe-west1.firebasedatabase.app/cart.json',   
      {
        method: 'PUT',
        body: JSON.stringify(cart),
      }
    );
  }, [cart]);
```

## Thunks

what is a thunk?

A function that delays an action until later

For action creators, a thunk is an action creator function that does NOT return the action itself but returns another function which eventually returns the action.

Redux toolkit accepts two types of argument to its dispatch function, functions that return action objects or functions that return other functions. If its the functions that return functions, redux will recognise this and call this function with the dispatch function as an argument to it.

Where we create the cart slice:

```

// export the function that will return a function
export const sendCartData = (cart) => {

  // the function to be returned, accepts the dispatch and is async
  return async (dispatch) => {

    // uses the dispatch function supplied to it
    dispatch(
      uiActions.showNotification({
        status: 'pending',
        title: 'Sending...',
        message: 'Sending cart data!',
      })
    );
    
    // contains another async function for doing the actual http request
    const sendRequest = async () => {
      const response = await fetch(
        'https://react-http-training-bdb29-default-rtdb.europe-west1.firebasedatabase.app/cart.json',
        {
          method: 'PUT',
          body: JSON.stringify(cart),
        }
      );

      if (!response.ok) {
        throw new Error('Sending cart data failed');
      }
    };

    // can then call the http request function
    try {
      await sendRequest();

      dispatch(
        uiActions.showNotification({
          status: 'success',
          title: 'Success...',
          message: 'Sent cart data successfully!',
        })
      );
    } catch (error) {
      dispatch(
        uiActions.showNotification({
          status: 'error',
          title: 'Error...',
          message: 'Sending cart data failed!',
        })
      );
    }   
  };
};
```

Can call the function in the dispatch method, redux will do the calling of the returned function. This is done in the useEffect so we still react to the changes in the state of the cart.

```
 useEffect(() => {

    if (isInitialised === false)
    {
      isInitialised = true;
      return;
    }

    dispatch(sendCartData(cart));   

  }, [cart, dispatch]);
```

## Redux Devtools

This is a chrome extension (recommended) or standalone app that can be downloaded and used for debugging redux. It shows how state has changed in the redux, allowing you to view each state change.
