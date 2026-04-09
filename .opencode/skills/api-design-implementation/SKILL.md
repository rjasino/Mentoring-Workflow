# API Design and Implementation Skill

## Description
Designing and building robust, scalable, and intuitive APIs (REST, GraphQL, gRPC) that follow industry best practices.

## Principles
1. **Consistency**: Use standard naming conventions, HTTP methods, and status codes.
2. **Statelessness**: Ensure the server does not store client state between requests.
3. **Efficiency**: Optimize data transfer (pagination, filtering, sparse fieldsets).
4. **Versioning**: Plan for changes without breaking existing clients.

## Design Guidelines
- **Resource-Oriented**: Focus on resources (e.g., `/users`, `/orders`) rather than actions.
- **HTTP Methods**:
    - `GET`: Retrieve data.
    - `POST`: Create data.
    - `PUT`: Update/Replace data.
    - `PATCH`: Partial update.
    - `DELETE`: Remove data.
- **Response Formats**: Standardize JSON structures, including error responses.
- **Error Handling**: Use appropriate 4xx (client error) and 5xx (server error) status codes with descriptive messages.

## Implementation Best Practices
- **Middlewares**: Use for logging, auth, and request validation.
- **Service Layer**: Decouple API controllers from business logic.
- **Validation**: Strict validation of incoming request bodies (e.g., using Joi, Zod, or class-validator).
- **HATEOAS**: (Optional) Providing links for discoverability.
- **Rate Limiting**: Protect the API from abuse and DDoS.
- **Documentation**: Use Swagger/OpenAPI for interactive documentation.
