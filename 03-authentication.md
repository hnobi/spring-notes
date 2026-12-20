# 03 — Authentication and JWT

## 1. Authentication vs authorization

Authentication establishes identity; authorization decides actions. A protected resource usually returns 401 for missing/invalid authentication and 403 for insufficient permissions. A stateful server uses a session; a stateless bearer-token API authenticates each request with its token.

## 2. Spring Security concepts

| Component | Responsibility |
|---|---|
| SecurityFilterChain | Defines filters and HTTP security |
| Authentication | Principal, credentials, authorities and authenticated status |
| SecurityContextHolder | Access current request's SecurityContext |
| AuthenticationManager | Delegates credential verification |
| AuthenticationProvider | Supports a particular credential type |
| UserDetailsService | Loads a user by username |
| PasswordEncoder | Hashes passwords and verifies matches |
| JwtDecoder | Validates signed JWT claims and signature |

```mermaid
flowchart TD
 A[HTTP request] --> B[Security filter chain]
 B --> C[AuthenticationManager / provider]
 C --> D[Verify credentials or token]
 D --> E[Authentication in SecurityContext]
 E --> F[Authorization]
 F --> G[Controller / service]
```

UserDetailsService loads user records; it does not by itself authenticate a password. DaoAuthenticationProvider handles username/password with UserDetailsService and PasswordEncoder.

## 3. Password authentication

```java
@Configuration
class SecurityConfig {
    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
}
```

Hash passwords at registration with encoder.encode(rawPassword). Do not encrypt them reversibly or store plaintext. Use unique salts and an appropriate adaptive hash. Password matching is encoder.matches(raw, encoded); hashing twice and comparing strings will not work with random salts.

```java
@Service
@RequiredArgsConstructor
class CustomUserDetailsService implements UserDetailsService {
    private final UserRepository users;

    @Override
    public UserDetails loadUserByUsername(String email) {
        var user = users.findByEmail(email)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        return org.springframework.security.core.userdetails.User
            .withUsername(user.getEmail())
            .password(user.getPasswordHash())
            .authorities(user.getAuthorities())
            .disabled(!user.isActive())
            .build();
    }
}
```

The example assumes the application User exposes a list of authority strings. See the authorization chapter for mapping roles to granted authorities.

A login controller or service can authenticate credentials and issue a token:
```java
Authentication authenticated = authenticationManager.authenticate(
    UsernamePasswordAuthenticationToken.unauthenticated(
        request.email(), request.password()
    )
);
// Issue signed token with a trusted encoder/token service after successful authentication.
```

This is an illustrative custom login; rate-limit attempts, use generic errors to avoid account enumeration, implement secure account recovery and MFA as required. Never log credentials.

## 4. JWT structure

A JSON Web Token contains a header, payload and signature for common signed JWS tokens. Base64url is encoding, not encryption, so clients can read the claims. Example payload:

```json
{
    "sub": "user-123",
    "iss": "https://identity.example.com",
    "aud": "payments-api",
    "iat": 1760000000,
    "exp": 1760000900,
    "authorities": ["ROLE_ADMIN", "payment:read"]
}
```

sub = subject, iss = issuer, aud = intended recipient, iat = issuance time, exp = expiry. Signing protects integrity and authenticity, not confidentiality. Validate signature, algorithm, expiration, issuer, audience and any applicable not-before restrictions; don't just decode.

Access tokens should be bounded in lifetime and scope. A refresh token serves to obtain a new access token; it is not a substitute access token. Rotation/revocation and session security belong to the token issuer.

## 5. Two ways to validate incoming JWTs

### A — Custom OncePerRequestFilter

A custom filter can extract bearer credentials, validate via a trusted JWT verifier and populate SecurityContext. Conceptual flow:

```java
String header = request.getHeader("Authorization");
// Extract bearer token, verify token and permitted claims.
// Build Authentication only from verified identity and permissions.
// Create a fresh SecurityContext and set the verified Authentication.
// Delegate to filterChain.doFilter(request, response).
```

Do not accept malformed or unverified tokens; avoid overwriting existing authentication unexpectedly. Map invalid credentials to an authentication failure rather than silently treating them as trusted. Register custom filters in the correct filter chain position and avoid duplicate servlet registration.

JJWT is a library for signing and verifying JWTs. Its API depends on version. It does not replace Spring Security's filter chain or authorization checks. Prefer built-in resource server support unless you need custom behavior.

### B — Spring Security built-in OAuth2 Resource Server (preferred)

For an API accepting signed bearer tokens from an identity provider, use this starter:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://identity.example.com/realms/example
          audiences: payments-api
```

Use the audience property where supported by your Boot version; otherwise configure a JwtDecoder with a suitable audience validator in addition to the standard issuer/timestamp validators.

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http
        // Only for bearer-header API, not cookie-authenticated requests
        .csrf(csrf -> csrf.disable())
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
        .build();
}
```

Spring's BearerTokenAuthenticationFilter extracts credentials; JwtAuthenticationProvider uses JwtDecoder and JwtAuthenticationConverter to make an Authentication. There is no need for a hand-written OncePerRequestFilter in this approach.

The resource server validates tokens. It does not by itself issue them or provide OAuth2 authorization endpoints. Use a trusted identity provider or a deliberately configured authorization server.

## 6. Retrieving identity

```java
@GetMapping("/me")
String currentUser(@AuthenticationPrincipal Jwt jwt) {
    return jwt.getSubject();
}
```

Authentication.getName() commonly resolves to JWT sub by default; when using username/password authentication it may be the username. Keep a consistent identity mapping. In multiple issuers, identify users by issuer + subject, not email.

## 7. Production checks

- HTTPS, strong key management and rotation. Never store signing keys in source.
- Validate audience and issuer as well as signature; reject wrong-purpose tokens.
- Avoid sensitive claims and token logging.
- Authorization still must check resource access, not merely authentication.
- CSRF depends on credential transport: cookie-backed requests need suitable CSRF protection. CORS is a separate browser policy, not authorization.
- Use secure refresh handling, revocation strategy, expiration, and rate limiting.
- Integration-test missing, expired, malformed and wrong-audience tokens.

Official references:
- https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html
- https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/index.html
- https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html
- https://github.com/jwtk/jjwt
