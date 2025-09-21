# React Higher Order Component (HOC)

## What is a Higher Order Component?

A Higher Order Component (HOC) is a pattern in React for reusing component logic. It's a function that takes a component and returns a new component with enhanced functionality.

```javascript
const EnhancedComponent = higherOrderComponent(WrappedComponent);
```

## Key Characteristics

- **Function**: HOCs are functions, not components
- **Pure**: They don't modify the input component, they compose it
- **Reusable**: They can be applied to multiple components

## Basic HOC Example

```javascript
// withLoading HOC
function withLoading(WrappedComponent) {
  return function WithLoadingComponent(props) {
    if (props.isLoading) {
      return <div>Loading...</div>;
    }
    return <WrappedComponent {...props} />;
  };
}

// Usage
const UserList = ({ users }) => (
  <ul>
    {users.map(user => <li key={user.id}>{user.name}</li>)}
  </ul>
);

const UserListWithLoading = withLoading(UserList);

// In parent component
<UserListWithLoading users={users} isLoading={loading} />
```

## Authentication HOC Example

```javascript
function withAuth(WrappedComponent) {
  return function WithAuthComponent(props) {
    const { user } = useContext(AuthContext);
    
    if (!user) {
      return <Navigate to="/login" />;
    }
    
    return <WrappedComponent {...props} user={user} />;
  };
}

// Usage
const Dashboard = withAuth(({ user }) => (
  <div>Welcome, {user.name}!</div>
));
```

## HOC with Additional Props

```javascript
function withCounter(WrappedComponent, initialCount = 0) {
  return function WithCounterComponent(props) {
    const [count, setCount] = useState(initialCount);
    
    const increment = () => setCount(count + 1);
    const decrement = () => setCount(count - 1);
    
    return (
      <WrappedComponent
        {...props}
        count={count}
        increment={increment}
        decrement={decrement}
      />
    );
  };
}

// Usage
const Counter = ({ count, increment, decrement }) => (
  <div>
    <button onClick={decrement}>-</button>
    <span>{count}</span>
    <button onClick={increment}>+</button>
  </div>
);

const EnhancedCounter = withCounter(Counter, 10);
```

## Best Practices

### 1. Don't Mutate the Original Component
```javascript
// ❌ Don't do this
function logProps(WrappedComponent) {
  WrappedComponent.prototype.componentDidUpdate = function(prevProps) {
    console.log('Current props: ', this.props);
    console.log('Previous props: ', prevProps);
  };
  return WrappedComponent;
}

// ✅ Do this instead
function logProps(WrappedComponent) {
  return function LogPropsComponent(props) {
    useEffect(() => {
      console.log('Props: ', props);
    });
    return <WrappedComponent {...props} />;
  };
}
```

### 2. Pass Through Unrelated Props
```javascript
function withSubscription(WrappedComponent, selectData) {
  return function WithSubscriptionComponent(props) {
    const [data, setData] = useState(null);
    
    // ... subscription logic
    
    // Pass through all props
    return <WrappedComponent data={data} {...props} />;
  };
}
```

### 3. Maximize Composability
```javascript
// Instead of this
const CommentListWithSubscription = withSubscription(
  CommentList,
  (DataSource) => DataSource.getComments()
);

// Use this approach for better composability
const enhance = compose(
  withRouter,
  withAuth,
  withLoading,
  connect(mapStateToProps)
);

const EnhancedComponent = enhance(MyComponent);
```

## HOC vs Hooks

While HOCs are still valid, React Hooks often provide a cleaner solution:

```javascript
// HOC approach
const withWindowWidth = (Component) => {
  return (props) => {
    const [width, setWidth] = useState(window.innerWidth);
    
    useEffect(() => {
      const handleResize = () => setWidth(window.innerWidth);
      window.addEventListener('resize', handleResize);
      return () => window.removeEventListener('resize', handleResize);
    }, []);
    
    return <Component {...props} windowWidth={width} />;
  };
};

// Custom Hook approach (preferred)
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  
  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return width;
}

// Usage with hook is cleaner
function MyComponent() {
  const windowWidth = useWindowWidth();
  return <div>Window width: {windowWidth}</div>;
}
```

## Common Pitfalls

### 1. Refs Not Being Forwarded
```javascript
// Problem: ref won't work
const EnhancedComponent = withLoading(MyComponent);

// Solution: Use forwardRef
function withLoading(WrappedComponent) {
  const WithLoadingComponent = forwardRef((props, ref) => {
    if (props.isLoading) {
      return <div>Loading...</div>;
    }
    return <WrappedComponent {...props} ref={ref} />;
  });
  
  WithLoadingComponent.displayName = `withLoading(${WrappedComponent.displayName || WrappedComponent.name})`;
  
  return WithLoadingComponent;
}
```

### 2. Static Methods Not Being Copied
```javascript
import hoistNonReactStatics from 'hoist-non-react-statics';

function withLoading(WrappedComponent) {
  const WithLoadingComponent = (props) => {
    // ... component logic
  };
  
  // Copy static methods
  hoistNonReactStatics(WithLoadingComponent, WrappedComponent);
  
  return WithLoadingComponent;
}
```

## When to Use HOCs

- **Cross-cutting concerns**: Authentication, authorization, logging
- **Code reuse**: When multiple components need the same logic
- **Third-party integration**: Wrapping components with external libraries
- **Legacy codebases**: When hooks aren't available or practical

## Summary

Higher Order Components are a powerful pattern for sharing logic between React components. While modern React development often favors hooks for most use cases, HOCs remain valuable for certain scenarios, especially when dealing with component composition and third-party library integration.
