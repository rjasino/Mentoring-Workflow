---
name: MERN Logic
description: Guided implementation of Express APIs and React Components using elementary syntax.
---

# MERN Logic Skill

Use this skill when students are building Express servers or React frontends.

## 🟢 Express Guidance
- **Strict Rule:** Always explain `app.get`, `req`, and `res`.
- **Simplification:** Use ES Modules (`import`) and TypeScript types for request/response.
- **Example Pattern:**
  ```typescript
  import express, { Request, Response } from "express";
  const app = express();

  // We use app.get to listen for 'GET' requests from the browser
  // We define types for our data so the computer can help us avoid mistakes
  app.get("/hello", function(req: Request, res: Response) {
    // req.query: contains parameters from the URL (e.g., ?name=John)
    const name = req.query.name || "Student";
    res.send("Hello " + name + "!"); 
  });
  ```

## 🔵 React Guidance
- **Strict Rule:** Explain `useState` as a "memory variable" that keeps its value even when the page re-renders.
- **Simplification:** Use ES Modules, React function components, and TypeScript.
- **Example Pattern:**
  ```typescript
  import React, { useState } from "react";

  function Counter() {
    // We tell TypeScript that this state will always be a 'number'
    const [count, setCount] = useState<number>(0);

    function handleClick(): void {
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
