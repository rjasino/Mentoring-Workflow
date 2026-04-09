# Database Design and Migrations Skill

## Description
Modeling efficient data schemas and managing database evolution through version-controlled migrations.

## Principles
1. **Normalization**: Minimize data redundancy to ensure integrity (UP to 3NF).
2. **Performance**: Use indexing, partitioning, and denormalization strategically.
3. **Integrity**: Enforce relationships and constraints (foreign keys, check constraints).
4. **Evolution**: Changes should be reversible and non-destructive whenever possible.

## Database Design Guidelines
- **Scalability**: Design for horizontal or vertical growth.
- **Data Types**: Choose the most efficient types for the data (e.g., UUIDs vs IDs, JSONB for unstructured data).
- **Indexing**: Optimize common query paths while avoiding over-indexing (which slows down writes).
- **Naming Conventions**: Consistent table and column names (snake_case is common).

## Migration Best Practices
- **Version Control**: Every schema change must be a migration file in Git.
- **Idempotency**: Migrations should be able to run reliably across environments.
- **Rollbacks**: Always Provide a way to revert a migration.
- **Automation**: Run migrations as part of the CI/CD deployment process.
- **Data Integrity**: Ensure migrations handle existing data migrations, not just schema changes.
- **Zero Downtime**: Use patterns like "Expand and Contract" for breaking changes.
