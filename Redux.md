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

