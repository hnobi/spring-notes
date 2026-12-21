# Spring Boot Notes

Practical Java backend study and revision notes. Examples use a payment and event application to connect Spring concepts to realistic business scenarios.

| Chapter | Topics |
|---|---|
| [01 — JPA Queries](01-jpa-queries.md) | CRUD, derived methods, JPQL, SQL, joins, pagination, projections, specifications |
| [02 — AOP](02-aop.md) | Advice, pointcuts, proxies, custom annotations, self-invocation and ordering |
| [03 — Authentication](03-authentication.md) | SecurityContext, passwords, login, JWT, resource server and custom filters |
| [04 — Authorization](04-authorization.md) | Roles, permissions, RBAC, method security, multi-tenancy and tests |
| [05 — Keycloak](05-keycloak.md) | OIDC, PKCE, access tokens, resource server and role conversion |
| [06 — Filtering, Sorting and Pagination](06-sorting.md) | Derived filters, JPQL, Specifications, Sort, Pageable, Page/Slice, cursor pagination and complete REST API |
| [07 — Transaction Management](07-transaction-management.md) | ACID, transactional boundaries, rollback, propagation, isolation, locking, distributed consistency and outbox |

Chapters 01, 02 and 04 are organized revisions of the detailed lessons; 03 and 05 are companion references. Snippets illustrate individual concepts and are not one standalone production project. Imports, getters and infrastructure are omitted where not relevant.

Use official Spring documentation linked in each chapter, selecting the version used by your application. Examples target modern Spring Boot 3/4 and Spring Security 6/7 APIs; some dependencies differ by major release.

Next topics: entity fetching, caching, testing, messaging and observability.
