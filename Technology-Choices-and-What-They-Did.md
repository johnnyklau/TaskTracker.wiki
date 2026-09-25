# Frontend:
- **React + TypeScript:** Component-based UI.
- **Tailwind:** Styling for the web-app.
- **Motion:** Drag-and-drop for moving Task clouds.
- **React Query:** Server-state management, caching, optimistic updates, localStorage management. Chosen over Redux for handling stale data & redundant fetches.
- **Vitest + user-event:** Component & interaction testing.

# Backend:
- **Node + Express:** Simple REST API that can serve both web & mobile clients.
- **pg:** Direct SQL via parameterized queries.
- **bcryptjs:** Handling password hashing. JS version to avoid C++ build tools in Docker.
- **jsonwebtoken:** Handling short-lived access tokens.
- **crypto:** Handling opaque refresh tokens.
- **Helmet:** Standard HTTP security.
- **express-rate-limit:** Standard rate limiter.
- **cors:** Explicit origin whitelisting.
- **Vitest + Supertest**: Route-level integration tests.

# Database:
- **PostgreSQL:** Chosen independently from both hosting providers (Vercel, Render).

# Infrastructure:
- **Docker:** Multi-stage build with full linting and testing tools.
- **Vercel:** Front-end, CDN-first hosting.
- **Render:** Back-end hosting, deploying Docker image
- **Github Actions:** CI running test suite and linters, CD explicitly deploying via each platform's CLI/API.
- **Dependabot + CodeQL:** Automated dependency updates and security scanning