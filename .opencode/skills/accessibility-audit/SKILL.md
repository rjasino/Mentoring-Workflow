# Accessibility Audit Skill

## Description
Ensuring applications are inclusive and usable for people with disabilities by following WCAG standards.

## Principles
1. **Perceivable**: Information and interface components must be presentable to users in ways they can perceive.
2. **Operable**: Interface components and navigation must be operable.
3. **Understandable**: Information and the operation of the user interface must be understandable.
4. **Robust**: Content must be robust enough that it can be interpreted reliably by a wide variety of user agents, including assistive technologies.

## Audit Checklist
- **Semantic HTML**: Use correct tags (`<button>` for actions, `<a>` for navigation, `<nav>`, `<main>`, etc.).
- **Keyboard Navigation**: All interactions must be possible using only the keyboard (proper focus states).
- **ARIA Attributes**: Use ARIA labels, roles, and descriptions where semantic HTML isn't enough.
- **Color Contrast**: Ensure text has sufficient contrast against its background (WCAG AA/AAA).
- **Alt Text**: Provide meaningful descriptions for all informative images.
- **Focus Management**: Ensure logical focus order and manual focus control for modals/drawers.
- **Screen Reader Support**: Test with voiceover/screen readers to ensure content is read correctly.

## Best Practices
- **Linting**: Use `eslint-plugin-jsx-a11y` to catch issues during development.
- **Automated Scanning**: Use tools like Lighthouse or Axe (axe-core) for automated audits.
- **Manual Testing**: Always perform manual keyboard and screen reader checks.
- **Form Labels**: Every input must have a correctly linked `<label>`.
