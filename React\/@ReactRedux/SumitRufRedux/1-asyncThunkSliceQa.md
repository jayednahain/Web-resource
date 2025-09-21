# Redux Toolkit: `createAsyncThunk` Guide

## What is `createAsyncThunk`?

- `createAsyncThunk` is a **utility function** from Redux Toolkit for handling asynchronous operations (like API calls) in Redux.
- It automatically generates three action types for you:
  - `pending`
  - `fulfilled`
  - `rejected`

---

## How Does It Work?

### Syntax

```js
createAsyncThunk(
  "actionType",     // String: Action type prefix
  asyncFunction     // Function: The async operation
)
```

### Parameters

1. **Action Type String**
   - Example: `"videos/fetchVideos"`
   - This creates:
     - `"videos/fetchVideos/pending"`
     - `"videos/fetchVideos/fulfilled"`
     - `"videos/fetchVideos/rejected"`

2. **Async Function (Payload Creator)**
   - Example:
     ```js
     async () => {
       const response = await getVideos();
       return response.data;
     }
     ```

---

## Can You Define the Function Separately?

Yes! You can define the async function outside and pass it in:

```js
const testFun = async () => {
  const response = await getVideos();
  return response.data;
};

const fetchVideosThunk = createAsyncThunk(
  "videos/fetchVideos",
  testFun
);
```

You can also use a named function:

```js
async function fetchVideosAsync() {
  const response = await getVideos();
  return response.data;
}

const fetchVideosThunk = createAsyncThunk(
  "videos/fetchVideos",
  fetchVideosAsync
);
```

---

## JavaScript Principles Used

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

## Purpose & Benefits

### Main Purpose

- Handle async operations in Redux **without writing lots of boilerplate code**.

### Without `createAsyncThunk` (Old Way)

You'd need to manually create 3 action types and 3 action creators, plus a thunk function:

```js
//action name
const FETCH_VIDEOS_PENDING = 'FETCH_VIDEOS_PENDING';
const FETCH_VIDEOS_FULFILLED = 'FETCH_VIDEOS_FULFILLED';
const FETCH_VIDEOS_REJECTED = 'FETCH_VIDEOS_REJECTED';

const fetchVideosPending = () => ({ 
    type: FETCH_VIDEOS_PENDING 
});
const fetchVideosFulfilled = (data) => ({ 
    type: FETCH_VIDEOS_FULFILLED, 
    payload: data 
});

const fetchVideosRejected = (error) => ({ 
    type: FETCH_VIDEOS_REJECTED, 
    payload: error 
 });

const fetchVideos = () => async (dispatch) => {
  dispatch(fetchVideosPending());
  try {
    const response = await getVideos();
    dispatch(fetchVideosFulfilled(response.data));
  } catch (error) {
    dispatch(fetchVideosRejected(error.message));
  }
};
```

### With `createAsyncThunk` (New Way)

```js
const fetchVideosThunk = createAsyncThunk(
  "videos/fetchVideos",
  async () => {
    const response = await getVideos();
    return response.data;
  }
);
// That's it! All 3 actions are automatically created.
```

---

## Real-World Example

```js
const fetchUserProfile = createAsyncThunk(
  "user/fetchProfile",
  async (userId) => {
    const response = await fetch(`/api/users/${userId}`);
    if (!response.ok) {
      throw new Error('Failed to fetch user');
    }
    return response.json();
  }
);

// In your slice:
const userSlice = createSlice({
  name: "user",
  initialState: {
    profile: null,
    isLoading: false,
    error: null
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUserProfile.pending, (state) => {
        state.isLoading = true;
        state.error = null;
      })
      .addCase(fetchUserProfile.fulfilled, (state, action) => {
        state.isLoading = false;
        state.profile = action.payload;
      })
      .addCase(fetchUserProfile.rejected, (state, action) => {
        state.isLoading = false;
        state.error = action.error.message;
      });
  }
});

// Dispatch in your component:
dispatch(fetchUserProfile(123)); // Calls the API with userId 123
```

---

## Key Benefits Summary

1. **Less Boilerplate** – 1 function instead of 3+ action creators
2. **Automatic States** – Handles pending/fulfilled/rejected automatically
3. **Error Handling** – Built-in error catching
4. **Type Safety** – Better TypeScript support
5. **Cleaner Code** – More readable and maintainable

---

## Example from Your Project

```js
// src/features/vedio/vedioSlice.jsx
import { createAsyncThunk } from "@reduxjs/toolkit";
import { getVideos } from "../../service/apiRequestFunctions";

const fetchVideosThunk = createAsyncThunk('videos/fetchVideos', async () => {
  const videos = await getVideos();
  return videos;
});
```

---

**In summary:**  
`createAsyncThunk` is a smart Redux Toolkit helper that watches your async function and automatically tells Redux about its progress, making your code cleaner and easier to maintain!