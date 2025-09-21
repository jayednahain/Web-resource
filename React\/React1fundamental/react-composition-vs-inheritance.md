# React Composition vs Inheritance

## Overview

React has a powerful composition model, and the React team recommends using composition instead of inheritance to reuse code between components. This document explores both patterns and explains why composition is preferred.

## Composition Pattern

Composition is about building complex components by combining simpler ones. React's component model naturally supports composition through props and JSX.

### Basic Composition with Props.children

```javascript
// Container component
function Dialog({ title, children }) {
  return (
    <div className="dialog">
      <h1 className="dialog-title">{title}</h1>
      <div className="dialog-content">
        {children}
      </div>
    </div>
  );
}

// Usage
function WelcomeDialog() {
  return (
    <Dialog title="Welcome">
      <p>Thank you for visiting our spacecraft!</p>
    </Dialog>
  );
}

function ConfirmDialog() {
  return (
    <Dialog title="Confirm">
      <p>Are you sure you want to delete this item?</p>
      <button>Yes</button>
      <button>No</button>
    </Dialog>
  );
}
```

### Composition with Named Slots

```javascript
function SplitPane({ left, right }) {
  return (
    <div className="split-pane">
      <div className="split-pane-left">
        {left}
      </div>
      <div className="split-pane-right">
        {right}
      </div>
    </div>
  );
}

// Usage
function App() {
  return (
    <SplitPane
      left={<Contacts />}
      right={<Chat />}
    />
  );
}
```

### Advanced Composition with Render Props

```javascript
function DataProvider({ render, url }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetch(url)
      .then(response => response.json())
      .then(data => {
        setData(data);
        setLoading(false);
      });
  }, [url]);
  
  return render({ data, loading });
}

// Usage
function UserList() {
  return (
    <DataProvider
      url="/api/users"
      render={({ data, loading }) => (
        loading ? (
          <div>Loading...</div>
        ) : (
          <ul>
            {data.map(user => (
              <li key={user.id}>{user.name}</li>
            ))}
          </ul>
        )
      )}
    />
  );
}
```

### Component Composition with Hooks

```javascript
// Custom hook for shared logic
function useApi(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    setLoading(true);
    fetch(url)
      .then(response => response.json())
      .then(data => {
        setData(data);
        setError(null);
      })
      .catch(err => setError(err))
      .finally(() => setLoading(false));
  }, [url]);
  
  return { data, loading, error };
}

// Components using the hook
function UserList() {
  const { data: users, loading, error } = useApi('/api/users');
  
  if (loading) return <div>Loading users...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}

function PostList() {
  const { data: posts, loading, error } = useApi('/api/posts');
  
  if (loading) return <div>Loading posts...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <div>
      {posts.map(post => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <p>{post.content}</p>
        </article>
      ))}
    </div>
  );
}
```

## Inheritance Pattern (Not Recommended)

While React supports class inheritance, it's generally not recommended. Here's why:

### Problems with Inheritance

```javascript
// ❌ Inheritance approach (not recommended)
class BaseComponent extends React.Component {
  state = {
    loading: false,
    data: null
  };
  
  async fetchData(url) {
    this.setState({ loading: true });
    try {
      const response = await fetch(url);
      const data = await response.json();
      this.setState({ data, loading: false });
    } catch (error) {
      this.setState({ error, loading: false });
    }
  }
  
  render() {
    // Base render logic
    if (this.state.loading) {
      return <div>Loading...</div>;
    }
    return this.renderContent();
  }
  
  renderContent() {
    // To be overridden by subclasses
    throw new Error('renderContent must be implemented');
  }
}

class UserList extends BaseComponent {
  componentDidMount() {
    this.fetchData('/api/users');
  }
  
  renderContent() {
    return (
      <ul>
        {this.state.data?.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    );
  }
}
```

### Issues with Inheritance

1. **Tight Coupling**: Child components are tightly coupled to parent implementation
2. **Fragile Base Class**: Changes to base class can break derived classes
3. **Limited Flexibility**: Hard to compose multiple behaviors
4. **Complex Hierarchies**: Deep inheritance hierarchies become hard to maintain

## Composition vs Inheritance Examples

### Scenario: Creating Specialized Dialog Components

#### Inheritance Approach (❌ Not Recommended)
```javascript
class BaseDialog extends React.Component {
  render() {
    return (
      <div className="dialog">
        <div className="dialog-header">
          {this.renderHeader()}
        </div>
        <div className="dialog-body">
          {this.renderBody()}
        </div>
        <div className="dialog-footer">
          {this.renderFooter()}
        </div>
      </div>
    );
  }
  
  renderHeader() { return null; }
  renderBody() { return null; }
  renderFooter() { return null; }
}

class AlertDialog extends BaseDialog {
  renderHeader() {
    return <h2>Alert</h2>;
  }
  
  renderBody() {
    return <p>{this.props.message}</p>;
  }
  
  renderFooter() {
    return <button onClick={this.props.onClose}>OK</button>;
  }
}
```

#### Composition Approach (✅ Recommended)
```javascript
function Dialog({ children, onClose }) {
  return (
    <div className="dialog">
      {children}
      <button className="dialog-close" onClick={onClose}>×</button>
    </div>
  );
}

function DialogHeader({ children }) {
  return <div className="dialog-header">{children}</div>;
}

function DialogBody({ children }) {
  return <div className="dialog-body">{children}</div>;
}

function DialogFooter({ children }) {
  return <div className="dialog-footer">{children}</div>;
}

// Usage
function AlertDialog({ message, onClose }) {
  return (
    <Dialog onClose={onClose}>
      <DialogHeader>
        <h2>Alert</h2>
      </DialogHeader>
      <DialogBody>
        <p>{message}</p>
      </DialogBody>
      <DialogFooter>
        <button onClick={onClose}>OK</button>
      </DialogFooter>
    </Dialog>
  );
}

function ConfirmDialog({ message, onConfirm, onCancel }) {
  return (
    <Dialog onClose={onCancel}>
      <DialogHeader>
        <h2>Confirm</h2>
      </DialogHeader>
      <DialogBody>
        <p>{message}</p>
      </DialogBody>
      <DialogFooter>
        <button onClick={onConfirm}>Yes</button>
        <button onClick={onCancel}>No</button>
      </DialogFooter>
    </Dialog>
  );
}
```

## Benefits of Composition

### 1. Flexibility
```javascript
// Easy to combine different behaviors
function App() {
  return (
    <ErrorBoundary>
      <ThemeProvider theme={darkTheme}>
        <Router>
          <Layout>
            <Sidebar />
            <MainContent />
          </Layout>
        </Router>
      </ThemeProvider>
    </ErrorBoundary>
  );
}
```

### 2. Reusability
```javascript
// Components can be reused in different contexts
function Button({ variant, size, children, ...props }) {
  const className = `btn btn-${variant} btn-${size}`;
  return (
    <button className={className} {...props}>
      {children}
    </button>
  );
}

// Reuse in different contexts
<Button variant="primary" size="large">Submit</Button>
<Button variant="secondary" size="small">Cancel</Button>
```

### 3. Testability
```javascript
// Each component can be tested in isolation
import { render, screen } from '@testing-library/react';

test('Button renders correctly', () => {
  render(<Button variant="primary">Click me</Button>);
  expect(screen.getByRole('button')).toHaveTextContent('Click me');
  expect(screen.getByRole('button')).toHaveClass('btn-primary');
});
```

## Best Practices for Composition

### 1. Use Props.children for Generic Containers
```javascript
function Card({ title, children }) {
  return (
    <div className="card">
      {title && <h3 className="card-title">{title}</h3>}
      <div className="card-content">
        {children}
      </div>
    </div>
  );
}
```

### 2. Create Compound Components
```javascript
function Tabs({ children, activeTab, onTabChange }) {
  return (
    <div className="tabs">
      {React.Children.map(children, (child, index) => 
        React.cloneElement(child, { 
          isActive: index === activeTab,
          onClick: () => onTabChange(index)
        })
      )}
    </div>
  );
}

function Tab({ isActive, onClick, children }) {
  return (
    <button 
      className={`tab ${isActive ? 'active' : ''}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
}

// Usage
<Tabs activeTab={0} onTabChange={setActiveTab}>
  <Tab>Home</Tab>
  <Tab>About</Tab>
  <Tab>Contact</Tab>
</Tabs>
```

### 3. Use Higher-Order Components for Cross-Cutting Concerns
```javascript
function withLoading(WrappedComponent) {
  return function WithLoadingComponent(props) {
    if (props.isLoading) {
      return <div>Loading...</div>;
    }
    return <WrappedComponent {...props} />;
  };
}

const UserListWithLoading = withLoading(UserList);
```

## When Might You Consider Inheritance?

Very rarely, but possible scenarios include:
- Integrating with legacy class-based libraries
- Creating abstract base classes for very specific domain logic
- Working with existing inheritance-heavy codebases

However, even in these cases, composition is usually the better choice.

## Summary

**Composition** should be your default choice in React because it provides:
- Better flexibility and reusability
- Easier testing and debugging
- Cleaner, more maintainable code
- Better alignment with React's design principles

**Inheritance** should be avoided in React applications because it:
- Creates tight coupling between components
- Makes code harder to test and maintain
- Reduces flexibility in component design
- Goes against React's composition model

Remember: "Favor composition over inheritance" is not just a React principle—it's a fundamental design principle in software development that React embraces and encourages.
