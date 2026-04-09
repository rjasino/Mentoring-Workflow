# Component Development Skill

## Description
Designing and building reusable, maintainable, and highly-performant UI components using modern frontend frameworks (React, Vue, etc.).

## Principles
1. **Single Responsibility**: Each component should do one thing well.
2. **Reusability**: Use props and slots/children to make components flexible across different contexts.
3. **Accessibility**: Components must be usable by everyone, regardless of their ability.
4. **Consistency**: Adhere to the design system and established patterns.

## Development Guidelines
- **Atomicity**: Break complex UIs into smaller, atomic components (Atoms, Molecules, Organisms).
- **Styling**: Use consistent styling approaches (CSS Modules, Styled Components, utility classes). Avoid inline styles unless dynamic.
- **Props Management**: Define clear, typed interfaces for props (TypeScript).
- **Composition**: Use composition over inheritance to build complex interfaces.
- **Logic vs Presentation**: Separate business logic (hooks, state) from UI rendering (Presentational components).

## Best Practices
- **Design System Integration**: Use tokens for colors, spacing, and typography.
- **Micro-animations**: Use subtle transitions to enhance the user experience.
- **Loading & Error States**: Components should gracefully handle empty, loading, and error states.
- **Responsive Design**: Ensure components look and function correctly on all screen sizes.
- **Standardized Naming**: Clear and descriptive names for components and their props.
- **Storybook**: Develop components in isolation using tools like Storybook for better visibility and testing.
