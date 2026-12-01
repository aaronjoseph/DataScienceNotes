---
tags:
  - system-design
  - backend
---

## Overview

A staggering share of high-severity production data leaks come from confusing two distinct security questions:

- **Authentication (AuthN) — *"Who are you?"*:** Verifying identity via a signed JWT, OAuth token, session cookie, or mTLS certificate.
- **Authorization (AuthZ) — *"Are you allowed to perform action $A$ on resource $R$?"*:** Verifying permission for a specific operation on a specific object in a specific tenant context.

A cryptographically valid, unexpired JWT only proves **AuthN**—it proves *who* is calling, **never** that the caller owns `order_999`, belongs to `tenant_acme`, or is allowed to delete an archived record. Treating "the user is logged in" as sufficient authorization is the root cause of the #1 vulnerability on the OWASP API Security Top 10[^owasp-bola].

## Access Control Models: RBAC, ABAC, and ReBAC

Choosing the right authorization model depends on how granular and dynamic your permission rules are:

| Model | Core Question | How Decisions Are Made | Strengths | Limitations | Best Fit |
|---|---|---|---|---|---|
| **RBAC** (Role-Based Access Control) | *"What role does this user hold?"* | Static mapping: `User -> Role -> Permission` (e.g., `ADMIN`, `EDITOR`, `VIEWER`) | Simple to implement, fast to evaluate, easy to audit at coarse level | Causes **role explosion** for per-object ownership or fine-grained sharing (`doc_42_editor`) | Internal admin portals, coarse feature flags, org-level roles |
| **ABAC** (Attribute-Based Access Control) | *"Do subject, resource, and environment attributes satisfy policy $P$?"* | Policy rules evaluated over attributes (e.g., `user.dept == doc.dept AND user.clearance >= doc.level AND env.ip IN corp_cidr`) | Expressive for compliance, time-based, geo-fenced, and tenant-tier rules | Policies can become opaque; answering *"list all users who can view Doc X"* is difficult | Regulated enterprise SaaS, multi-condition compliance policies (OPA / Cedar) |
| **ReBAC** (Relationship-Based Access Control) | *"Does a valid path of relationships connect subject $S$ to object $O$?"* | Graph traversal over relation tuples (`document:42#editor@user:7`, `folder:9#viewer@group:eng#member`), pioneered by Google's **Zanzibar** paper[^zanzibar] | Handles nested hierarchies, shared workspaces, ownership, and inheritance cleanly without role explosion; supports reverse lookups | Requires maintaining a consistent relationship graph (e.g., OpenFGA, SpiceDB) and syncing resource lifecycle events | Collaborative apps (docs, folders, projects), social/team workspaces, fine-grained B2B SaaS |

> [!note] Real Systems Combine Models
> Production backends rarely use a single pure model. A common pattern is **RBAC** for coarse workspace roles (`OWNER`, `ADMIN`, `MEMBER`), **ownership / ReBAC** for per-object access (`order.user_id == caller.user_id` or shared folder membership), and **ABAC** for state-dependent constraints (`poll.status != ARCHIVED || caller.isCreatorOrAdmin`).

```mermaid
flowchart TD
    START["Design API Authorization Model"] --> Q1{"Do permissions depend on specific object ownership or nested sharing (folders, teams, docs)?"}
    Q1 -->|"No: coarse app/org roles only"| RBAC["Use RBAC (Roles -> Permissions)"]
    Q1 -->|"Yes"| Q2{"Deeply nested hierarchies or cross-service sharing graphs?"}
    Q2 -->|"Yes"| REBAC["Use ReBAC (Zanzibar-style tuples: OpenFGA / SpiceDB)"]
    Q2 -->|"No: simple owner + tenant + state rules"| Q3{"Complex compliance attributes (IP, time, region, data tier)?"}
    Q3 -->|"Yes"| ABAC["Use ABAC / Policy Engine (OPA / Cedar) + Tenant Scoping"]
    Q3 -->|"No"| HYBRID["Use RBAC + Explicit Service-Layer Ownership & Tenant Checks"]
```

## Object-Level Authorization: Defending Against BOLA / IDOR (OWASP API1)

**Broken Object Level Authorization (BOLA)**—historically called **IDOR (Insecure Direct Object Reference)**—occurs when an endpoint takes a client-supplied resource ID (path parameter, query string, or JSON field) and operates on that object without verifying that the authenticated caller has permission on **that specific instance**[^owasp-bola].

### Why Role Checks Alone Fail

Consider an endpoint `GET /api/v1/orders/{orderId}` protected only by `@PreAuthorize("hasRole('USER')")`:

1. Authenticated attacker `user_101` (who legitimately holds role `USER` in `tenant_A`) requests `GET /api/v1/orders/999`.
2. The gateway verifies the JWT signature and role `USER` $\rightarrow$ passes!
3. The service executes `SELECT * FROM orders WHERE order_id = 999`.
4. `order_999` belongs to `user_205` (or worse, `tenant_B`), yet the API returns the full order payload, shipping address, and invoice details.

### Enforcing Ownership and Tenant Scoping

Always derive `user_id` and `tenant_id` **exclusively from the verified authentication context** (never from the HTTP path, query parameters, or request body) and push scoping all the way down into the query and policy check:

```sql
-- VULNERABLE: Trusts client-supplied ID without ownership or tenant scope
SELECT * FROM orders
WHERE order_id = :order_id;

-- SECURE: Scopes lookup by verified tenant_id AND owner (or explicit admin/policy check)
SELECT * FROM orders
WHERE order_id = :order_id
  AND tenant_id = :verified_tenant_id
  AND user_id = :verified_user_id;
```

> [!warning] UUIDs Are Not Authorization
> Switching sequential integer IDs (`/orders/999`) to UUIDv4 (`/orders/3f8a...`) reduces blind enumeration, **but does not fix BOLA**. UUIDs still leak via browser history, server logs, `Referer` headers, shared screenshots, and support tickets. Always enforce server-side ownership checks regardless of ID format.

### `403 Forbidden` vs `404 Not Found`: The Information-Disclosure Tradeoff

When `user_101` requests `order_999` owned by `user_205`, should the API return `403 Forbidden` or `404 Not Found`?

| Status Code | What It Tells the Caller | Tradeoff | When to Prefer |
|---|---|---|---|
| **`404 Not Found`** | *"No accessible resource with that ID exists for you."* | Prevents **ID existence leaks** (an attacker cannot distinguish nonexistent IDs from another tenant's private IDs) | Cross-tenant isolation, private user-owned resources (`/orders/{id}`, `/invoices/{id}`, private repos/docs) |
| **`403 Forbidden`** | *"This resource exists, and you lack permission for this action."* | Better UX and debuggability when the caller legitimately knows the resource exists, but leaks existence if unguarded | Known shared resources (for example, a workspace `MEMBER` attempting an `ADMIN`-only `DELETE` on a workspace they can already view) |

## Where to Enforce Authorization: Gateway vs Service Layer

A classic architectural mistake is relying solely on an API Gateway or HTTP controller middleware for authorization. Apply **defense in depth** across layers:

1. **API Gateway (Edge — Coarse AuthN & Perimeter):**
   - Validate JWT signature, issuer (`iss`), audience (`aud`), expiry (`exp`), and revocation.
   - Enforce coarse OAuth scopes or public-vs-authenticated route policies.
   - **Strip untrusted client identity headers** (e.g., drop any incoming `X-User-Id` or `X-Tenant-Id` from the public internet) before injecting verified claims downstream.
2. **Service Layer (Domain Core — Fine-Grained AuthZ):**
   - Enforce **every** object-level (BOLA), function-level (BFLA), tenant-isolation, and state-dependent policy right beside the domain logic.
   - **Why the Service Layer instead of HTTP Controllers?** Modern services are invoked through multiple entry points—REST controllers, gRPC handlers, GraphQL resolvers, internal service-to-service RPCs, and async workers. Putting authorization in the service layer ensures no alternate entry point can bypass permission checks.
3. **Database Layer (Backstop):**
   - Enforce mandatory `tenant_id` predicates in repository interfaces (and optionally PostgreSQL **Row-Level Security (RLS)**) so a single forgotten `if` statement in application code cannot dump cross-tenant data.

```mermaid
sequenceDiagram
    participant Client as Client (JWT)
    participant GW as API Gateway (Edge)
    participant Ctrl as REST / gRPC Controller
    participant Svc as Order Service (AuthZ Core)
    participant DB as Database (Tenant Scoped)

    Client->>GW: GET /orders/999 (Authorization: Bearer JWT, spoofed X-Tenant-Id: B)
    GW->>GW: Verify JWT signature & exp, STRIP spoofed headers
    GW->>Ctrl: Forward request + verified Principal (user=101, tenant=A, role=USER)
    Ctrl->>Svc: getOrder(orderId=999, principal)
    Svc->>DB: SELECT * FROM orders WHERE id=999 AND tenant_id='A'
    DB-->>Svc: Order(id=999, owner=205, tenant='A')
    Svc->>Svc: Policy check: owner(205) != caller(101) AND role != ADMIN -> DENY
    Svc-->>Ctrl: Throw ResourceNotFound / Forbidden
    Ctrl-->>Client: 404 Not Found (no data or existence leak)
```

## Multi-Tenant Isolation and Privilege Escalation Pitfalls

Beyond basic BOLA, three recurring authorization vulnerabilities cause severe privilege escalation in backend PRs:

### 1. Mass Assignment / BOPLA (OWASP API3)

**Broken Object Property Level Authorization (BOPLA)** occurs when an API binds raw JSON input directly onto a database entity/ORM model without restricting which fields the caller is allowed to write—or serializes the entire ORM entity back to the client (excessive data exposure)[^owasp-bopla].

- **Attack:** A normal user sends `PATCH /api/v1/users/me` with body `{"displayName": "Alice", "role": "ADMIN", "tenantId": "tenant_vip", "emailVerified": true}`. If the controller binds the JSON directly to the `User` entity, the user silently escalates to `ADMIN` or hops tenants!
- **Fix:** Always deserialize into strict, **explicitly allowlisted Request DTOs** (e.g., `UpdateProfileRequest(String displayName, String avatarUrl)`) and serialize using **Response DTOs** that omit internal fields (`passwordHash`, `internalRiskScore`). Never accept `userId`, `tenantId`, `role`, or `price` from untrusted client payloads when authoritative values exist server-side.

### 2. Broken Function-Level Authorization (BFLA — OWASP API5)

Teams frequently remember to authorize `GET` endpoints (or hide admin buttons in the UI) while forgetting to enforce role/permission checks on **state-changing endpoints** (`PUT`, `PATCH`, `DELETE`, `POST /admin/...`)[^owasp-bfla]. Because attackers call APIs directly via `curl`—never touching the frontend UI—every single mutating endpoint must independently verify function-level permissions on the server.

### 3. State-Dependent Access & Multi-Tenant Cache Leaks

- **State-dependent rules:** Authorization often depends on the resource's lifecycle state, not just ownership. For example, in a [[LLD/Voting System|Voting System]], any authenticated workspace member may view an `ACTIVE` poll, whereas an `ARCHIVED` poll may be visible **only** to its original creator or a workspace `ADMIN`—and closed polls must reject vote mutations even for authorized viewers.
- **Multi-tenant cache key collisions:** Caching `order:999` in Redis without scoping the key by tenant (`tenant:{tenant_id}:order:999`) allows Tenant A to serve Tenant B's cached data if IDs collide or keys are shared.

```mermaid
flowchart LR
    REQ["Client PATCH /users/me: displayName + spoofed role=ADMIN"] --> DTO{"Strict Allowlisted DTO?"}
    DTO -->|"No: Direct ORM Binding"| VULN["Mass Assignment: User escalated to ADMIN!"]
    DTO -->|"Yes: Only displayName accepted"| AUTH["Derive user_id & tenant_id from verified JWT"]
    AUTH --> SVC["Service Layer: Check Ownership + State Policy"]
    SVC --> DB["DB UPDATE ... WHERE id=:jwt_user AND tenant_id=:jwt_tenant"]
```

## Worked Example: Auditing a Vulnerable Order & Profile API

### Vulnerable Code (Illustrative Spring-Style Sketch, Not Executed Here)

Spot the four authorization flaws in this PR:

```java
@RestController
@RequestMapping("/api/v1")
public class VulnerableController {

    // Flaw 1 (BOLA): Authenticated check only; no owner or tenant check!
    @GetMapping("/orders/{orderId}")
    public Order getOrder(@PathVariable Long orderId) {
        return orderRepo.findById(orderId).orElseThrow();
    }

    // Flaw 2 (BFLA): State-changing DELETE missing admin/owner authorization!
    @DeleteMapping("/orders/{orderId}")
    public void cancelOrder(@PathVariable Long orderId) {
        orderService.cancel(orderId);
    }

    // Flaw 3 (BOPLA / Mass Assignment) + Flaw 4 (Untrusted tenantId from body):
    @PatchMapping("/users/{userId}")
    public User updateUser(@PathVariable Long userId, @RequestBody User incomingUser) {
        incomingUser.setId(userId);
        return userRepo.save(incomingUser); // Lets caller overwrite role, tenantId, and other users!
    }
}
```

### Hardened Refactor (Defense in Depth in the Service Layer)

```java
// Explicit allowlisted DTOs prevent Mass Assignment & Excessive Data Exposure
public record UpdateProfileRequest(String displayName, String timezone) {}
public record UserProfileResponse(Long id, String displayName, String timezone) {}
public record OrderResponse(Long id, String status, long totalMinor, String currency) {}

@Service
public class OrderService {

    public OrderResponse getOrder(Long orderId, AuthPrincipal principal) {
        // Tenant-scoped query prevents cross-tenant leakage
        Order order = orderRepo.findByIdAndTenantId(orderId, principal.tenantId())
            .orElseThrow(() -> new ResourceNotFoundException("Order not found"));

        // Object-level ownership / role check
        if (!order.getUserId().equals(principal.userId()) && !principal.hasRole("ADMIN")) {
            // Return 404 to avoid confirming another user's order ID exists
            throw new ResourceNotFoundException("Order not found");
        }
        return OrderResponse.from(order);
    }

    public void cancelOrder(Long orderId, AuthPrincipal principal) {
        Order order = orderRepo.findByIdAndTenantId(orderId, principal.tenantId())
            .orElseThrow(() -> new ResourceNotFoundException("Order not found"));

        if (!order.getUserId().equals(principal.userId()) && !principal.hasRole("ADMIN")) {
            throw new ResourceNotFoundException("Order not found");
        }
        if (!order.isCancellable()) {
            throw new IllegalStateException("Order can no longer be cancelled");
        }
        order.markCancelled();
        orderRepo.save(order);
    }
}

@Service
public class UserProfileService {

    public UserProfileResponse updateOwnProfile(UpdateProfileRequest req, AuthPrincipal principal) {
        // Ignore path userId; derive identity strictly from verified principal
        User user = userRepo.findByIdAndTenantId(principal.userId(), principal.tenantId())
            .orElseThrow(() -> new ResourceNotFoundException("User not found"));

        // Explicitly copy ONLY allowlisted fields (role, tenantId untouched)
        user.setDisplayName(req.displayName());
        user.setTimezone(req.timezone());
        return UserProfileResponse.from(userRepo.save(user));
    }
}
```

## PR Review Security Checklist

- [ ] **Object-level ownership verified on every ID lookup (BOLA / API1)?** Every endpoint taking `{id}` must check `resource.owner == principal.userId` (or explicit policy/role) inside the service layer—never rely on `isAuthenticated()` or `hasRole('USER')` alone.
- [ ] **Tenant scoping enforced from verified auth context?** Verify `tenant_id` comes strictly from the signed JWT/session, never from headers spoofable by clients, path params, query strings, or request bodies, and is included in every SQL `WHERE` clause and cache key.
- [ ] **No Mass Assignment or Excessive Data Exposure (BOPLA / API3)?** Confirm endpoints bind to explicit allowlisted Request DTOs (never raw ORM entities) and return curated Response DTOs (never leaking `passwordHash`, `role`, or internal metadata).
- [ ] **All state-changing routes protected (BFLA / API5)?** Audit `POST`, `PUT`, `PATCH`, and `DELETE` routes (and bulk/export/admin endpoints) for explicit function-level role/permission checks—not just `GET` routes.
- [ ] **Resource lifecycle states checked?** Confirm archived, soft-deleted, or finalized records enforce stricter rules (e.g., creator/admin-only visibility for archived items as in [[LLD/Voting System|Voting System]]).
- [ ] **`404` vs `403` intentional?** Return `404` on cross-tenant or private resource unauthorized lookups to prevent ID enumeration; reserve `403` for authorized-to-view resources where a specific action is disallowed.
- [ ] **Deny-by-default?** New endpoints and policy branches must default to **deny** when a role, relationship, or attribute is missing or unrecognized.
- [ ] **Negative authorization tests included?** Every new endpoint PR should include automated tests proving (1) unauthenticated calls return `401`, (2) another user in the same tenant gets `403`/`404`, and (3) a user in a different tenant gets `404`.

## Revision Exercise

> [!example] Exercise: Securing a Multi-Tenant Document Sharing API
> You are reviewing a B2B SaaS service where organizations (tenants) create projects containing documents. Documents can be `DRAFT`, `PUBLISHED`, or `ARCHIVED`. A teammate proposes the following design:
>
> 1. Use an API Gateway to verify the JWT and forward `X-Tenant-Id` from the incoming HTTP request header.
> 2. Enforce `@PreAuthorize("hasRole('MEMBER')")` on `GET /documents/{docId}` and `DELETE /documents/{docId}`.
> 3. Use UUIDv4 for `docId` so users from other tenants cannot guess IDs.
>
> Identify the **four security vulnerabilities** in this proposal and recommend the right authorization model and enforcement layers.

> [!example]- Solution
> 1. **Spoofable `X-Tenant-Id` header:** Forwarding a client-supplied `X-Tenant-Id` header allows any authenticated user in Tenant A to set `X-Tenant-Id: tenant-b` and pivot across tenants. The gateway must **strip** client-supplied identity headers and derive `tenant_id` exclusively from signed JWT claims.
> 2. **BOLA on `GET /documents/{docId}` (OWASP API1):** Checking only `hasRole('MEMBER')` allows any member of any tenant (or any non-invited project member) to read private `DRAFT` or `ARCHIVED` documents belonging to others. Enforce tenant + project/document membership and state-aware policy checks (`ARCHIVED` readable only by creator/admin) in the **service layer**.
> 3. **BFLA on `DELETE /documents/{docId}` (OWASP API5):** Allowing any `MEMBER` to invoke `DELETE` lets read-only viewers or non-owners destroy critical documents; restrict `DELETE` to document `OWNER` or project `ADMIN`.
> 4. **Security by obscurity with UUIDv4:** UUIDs reduce random guessing but leak via logs, URLs, and shared links; they never substitute for server-side object-level authorization and tenant-scoped DB queries. Because permissions span org $\rightarrow$ project $\rightarrow$ document hierarchies with sharing, model fine-grained access with **ReBAC** (Zanzibar-style tuples) or **RBAC + explicit service-layer ownership/state checks**, returning `404` on cross-tenant access.

## Related Notes

- [[LLD/Voting System|Voting System]] — Concrete low-level design enforcing creator/admin-only visibility on archived polls and state-dependent vote permissions.
- [[Transaction Boundaries]] — Keeping authorization checks and atomic state mutations cleanly scoped inside the service layer.
- [[API]] & [[REST]] — HTTP status code semantics (`401`, `403`, `404`), idempotent methods, and API contract design.
- [[System_Design - HLD/Order Management System|Order Management System]] — Tenant- and user-scoped order APIs in distributed commerce architectures.
- [[System_Design - HLD/Collaborative Document Editor|Collaborative Document Editor]] — Real-world motivation for hierarchical ReBAC sharing permissions.
- [[System_Design - HLD/Rate Limiter|Rate Limiter]] — Complementing authorization at the API Gateway to throttle abuse and enumeration attempts.

## References & Useful Links

[^owasp-bola]: [OWASP API Security Top 10 (2023): API1 — Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization) — Official specification of BOLA (IDOR) attack patterns and object-level validation defenses.
[^owasp-bopla]: [OWASP API Security Top 10 (2023): API3 — Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization) — Covers Mass Assignment and Excessive Data Exposure, plus allowlisted schema/DTO defenses.
[^owasp-bfla]: [OWASP API Security Top 10 (2023): API5 — Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization) — Details privilege escalation on unprotected administrative and state-changing API endpoints.
[^zanzibar]: [Pang et al. (USENIX ATC '19): Zanzibar — Google's Consistent, Global Authorization System](https://www.usenix.org/conference/atc19/presentation/pang) — Seminal paper introducing relation-tuple ReBAC at global scale with external consistency.
