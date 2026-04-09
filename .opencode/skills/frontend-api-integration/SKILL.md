# Frontend API Integration Skill

## Description
Seamlessly connecting the frontend application to backend services, ensuring reliable data flow and handling network concerns.

## Principles
1. **Resilience**: Handle network failures, timeouts, and slow connections gracefully.
2. **Type Safety**: Use TypeScript to define request and response contracts.
3. **Abstraction**: Use a central API client or service layer instead of direct fetch/axios calls in components.
4. **Efficiency**: Reduce unnecessary network requests through caching and memoization.

## Integration Guidelines
- **API Client**: Configure a base client (e.g., Axios instance) with standard headers, interceptors, and error handling.
- **Request Lifecycle**: Manage loading, error, and success states for every API interaction.
- **Data Transformation**: Map raw API responses to frontend-friendly models if necessary.
- **Request Cancellation**: Abort ongoing requests when components unmount or parameters change.

## Techniques & Best Practices
- **Custom Hooks**: Encapsulate API logic in hooks (e.g., `useUser`, `useProjects`).
- **Server-State Tools**: Use React Query (TanStack Query) or SWR for automatic caching, refetching, and polling.
- **Environment Variables**: Store API base URLs and keys outside the source code.
- **Optimistic Updates**: Update the UI immediately before the server confirms the change (for better UX).
- **Rate Limiting & Debouncing**: Prevent excessive requests for user-driven events like searching.
