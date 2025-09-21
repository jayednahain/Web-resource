### 1. Higher-Order Functions

A higher-order function is a function that takes another function as an argument or returns a function.

**Example:**
```js
function higherOrder(fn) {
  return function(...args) {
    return fn(...args);
  };
}

const sayHello = () => "Hello!";
const wrapped = higherOrder(sayHello);
console.log(wrapped()); // "Hello!"
```
`createAsyncThunk` is a higher-order function because it takes your async function and returns a thunk function.

---

### 2. Function Composition

Function composition means combining two or more functions to produce a new function.

**Example:**
```js
const add = x => x + 2;
const multiply = x => x * 3;

const compose = (f, g) => x => f(g(x));
const addThenMultiply = compose(multiply, add);

console.log(addThenMultiply(4)); // (4 + 2) * 3 = 18
```
`createAsyncThunk` composes your async function with Redux's dispatch logic.

---

### 3. Promises & Async/Await

Async functions return promises, which can be pending, fulfilled, or rejected.

**Example:**
```js
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    return await response.json();
  } catch (error) {
    throw error;
  }
}
```
`createAsyncThunk` automatically handles these promise states and dispatches the corresponding actions.

---

### 4. Action Creator Pattern

An action creator is a function that returns an action object.

**Example:**
```js
const addTodo = text => ({
  type: 'ADD_TODO',
  payload: text
});
```
`createAsyncThunk` returns a thunk action creator that you can dispatch.

---


## JavaScript Principles Used

### 1. **Object Destructuring**
```js
// Input object destructuring
const { name, initialState, reducers } = configObject;

// Output destructuring
const { increment, decrement } = counterSlice.actions;
```

### 2. **Higher-Order Functions**
```js
// createSlice takes a config and returns an object with enhanced functionality
const slice = createSlice(config);
```

### 3. **Factory Pattern**
```js
// Creates and returns objects (actions, reducers) based on configuration
function createSlice(config) {
  return {
    actions: generatedActions,
    reducer: generatedReducer,
    // ... other properties
  };
}
```

### 4. **Proxy Pattern (via Immer)**
```js
// Immer creates a proxy that tracks changes
state.tags.push(newTag); // Looks mutable but creates immutable update
```

### 5. **Builder Pattern**
```js
extraReducers: (builder) => {
  builder
    .addCase(action1, reducer1)
    .addCase(action2, reducer2); // Chaining methods
}
```

---
