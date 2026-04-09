# State Management Skill

## Description
Managing local, global, and server-side state in a predictable, efficient, and scalable way.

## Principles
1. **Single Source of Truth**: Data should originate from one reliable location.
2. **Predictability**: State changes should follow a clear and traceable path.
3. **Immutability**: Treat state as read-only; use actions or reducers for updates.
4. **Locality**: Keep state as close to where it's used as possible (Local > Global).

## State Types
- **Local State**: State specific to a single component (e.g., `useState`).
- **Global State**: State shared across many parts of the application (e.g., Redux, Zustand, Context API).
- **Server State**: Data fetched from external APIs (e.g., React Query, SWR, Apollo).
- **URL State**: State stored in the address bar (e.g., search queries, filters, path parameters).

## Best Practices
- **Minimize Global State**: Avoid putting everything in a global store; it increases complexity and re-renders.
- **Normalize Data**: Store lists as objects indexed by ID for faster lookups and easier updates.
- **Use Server-side Cache**: For API data, use tools that handle caching, synchronization, and background updates.
- **Clear Actions**: Use descriptive names for state-altering actions (e.g., `FETCH_USER_SUCCESS` vs `SET_USER`).
- **Persistence**: Strategically persist state to `localStorage` or `sessionStorage` when needed.
