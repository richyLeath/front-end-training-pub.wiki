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

```
import {createStore} from 'redux';

const counterReducer = (state = 0, action) => {

  if (action.type === 'increment') {
    return {counter: state + 1};
  }

  if (action.type === 'decrement') {
    return {counter: state - 1};
  }

  return state;
};

const store = createStore(counterReducer);

export default store;
``` 