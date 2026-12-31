# React Basics

![Bidur Sapkota](https://www.bidursapkota.com.np/images/gravatar.webp "Bidur Sapkota - Developer")&nbsp;[Bidur Sapkota](https://www.bidursapkota.com.np/)

![React.js Complete Guide by Bidur Sapkota](/images/unit-2/11-web-application-programming-3.webp "React.js Complete Guide – Blog by Bidur Sapkota")

## Table of Contents

1. [2.3 Client-Side Applications](#23-client-side-applications)
   1. [2.3.1 Introduction to React JS](#231-introduction-to-react-js)
   2. [2.3.2 Traditional Multi-Page Apps vs SPAs](#232-traditional-multi-page-apps-vs-spas)
   3. [2.3.3 React Components and Props](#233-react-components-and-props)
   4. [2.3.4 State Management and Data Flow](#234-state-management-and-data-flow)
   5. [2.3.5 Client-Side Routing (React Router)](#235-client-side-routing-react-router)
   6. [2.3.6 Fetch API: Fetching, Displaying Data, Handling Errors and Loading States](#236-fetch-api-fetching-displaying-data-handling-errors-and-loading-states)
   7. [2.3.7 React vs Angular vs Vue](#237-react-vs-angular-vs-vue)

---

## 2.3 Client-Side Applications

### 2.3.1 Introduction to React JS

React is a JavaScript library for building user interfaces, maintained by Meta (Facebook) and first released in 2013. It focuses exclusively on the view layer, providing a flexible toolkit for constructing interactive, component-driven interfaces.

![React Principles](/images/unit-2/react-principles.webp)

React is built upon three core principles. **Declarative design** means the developer describes what the UI should look like for a given state, and React determines how to update the DOM efficiently. **Unidirectional data flow** means data flows downward from parent to child components through props, producing predictable application structure. **Component-based architecture** means the UI is constructed from reusable, self-contained components that compose together to form complex interfaces.

### Setup

```bash
# Create a new project
npm create vite@latest

# Follow the prompts: provide a project name, select React, select JavaScript

# Navigate to the project directory
cd project_name

# Install dependencies
npm install

# Start the development server
npm run dev

# Stop the server
CTRL + C
```

React uses JSX (JavaScript XML), a syntax extension that allows writing HTML-like markup within JavaScript. JSX is compiled into `React.createElement()` calls. JSX rules include: every component must return a single parent element (use Fragments `<>...</>` for multiple elements), multi-word attributes use camelCase (`onClick`, `className`), and all elements must be explicitly closed.

```jsx
function Greeting() {
  const name = "Alice";
  return (
    <div className="greeting">
      <h1>Hello, {name}!</h1>
    </div>
  );
}

export default Greeting;
```

### 2.3.2 Traditional Multi-Page Apps vs SPAs

**_Differentiate traditional multi-page apps with single-page apps (SPAs). [2] (2082 Chaitra, Regular - BEI)_**

A **Multi-Page Application (MPA)** sends a new HTTP request to the server for each page, which returns a complete HTML document. Each navigation triggers a full page reload. An MPA is suitable for content-heavy websites, SEO-critical pages, and static content.

A **Single-Page Application (SPA)** loads a single HTML document and dynamically updates content as the user interacts, without full page reloads. JavaScript fetches data from APIs in the background and updates the DOM in place. SPAs are suitable for interactive applications, real-time apps, and dashboard-style interfaces.

| MPA                                    | SPA                                     |
| :------------------------------------- | :-------------------------------------- |
| Full page reload on each navigation    | No page reload, dynamic content updates |
| Server renders complete HTML each time | Client-side rendering via JavaScript    |
| Slower navigation                      | Faster navigation after initial load    |
| Better SEO by default                  | Requires additional SEO setup           |
| Simpler architecture                   | More complex client-side architecture   |

### 2.3.3 React Components and Props

**_What are components in react? Demonstrate how props are passed to react components. [2+3] (2082 Chaitra, Regular - BEI)_**

Components are the fundamental building blocks of a React application. A component is a JavaScript function that returns JSX. Component names must begin with a capital letter.

**Props** (properties) pass data from parent to child components. Props are read-only, and the child cannot modify them:

```jsx
// ProductCard.jsx
export default function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: Rs. {price}</p>
    </div>
  );
}

// App.jsx
export default function App() {
  return (
    <div>
      <ProductCard name="Acer Predator" price={300000} />
      <ProductCard name="Macbook Air" price={150000} />
    </div>
  );
}
```

**The children prop** contains JSX elements placed between a component's opening and closing tags:

```jsx
// ProductCard.jsx
export default function ProductCard({ name, price, children }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: Rs. {price}</p>
      <div>{children}</div>
    </div>
  );
}

// App.jsx
export default function App() {
  return (
    <div>
      <ProductCard name="Acer Predator" price={300000}>
        <p>This is the best laptop for gaming.</p>
      </ProductCard>
    </div>
  );
}
```

**Rendering lists with map():** Each rendered element requires a unique `key` prop:

```jsx
// App.jsx
import ProductCard from "./ProductCard";

export default function App() {
  const laptops = [
    {
      id: 1,
      name: "Acer Predator",
      price: 300000,
      description: "This is the best laptop for gaming.",
    },
    {
      id: 2,
      name: "Macbook Air",
      price: 150000,
      description: "This is the best laptop for students.",
    },
  ];
  return (
    <div>
      {laptops.map((laptop, index) => (
        <ProductCard {...laptop} key={index}>
          <p>{laptop.description}</p>
        </ProductCard>
      ))}
    </div>
  );
}
```

**Styling:**

```css
/* App.css */
.card {
  border: 1px solid black;
  padding: 10px;
  display: inline-block;
  margin-right: 10px;
}
```

```jsx
// App.jsx
import "./App.css";
```

### 2.3.4 State Management and Data Flow

#### useState Hook

Local variables in a component do not persist across re-renders and do not trigger updates. The `useState` hook provides a state variable that persists and a setter function that triggers re-renders:

```jsx
// Counter.jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h3>Count: {count}</h3>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### useEffect Hook

The useEffect hook performs side effects like data fetching, event listeners, and timers. It accepts a callback and an optional dependency array:

| Dependency Array     | When the Effect Runs                                 |
| :------------------- | :--------------------------------------------------- |
| Omitted (no array)   | After every render                                   |
| Empty array `[]`     | Only once, after initial render (mounting)           |
| With values `[a, b]` | After initial render, and whenever `a` or `b` change |

Cleanup functions returned from `useEffect` execute on unmount:

```jsx
useEffect(() => {
  window.addEventListener("resize", handleResize);
  return () => window.removeEventListener("resize", handleResize);
}, []);
```

![React Component Life Cycle](/images/unit-2/comp-life-cycle.webp)

**_Create a react component named counter with title that a) Displays a counter starting at 0. b) Has a button labeled "Increment" to increase the counter by 1. c) Updates the document title to reflect the current counter value whenever it changes. d) Reset counter to 0 after reaching 10. [8] (2082 Chaitra, Regular - BCT)_**

```jsx
import { useState, useEffect } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
    if (count >= 10) {
      setCount(0);
    }
  }, [count]);

  return (
    <div>
      <h3>Count: {count}</h3>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

React enforces one-way data flow. Data flows from parent to child via props. When the state changes, only the affected parts of the component tree re-render. State updates are asynchronous and batched for performance in React 18.

**Rules of Hooks:** Hooks must be called at the top level of the component function, not inside loops, conditions, or nested functions. Hook names must start with `use`. When the new state depends on the previous state, use the functional updater form: `setState(prev => prev + 1)`.

### 2.3.5 Client-Side Routing (React Router)

React Router enables client-side routing in SPAs. It intercepts navigation events and renders the appropriate component without a full page reload.

```bash
npm install react-router-dom
```

Core components include `<BrowserRouter>` (wraps the app, provides routing context), `<Routes>` (renders the first matching route), `<Route>` (maps a URL path to a component), `<Link>` (navigates without page reload), and `useParams()` (extracts dynamic URL parameters).

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useParams,
} from "react-router-dom";

function Home() {
  return <h2>Home Page</h2>;
}
function About() {
  return <h2>About Page</h2>;
}
function UserProfile() {
  const { userId } = useParams();
  return <h2>User Profile: {userId}</h2>;
}

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link> |{" "}
        <Link to="/user/123">User 123</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:userId" element={<UserProfile />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### 2.3.6 Fetch API: Fetching, Displaying Data, Handling Errors and Loading States

The `useEffect` hook combined with the `fetch` API is the standard pattern for data fetching in React:

```jsx
import { useState, useEffect } from "react";

export default function FetchUsers() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
        );
        if (!response.ok) throw new Error("Failed to fetch users");
        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message || "Something went wrong");
      } finally {
        setLoading(false);
      }
    };
    fetchUsers();
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p style={{ color: "red" }}>Error: {error}</p>;

  return (
    <div>
      <h2>User List</h2>
      <ul>
        {users.map((user) => (
          <li key={user.id}>
            {user.name} - {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

The `async` function is defined inside the `useEffect` callback because the callback itself cannot be async. The empty dependency array ensures data is fetched only once on mount. Three state variables manage the data (`users`), loading status (`loading`), and error message (`error`).

### 2.3.7 React vs Angular vs Vue

**_A college wants to develop a Single Page Application (SPA) for course selection using React JS. C. Compare React with Angular and Vue. [Part of 10] (Model Question)_**

_Table: Comparison of React, Angular, and Vue._

| React                                                   | Angular                                          | Vue                                                 |
| :------------------------------------------------------ | :----------------------------------------------- | :-------------------------------------------------- |
| JavaScript UI library                                   | Full-fledged web framework                       | Progressive JavaScript framework                    |
| Maintained by Meta (Facebook)                           | Maintained by Google                             | Maintained by Evan You and community                |
| Uses JavaScript and JSX                                 | Uses TypeScript with HTML templates              | Uses HTML templates with optional JSX               |
| Uses Virtual DOM                                        | Direct DOM rendering through Ivy                 | Uses Virtual DOM                                    |
| Supports one-way data binding                           | Supports two-way data binding                    | Supports both one-way and two-way data binding      |
| Has a moderate learning curve                           | Has a steep learning curve                       | Has a gentle learning curve                         |
| Best for SPAs, mobile apps (React Native), and startups | Best for enterprise applications and large teams | Best for small-to-medium apps and rapid prototyping |
