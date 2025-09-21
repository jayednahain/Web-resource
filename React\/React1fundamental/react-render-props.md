# React Render Props

## What are Render Props?

A render prop is a technique for sharing code between React components using a prop whose value is a function. A component with a render prop takes a function that returns a React element and calls it instead of implementing its own render logic.

```javascript
<DataProvider render={data => (
  <h1>Hello {data.target}</h1>
)}/>
```

## Basic Render Props Example

```javascript
function Mouse({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  const handleMouseMove = (event) => {
    setPosition({
      x: event.clientX,
      y: event.clientY
    });
  };
  
  useEffect(() => {
    document.addEventListener('mousemove', handleMouseMove);
    return () => {
      document.removeEventListener('mousemove', handleMouseMove);
    };
  }, []);
  
  return render(position);
}

// Usage
function App() {
  return (
    <div>
      <h1>Move the mouse around!</h1>
      <Mouse render={({ x, y }) => (
        <p>The mouse position is ({x}, {y})</p>
      )}/>
    </div>
  );
}
```

## Render Props with Children

You can also use the `children` prop as a render prop:

```javascript
function Mouse({ children }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  const handleMouseMove = (event) => {
    setPosition({
      x: event.clientX,
      y: event.clientY
    });
  };
  
  useEffect(() => {
    document.addEventListener('mousemove', handleMouseMove);
    return () => {
      document.removeEventListener('mousemove', handleMouseMove);
    };
  }, []);
  
  return children(position);
}

// Usage
function App() {
  return (
    <div>
      <h1>Move the mouse around!</h1>
      <Mouse>
        {({ x, y }) => (
          <div>
            <p>Mouse position: ({x}, {y})</p>
            <div 
              style={{
                position: 'absolute',
                left: x,
                top: y,
                width: 10,
                height: 10,
                backgroundColor: 'red',
                borderRadius: '50%'
              }}
            />
          </div>
        )}
      </Mouse>
    </div>
  );
}
```

## Data Fetching with Render Props

```javascript
function ApiData({ url, render }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    setLoading(true);
    setError(null);
    
    fetch(url)
      .then(response => {
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        return response.json();
      })
      .then(data => {
        setData(data);
        setLoading(false);
      })
      .catch(error => {
        setError(error.message);
        setLoading(false);
      });
  }, [url]);
  
  return render({ data, loading, error });
}

// Usage
function UserList() {
  return (
    <ApiData
      url="/api/users"
      render={({ data, loading, error }) => {
        if (loading) return <div>Loading...</div>;
        if (error) return <div>Error: {error}</div>;
        
        return (
          <ul>
            {data.map(user => (
              <li key={user.id}>{user.name}</li>
            ))}
          </ul>
        );
      }}
    />
  );
}

function PostList() {
  return (
    <ApiData
      url="/api/posts"
      render={({ data, loading, error }) => {
        if (loading) return <div>Loading posts...</div>;
        if (error) return <div>Error loading posts: {error}</div>;
        
        return (
          <div>
            {data.map(post => (
              <article key={post.id}>
                <h2>{post.title}</h2>
                <p>{post.content}</p>
              </article>
            ))}
          </div>
        );
      }}
    />
  );
}
```

## Toggle Component with Render Props

```javascript
function Toggle({ initial = false, render }) {
  const [on, setOn] = useState(initial);
  
  const toggle = () => setOn(!on);
  const turnOn = () => setOn(true);
  const turnOff = () => setOn(false);
  
  return render({ on, toggle, turnOn, turnOff });
}

// Usage examples
function App() {
  return (
    <div>
      {/* Simple toggle button */}
      <Toggle
        render={({ on, toggle }) => (
          <button onClick={toggle}>
            {on ? 'ON' : 'OFF'}
          </button>
        )}
      />
      
      {/* Modal example */}
      <Toggle
        render={({ on, turnOn, turnOff }) => (
          <div>
            <button onClick={turnOn}>Open Modal</button>
            {on && (
              <div className="modal">
                <div className="modal-content">
                  <h2>Modal Content</h2>
                  <button onClick={turnOff}>Close</button>
                </div>
              </div>
            )}
          </div>
        )}
      />
      
      {/* Conditional content */}
      <Toggle
        initial={true}
        render={({ on, toggle }) => (
          <div>
            <button onClick={toggle}>
              {on ? 'Hide' : 'Show'} Content
            </button>
            {on && (
              <div>
                <p>This content can be toggled!</p>
                <p>It's controlled by the Toggle component.</p>
              </div>
            )}
          </div>
        )}
      />
    </div>
  );
}
```

## Form Validation with Render Props

```javascript
function FormValidator({ rules, render }) {
  const [values, setValues] = useState({});
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  
  const validate = (name, value) => {
    const rule = rules[name];
    if (!rule) return '';
    
    if (rule.required && !value) {
      return `${name} is required`;
    }
    
    if (rule.minLength && value.length < rule.minLength) {
      return `${name} must be at least ${rule.minLength} characters`;
    }
    
    if (rule.pattern && !rule.pattern.test(value)) {
      return rule.message || `${name} is invalid`;
    }
    
    return '';
  };
  
  const handleChange = (name) => (event) => {
    const value = event.target.value;
    setValues(prev => ({ ...prev, [name]: value }));
    
    if (touched[name]) {
      const error = validate(name, value);
      setErrors(prev => ({ ...prev, [name]: error }));
    }
  };
  
  const handleBlur = (name) => () => {
    setTouched(prev => ({ ...prev, [name]: true }));
    const error = validate(name, values[name] || '');
    setErrors(prev => ({ ...prev, [name]: error }));
  };
  
  const isValid = Object.keys(rules).every(
    name => !errors[name] && values[name]
  );
  
  return render({
    values,
    errors,
    touched,
    handleChange,
    handleBlur,
    isValid
  });
}

// Usage
function LoginForm() {
  const validationRules = {
    email: {
      required: true,
      pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
      message: 'Please enter a valid email'
    },
    password: {
      required: true,
      minLength: 6
    }
  };
  
  return (
    <FormValidator
      rules={validationRules}
      render={({ values, errors, handleChange, handleBlur, isValid }) => (
        <form>
          <div>
            <input
              type="email"
              placeholder="Email"
              value={values.email || ''}
              onChange={handleChange('email')}
              onBlur={handleBlur('email')}
            />
            {errors.email && <span className="error">{errors.email}</span>}
          </div>
          
          <div>
            <input
              type="password"
              placeholder="Password"
              value={values.password || ''}
              onChange={handleChange('password')}
              onBlur={handleBlur('password')}
            />
            {errors.password && <span className="error">{errors.password}</span>}
          </div>
          
          <button type="submit" disabled={!isValid}>
            Login
          </button>
        </form>
      )}
    />
  );
}
```

## Compound Component with Render Props

```javascript
function Dropdown({ trigger, children }) {
  const [isOpen, setIsOpen] = useState(false);
  const dropdownRef = useRef(null);
  
  useEffect(() => {
    function handleClickOutside(event) {
      if (dropdownRef.current && !dropdownRef.current.contains(event.target)) {
        setIsOpen(false);
      }
    }
    
    document.addEventListener('mousedown', handleClickOutside);
    return () => {
      document.removeEventListener('mousedown', handleClickOutside);
    };
  }, []);
  
  const toggle = () => setIsOpen(!isOpen);
  const close = () => setIsOpen(false);
  
  return (
    <div ref={dropdownRef} className="dropdown">
      <div onClick={toggle}>
        {trigger({ isOpen, toggle })}
      </div>
      {isOpen && (
        <div className="dropdown-menu">
          {typeof children === 'function' 
            ? children({ isOpen, close }) 
            : children
          }
        </div>
      )}
    </div>
  );
}

// Usage
function App() {
  return (
    <Dropdown
      trigger={({ isOpen }) => (
        <button>
          Menu {isOpen ? '▲' : '▼'}
        </button>
      )}
    >
      {({ close }) => (
        <div>
          <a href="#" onClick={close}>Home</a>
          <a href="#" onClick={close}>About</a>
          <a href="#" onClick={close}>Contact</a>
        </div>
      )}
    </Dropdown>
  );
}
```

## Render Props vs Hooks

While render props are still valid, React Hooks often provide a cleaner solution for the same use cases:

### Render Props Approach
```javascript
function WindowWidth({ render }) {
  const [width, setWidth] = useState(window.innerWidth);
  
  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return render(width);
}

// Usage
function App() {
  return (
    <WindowWidth
      render={width => (
        <div>Window width: {width}px</div>
      )}
    />
  );
}
```

### Custom Hook Approach (Preferred)
```javascript
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  
  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return width;
}

// Usage (cleaner)
function App() {
  const width = useWindowWidth();
  return <div>Window width: {width}px</div>;
}
```

## Advanced Render Props Patterns

### Multiple Render Props
```javascript
function DataProvider({ 
  url, 
  renderLoading, 
  renderError, 
  renderSuccess 
}) {
  const [state, setState] = useState({
    data: null,
    loading: true,
    error: null
  });
  
  useEffect(() => {
    fetch(url)
      .then(response => response.json())
      .then(data => setState({ data, loading: false, error: null }))
      .catch(error => setState({ data: null, loading: false, error }));
  }, [url]);
  
  if (state.loading) return renderLoading();
  if (state.error) return renderError(state.error);
  return renderSuccess(state.data);
}

// Usage
<DataProvider
  url="/api/users"
  renderLoading={() => <div>Loading users...</div>}
  renderError={(error) => <div>Error: {error.message}</div>}
  renderSuccess={(users) => (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  )}
/>
```

### Render Props with Context
```javascript
const DataContext = createContext();

function DataProvider({ children, url }) {
  const [state, setState] = useState({
    data: null,
    loading: true,
    error: null
  });
  
  useEffect(() => {
    fetch(url)
      .then(response => response.json())
      .then(data => setState({ data, loading: false, error: null }))
      .catch(error => setState({ data: null, loading: false, error }));
  }, [url]);
  
  return (
    <DataContext.Provider value={state}>
      {children}
    </DataContext.Provider>
  );
}

function DataConsumer({ children }) {
  const data = useContext(DataContext);
  return children(data);
}

// Usage
<DataProvider url="/api/users">
  <DataConsumer>
    {({ data, loading, error }) => {
      if (loading) return <div>Loading...</div>;
      if (error) return <div>Error: {error.message}</div>;
      return (
        <ul>
          {data.map(user => <li key={user.id}>{user.name}</li>)}
        </ul>
      );
    }}
  </DataConsumer>
</DataProvider>
```

## Best Practices

### 1. Use TypeScript for Better Type Safety
```typescript
interface RenderProps<T> {
  render: (data: T) => React.ReactNode;
}

interface MousePosition {
  x: number;
  y: number;
}

function Mouse({ render }: RenderProps<MousePosition>) {
  // ... implementation
  return render(position);
}
```

### 2. Provide Default Render Functions
```javascript
function Toggle({ render, children }) {
  const [on, setOn] = useState(false);
  const toggle = () => setOn(!on);
  
  const defaultRender = ({ on, toggle }) => (
    <button onClick={toggle}>
      {on ? 'ON' : 'OFF'}
    </button>
  );
  
  const renderFunction = render || children || defaultRender;
  return renderFunction({ on, toggle });
}
```

### 3. Memoize Expensive Render Functions
```javascript
function ExpensiveList({ items, render }) {
  const memoizedRender = useMemo(
    () => render,
    [render]
  );
  
  return memoizedRender(items);
}
```

## When to Use Render Props

- **Sharing stateful logic** between components
- **Building reusable components** with flexible rendering
- **Creating component libraries** that need customization
- **Working with legacy codebases** that don't use hooks
- **Complex state management** that needs fine-grained control

## Summary

Render props are a powerful pattern for:
- Sharing component logic
- Creating flexible, reusable components
- Implementing inversion of control
- Building component libraries

While modern React development often favors custom hooks for sharing logic, render props remain valuable for certain use cases, especially when you need to share complex stateful logic or when building flexible component APIs.
