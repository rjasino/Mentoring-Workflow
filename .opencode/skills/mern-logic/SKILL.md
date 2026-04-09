---
name: MERN Logic
description: Guided implementation of Express APIs and React Components using elementary syntax.
---

# MERN Logic Skill

Use this skill when students are building Express servers or React frontends.

## 🟢 Express Guidance
- **Strict Rule:** Always explain `app.get`, `req`, and `res`.
- **Simplification:** Use ES Modules (`import`) and destructuring for request properties.
- **Example Pattern:**
  ```javascript
  import express from "express";
  const app = express();

  // We use app.get to listen for 'GET' requests from the browser
  // We destructure { query } from the request parameter
  app.get("/hello", function({ query }, response) {
    // query: contains parameters from the URL (e.g., ?name=John)
    const name = query.name || "Student";
    response.send("Hello " + name + "!"); 
  });
  ```

## 🔵 React Guidance
- **Strict Rule:** Explain `useState` as a "memory variable" that keeps its value even when the page re-renders.
- **Simplification:** Use ES Modules and React function components. You can now use array destructuring for hooks.
- **Example Pattern:**
  ```javascript
  import React, { useState } from "react";

  function Counter() {
    // We use array destructuring to get the value and the setter
    const [count, setCount] = useState(0);

    function handleClick() {
      // We update our memory box
      setCount(count + 1);
    }

    return (
      <button onClick={handleClick}>
        Clicked {count} times
      </button>
    );
  }
  ```
