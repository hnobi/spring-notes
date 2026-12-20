# 05 — Keycloak and Spring Security

## 1. Responsibilities

Keycloak is an identity and access management server. It offers OAuth2/OIDC token issuance, user login, SSO, roles and identity federation. Spring Security is the enforcement layer in the application. Keycloak does not replace Spring's resource-level and tenant authorization.

| Concept | Meaning |
|---|---|
| Realm | Isolated identity / configuration domain |
| Client | Application registered with the issuer |
| User | Identity managed or federated by the issuer |
| Realm role | Role scoped to realm |
| Client role | Role scoped to a client |
| OAuth2 scope | Delegated access requested/granted |
| Access token | Credential presented to API |
| ID token | OIDC identity assertion intended for client |
| Refresh token | Used to request new access tokens |

OIDC adds identity/authentication to OAuth2. Do not send ID tokens as API access tokens.

## 2. Typical architecture

```mermaid
sequenceDiagram
    participant B as Browser application
    participant K as Keycloak
    participant A as Spring Boot API
    B->>K: Authorization request + PKCE challenge
    K->>B: Sign-in and authorization code
    B->>K: Exchange code + PKCE verifier
    K->>B: Access token (and other configured tokens)
    B->>A: Authorization Bearer access token
    A->>A: Validate signature, issuer, audience and time
    A->>A: Enforce roles and tenant permissions
    A-->>B: Response
```

For a browser public client, use authorization code with PKCE (S256) and exact redirect URI rules. No client secret belongs in frontend code. A confidential backend can authenticate to the token endpoint using securely held credentials. Avoid legacy implicit and password-grant flows.

## 3. Resource server configuration

Register the API/client and frontend client in Keycloak, configure redirect URIs, scopes and a suitable audience mapper; set up users and required roles. Exact UI labels vary by Keycloak version.

Issuer example:
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://identity.example.com/realms/events
          audiences: events-api
```

Issuer URI must match token issuer exactly. Configure required audience validation explicitly if your Boot version does not support the audiences property. Use HTTPS and trusted issuer metadata/JWKs. Do not disable signature or TLS validation.

```java
@Bean
SecurityFilterChain security(HttpSecurity http,
        JwtAuthenticationConverter jwtConverter) throws Exception {
    return http
        .csrf(csrf -> csrf.disable()) // only a bearer-header stateless API
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth ->
            oauth.jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter)))
        .build();
}
```

Add the resource-server dependency from chapter 03 and @EnableMethodSecurity for method access checks.

## 4. Extract Keycloak roles

Typical token shape if configured to include the relevant roles:

```json
{
  "sub": "user-123",
  "scope": "openid profile",
  "realm_access": { "roles": ["ADMIN", "USER"] },
  "resource_access": {
    "events-api": { "roles": ["payment:refund"] }
  }
}
```

Standard Spring converter handles scope/scp but not arbitrary nested Keycloak roles by default. Map trusted claims into GrantedAuthority explicitly:

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter();
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(jwt -> {
        Set<GrantedAuthority> authorities = new HashSet<>(scopes.convert(jwt));
        Map<String, Object> realm = jwt.getClaimAsMap("realm_access");
        if (realm != null && realm.get("roles") instanceof Collection<?> roles) {
            for (Object role : roles) {
                if (role instanceof String name) {
                    authorities.add(new SimpleGrantedAuthority("ROLE_" + name));
                }
            }
        }
        Map<String, Object> resources = jwt.getClaimAsMap("resource_access");
        if (resources != null
            && resources.get("events-api") instanceof Map<?, ?> client
            && client.get("roles") instanceof Collection<?> roles) {
            for (Object role : roles) {
                if (role instanceof String permission) {
                    authorities.add(new SimpleGrantedAuthority(permission));
                }
            }
        }
        return authorities;
    });
    return converter;
}
```

This illustrative mapping treats realm roles as ROLE_ authorities and one specifically configured API client's roles as permissions. Do not indiscriminately import roles intended for other clients. Configure and verify grant policies and audience.

```java
@PreAuthorize("hasRole('ADMIN')")
public void createEvent() {}

@PreAuthorize("hasAuthority('payment:refund')")
public void refundPayment(Long id) {}
```

## 5. Keycloak versus self-built JWT login

| Concern | Self-built | Keycloak |
|---|---|---|
| User verification | Implement and operate credential service | Identity server |
| Token issuance | Your authorization server/token service | Keycloak |
| SSO, MFA, federation | Must implement/configure | Configurable |
| API validation | Spring resource server | Spring resource server |
| Tenant/resource permissions | Application | Application (optionally backed by issuer policies) |

Use the built-in resource server JWT support with either trusted issuer. Keycloak is not required for JWT, but it can reduce the need to own identity infrastructure.

## 6. Refresh, logout and security

The client renews access tokens through the issuer, not by sending refresh tokens to business APIs. Use token storage suited to the client architecture. A browser-facing backend-for-frontend can keep tokens server-side with secure cookie-based session and CSRF defense. Access tokens already issued may remain valid until expiry after logout; design revocation and sensitive authorization around that behavior. Validate issuer, audience, expiry and signature, and test key rotation.

Use service accounts and client credentials for appropriate machine-to-machine flows, with limited scopes. Never put confidential-client secrets in a mobile or browser client. Keep organization membership checks current in the application database rather than relying on global roles.

Official references:
- https://www.keycloak.org/documentation
- https://www.keycloak.org/securing-apps/oidc-layers
- https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html
- https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html
