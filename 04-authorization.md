# 04 — Authorization in Spring Security

## 1. What authorization solves

Authentication answers who the caller is; authorization decides whether a caller may perform an action on a resource. A valid token does not confer unlimited access. For example: owners manage payouts, admins manage events, staff scan tickets, customers read their own orders.

Request → authentication → SecurityContext (principal + authorities) → authorization → allowed or access denied. Unauthenticated requests to a protected endpoint typically receive 401; authenticated callers without privileges typically receive 403.

## 2. GrantedAuthority, roles and permissions

```java
List<GrantedAuthority> authorities = List.of(
    new SimpleGrantedAuthority("ROLE_ADMIN"),
    new SimpleGrantedAuthority("payment:read"),
    new SimpleGrantedAuthority("payment:refund")
);
```

GrantedAuthority represents a privilege. Roles are usually groups of responsibilities, permissions individual operations. Both are strings in Spring's authority model; assigning an ADMIN role does not automatically grant arbitrary permissions.

| Check | Required authority (default role prefix) |
|---|---|
| hasRole("ADMIN") | ROLE_ADMIN |
| hasAuthority("ADMIN") | ADMIN |
| hasAuthority("ROLE_ADMIN") | ROLE_ADMIN |
| hasAuthority("payment:refund") | payment:refund |

## 3. Configuration and request-level security

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/auth/**").permitAll()
            .requestMatchers(HttpMethod.GET, "/api/events/**").permitAll()
            .requestMatchers(HttpMethod.POST, "/api/events/**")
                .hasAnyRole("OWNER", "ADMIN")
            .requestMatchers(HttpMethod.DELETE, "/api/events/**").hasRole("OWNER")
            .requestMatchers("/api/payments/**").hasAuthority("payment:read")
            .requestMatchers("/api/payouts/**").hasAuthority("payout:manage")
            .anyRequest().denyAll())
            .build();
    }
}
```

Add the selected authentication mechanism (e.g. JWT resource server). Rules must be evaluated in order: put specific paths before broader paths. Public GET event route is illustrative: do not expose private events, administrative records or sensitive details.

| Method | Purpose |
|---|---|
| permitAll | Public |
| authenticated | Authenticated user |
| denyAll | Deny every caller |
| hasRole / hasAnyRole | Role check |
| hasAuthority / hasAnyAuthority | Exact privilege check |
| access | Custom AuthorizationManager |

EnableMethodSecurity explicitly activates method security. Installing the Spring Security starter alone does not activate it.

## 4. Method-level authorization

```java
@Service
public class PaymentService {
    @PreAuthorize("hasAuthority('payment:refund')")
    public void refundPayment(Long paymentId) {
        // refund operation
    }
}
```

Spring AOP intercepts the call, evaluates the expression using the current Authentication and throws AccessDeniedException when authorization fails. The method is not invoked on a pre-authorization failure.

```java
@PreAuthorize("hasAnyRole('OWNER', 'ADMIN')")
public void createEvent() {}

@PreAuthorize("hasRole('ADMIN') and hasAuthority('payment:refund')")
public void refundPayment(Long paymentId) {}
```

Expressions use SpEL (Spring Expression Language). They can reference method parameters (#parameterName), authentication, principal, returnObject and beans (@beanName).

### Other annotations

- @Secured("ROLE_ADMIN"): simple checks; enable securedEnabled = true.
- @RolesAllowed({"ADMIN", "OWNER"}): Jakarta standard; enable jsr250Enabled = true.
- @PostAuthorize: checks the result after execution. Avoid using it for side-effectful operations such as refunding a payment.
- @PreFilter: filters a collection of inputs prior to invocation.
- @PostFilter: filters collection results. Prefer filtering large results in SQL.

```java
@PostAuthorize("returnObject.ownerId == authentication.name")
public Order findOrder(Long id) { return orders.findById(id).orElseThrow(); }

@PreFilter("filterObject.ownerId == authentication.name")
public void processOrders(List<Order> orders) { /* ... */ }

@PostFilter("filterObject.ownerId == authentication.name")
public List<Order> listOrders() { return orders.findAll(); }
```

Assume ownerId is the same string identifier as authentication.name, and returned/argument collections are compatible with filtering.

## 5. Database-backed role-based access control

```mermaid
erDiagram
  USER ||--o{ USER_ROLE : assigned
  ROLE ||--o{ USER_ROLE : grants
  ROLE ||--o{ ROLE_PERMISSION : includes
  PERMISSION ||--o{ ROLE_PERMISSION : identifies
```

```java
@Entity
@Table(name = "permissions")
class Permission {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;
    @Column(unique = true, nullable = false)
    String name;
}

@Entity
@Table(name = "roles")
class Role {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;
    @Column(unique = true, nullable = false)
    String name;

    @ManyToMany
    @JoinTable(name = "role_permissions",
        joinColumns = @JoinColumn(name = "role_id"),
        inverseJoinColumns = @JoinColumn(name = "permission_id"))
    Set<Permission> permissions = new HashSet<>();
}

@Entity
@Table(name = "users")
class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;
    String email;
    String passwordHash;

    @ManyToMany
    @JoinTable(name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id"))
    Set<Role> roles = new HashSet<>();
}
```

Enforce unique role/permission names and unique membership pairs at the database level; prefer explicit membership entity when metadata or tenant scope is needed.

In a UserDetails adapter:
```java
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    Set<GrantedAuthority> authorities = new HashSet<>();
    for (Role role : user.getRoles()) {
        authorities.add(new SimpleGrantedAuthority("ROLE_" + role.getName()));
        for (Permission p : role.getPermissions()) {
            authorities.add(new SimpleGrantedAuthority(p.getName()));
        }
    }
    return authorities;
}
```

Make roles and permissions available while persistence context is active via a deliberate fetch plan. Do not trigger unexpected lazy loading after session closure.

## 6. JWT authorities

Default resource-server handling converts scope/scp claims into SCOPE_ authorities. A custom trusted claim can be mapped instead:

```json
{
  "sub": "user-123",
  "authorities": ["ROLE_ADMIN", "payment:read", "payment:refund"]
}
```

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter authorities = new JwtGrantedAuthoritiesConverter();
    authorities.setAuthoritiesClaimName("authorities");
    authorities.setAuthorityPrefix("");
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(authorities);
    return converter;
}
```

Wire into SecurityFilterChain:

```java
.oauth2ResourceServer(oauth ->
    oauth.jwt(jwt -> jwt.jwtAuthenticationConverter(converter)))
```

The JWT issuer and audience must be trusted and validated (see authentication chapter). Token permissions can be stale until expiry; use appropriate short lifetimes or current-state checks for sensitive privileges.

See Keycloak chapter for nested realm roles and client roles.

## 7. Resource-level authorization

A customer changing /orders/125 to /orders/126 must not access someone else's order. This is broken object level authorization (BOLA/IDOR).

Option A: include trusted ownership in the query.

```java
public Order getOrder(Long id, String userId) {
    return orderRepository.findByIdAndOwnerId(id, userId)
        .orElseThrow(() -> new ResourceNotFoundException("Order not found"));
}
```

userId must come from authenticated identity, not user input. Returning not-found can avoid exposing object existence.

Option B: custom authorization bean.

```java
@Component("orderSecurity")
@RequiredArgsConstructor
class OrderSecurity {
    private final OrderRepository orders;
    public boolean isOwner(Long orderId, Authentication auth) {
        return orders.existsByIdAndOwnerId(orderId, auth.getName());
    }
}

@PreAuthorize("@orderSecurity.isOwner(#orderId, authentication)")
public Order getOrder(Long orderId) {
    return orderRepository.findById(orderId).orElseThrow();
}
```

Compile with -parameters for reliable parameter names or use explicit binding annotations. Where ownership can change, enforce access in the final data query as well; don't rely on a check-then-use race.

Only include a global admin bypass if explicit policy allows it.

## 8. Multi-tenant access

A user can be OWNER in organization A but STAFF in B, and not a member of C. A global ROLE_OWNER check does not express this. Ensure authenticated caller is a current, active member, has the organization-scoped permission and the resource belongs to that tenant.

```java
@Component("organizationSecurity")
@RequiredArgsConstructor
public class OrganizationSecurity {
    private final MembershipRepository memberships;

    public boolean hasPermission(Long organizationId, String permission,
                                 Authentication authentication) {
        return memberships.findByOrganizationIdAndUserIdAndStatus(
            organizationId, authentication.getName(), MembershipStatus.ACTIVE)
            .map(m -> m.getRole().getPermissions().stream()
                .anyMatch(p -> p.getName().equals(permission)))
            .orElse(false);
    }
}
```

```java
@PreAuthorize("""
    @organizationSecurity.hasPermission(
        #organizationId, 'payment:refund', authentication)
    """)
public void refundPayment(Long organizationId, Long paymentId) {
    Payment payment = paymentRepository
        .findByIdAndOrganizationId(paymentId, organizationId)
        .orElseThrow();
    // Perform validated refund
}
```

The scoped lookup prevents passing an authorized organization ID alongside a payment belonging to another organization. For sensitive writes, consider membership changes and resource-state races inside transaction and concurrency controls.

## 9. Composed annotations

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasAuthority('payment:refund')")
public @interface CanRefundPayment {}

@CanRefundPayment
public void refundPayment(Long id) {}
```

The meta-annotation improves readability but does not replace tenant checks.

## 10. Role hierarchy

```java
@Bean
static RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.fromHierarchy("""
        ROLE_SUPER_ADMIN > ROLE_ADMIN
        ROLE_ADMIN > ROLE_USER
        """);
}

@Bean
static MethodSecurityExpressionHandler methodSecurityExpressionHandler(
        RoleHierarchy roleHierarchy) {
    var handler = new DefaultMethodSecurityExpressionHandler();
    handler.setRoleHierarchy(roleHierarchy);
    return handler;
}
```

Hierarchy enables role inheritance for configured expression handling. Do not confuse it with organization membership.

## 11. Authenticated identity

```java
@GetMapping("/me")
String me(Authentication authentication) {
    return authentication.getName();
}

@GetMapping("/subject")
String subject(@AuthenticationPrincipal Jwt jwt) {
    return jwt.getSubject();
}
```

SecurityContextHolder.getContext().getAuthentication() also returns the current Authentication when available. Prefer explicit identity dependencies where practical. Do not trust identity headers without a verified gateway boundary.

## 12. Test authorization

Add spring-security-test (test scope). With MockMvc and method security enabled:
```java
@Test
@WithMockUser(authorities = "payment:refund")
void shouldAllowRefund() throws Exception {
    mockMvc.perform(post("/api/payments/1/refund").with(csrf()))
        .andExpect(status().isOk());
}

@Test
@WithMockUser(authorities = "payment:read")
void shouldRejectUnauthorizedRefund() throws Exception {
    mockMvc.perform(post("/api/payments/1/refund").with(csrf()))
        .andExpect(status().isForbidden());
}
```

Assume a fixture authorized to refund the target resource and an endpoint returning 200. Include cross-tenant, inactive membership, anonymous and wrong-role tests. Use jwt() test support for JWT-specific authority scenarios; separately test real decoder configuration.

## 13. Security pitfalls

- Forgetting @EnableMethodSecurity.
- Broad request matchers before specific rules.
- Using hasRole("ROLE_ADMIN") instead of hasRole("ADMIN").
- Authorization only in the frontend.
- Self-invocation bypasses proxy-based @PreAuthorize (see AOP chapter).
- Trusting IDs supplied by clients rather than authenticated identity.
- Loading objects without tenant constraints.
- Treating registered users as globally privileged.
- Long-lived tokens retaining outdated permissions.

RBAC groups responsibilities; permission-based access describes actions; ABAC evaluates attributes (approval limit, resource state); ReBAC evaluates relationships (membership); ownership-based policy protects individual objects. Combine these as required.

Official references:
- https://docs.spring.io/spring-security/reference/servlet/authorization/architecture.html
- https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html
- https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html
- https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html
