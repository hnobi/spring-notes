# 02 — Aspect-Oriented Programming (AOP)

## 1. The problem

A payment service handles processPayment, refundPayment and cancelPayment. Other services handle customers and orders. Logging, timing, transaction handling and access checks recur in many services. Repeating them in each method mixes business logic with infrastructure concerns.

AOP separates these cross-cutting responsibilities. Spring's proxy-based @Transactional, @Cacheable, @Async and method security use interception infrastructure.

## 2. Setup

Spring Boot 3.x Maven:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

Spring Boot 4.x uses spring-boot-starter-aspectj. Spring Boot normally auto-configures proxying when the necessary dependencies are present. In standalone Spring configuration you may use @EnableAspectJAutoProxy.

## 3. Terminology

| Term | Meaning |
|---|---|
| Aspect | Module defining a cross-cutting concern |
| Advice | Code that executes at a selected point |
| Join point | A method execution in Spring AOP |
| Pointcut | Expression selecting eligible join points |
| Target | Original advised business object |
| Proxy | Object intercepting invocations |
| Weaving | Connecting aspects and targets |

```java
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint point) {
        System.out.println("Executing: " + point.getSignature().getName());
    }
}
```

@Aspect declares aspect definitions; @Component makes the class a Spring bean. @Aspect alone is not a bean registration annotation. The @Before method is advice; its expression is the pointcut. JoinPoint provides context such as getSignature(), getArgs(), getTarget() (original object) and getThis() (proxy).

## 4. Runtime proxy mechanism

```mermaid
flowchart TD
    A[Controller or other bean] --> P[Spring AOP proxy]
    P --> B[Before / around advice]
    B --> T[Target service method]
    T --> C[After / around advice]
    C --> D[Result or exception to caller]
```

The caller receives the proxied service through dependency injection. Conceptually the proxy invokes advice and delegates to the original business method. Compare this with NestJS interceptors, but Spring bean method interception is not limited to controllers.

## 5. Five kinds of advice

| Annotation | Execution |
|---|---|
| @Before | Before target |
| @After | On normal or exceptional exit (finally-like) |
| @AfterReturning | On normal return |
| @AfterThrowing | On exception escaping invocation |
| @Around | Wraps invocation; can control whether and how it proceeds |

Each example below belongs inside an aspect. Assume a configured SLF4J logger.

```java
@Before("execution(* com.example.service.PaymentService.*(..))")
public void before(JoinPoint point) {
    log.info("Start {}", point.getSignature().getName());
}

@After("execution(* com.example.service.PaymentService.*(..))")
public void after(JoinPoint point) {
    log.info("Finished {}", point.getSignature().getName());
}

@AfterReturning(pointcut = "execution(* com.example.service.PaymentService.*(..))",
                returning = "result")
public void success(JoinPoint point, Object result) {
    log.info("Success {}", point.getSignature().getName());
}

@AfterThrowing(pointcut = "execution(* com.example.service.PaymentService.*(..))",
               throwing = "failure")
public void failure(JoinPoint point, Throwable failure) {
    log.error("Failed {}", point.getSignature().getName(), failure);
}
```

AfterThrowing does not swallow the exception. AfterReturning can observe the return value. Avoid logging secret tokens, passwords or payment data.

### Around advice

```java
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;

@Around("execution(* com.example.service..*.*(..))")
public Object measure(ProceedingJoinPoint point) throws Throwable {
    long start = System.nanoTime();
    try {
        return point.proceed();
    } finally {
        double ms = (System.nanoTime() - start) / 1_000_000.0;
        log.info("{} took {} ms", point.getSignature().toShortString(), ms);
    }
}
```

ProceedingJoinPoint extends JoinPoint. proceed() continues the interceptor chain and reaches the target unless another interceptor short-circuits it. Not calling proceed() prevents the target execution, useful for cache hits but dangerous unintentionally. It can take replacement arguments; the advice can replace results. Prefer the least powerful advice that meets the requirement. Use finally for cleanup on success and failure.

## 6. Pointcut expressions

General form: execution(modifiers? return-type declaring-type? method-name(parameter-pattern) throws-pattern?)

```java
execution(* com.example.service.PaymentService.*(..))
```

First *: any return type. com.example.service: package. PaymentService: class. Second *: any method. ..: any number and types of arguments.

| Expression | Selects |
|---|---|
| execution(* com.example.service.PaymentService.processPayment(..)) | Specific method name on class |
| execution(* com.example.service.*.*(..)) | Direct service package |
| execution(* com.example.service..*.*(..)) | Service and subpackages |
| execution(public * com.example.service..*.*(..)) | Public methods |
| execution(* com.example.service..*.find*(..)) | Method names starting with find |
| execution(* com.example.service..*.*(String)) | One String argument |
| execution(* com.example.service..*.*()) | No arguments |

Other designators: within() matches declaring types; @annotation() matches annotated methods; @within() matches annotated types; args() matches runtime argument types; bean() matches Spring bean names; this() matches proxy types; target() matches target types.

Combine expressions with &&, || and !.

```java
@Before("""
    execution(* com.example.service..*.*(..))
    && !execution(* com.example.service..*.find*(..))
    """)
public void beforeNonFindMethods() {}
```

This excludes methods by name; it does NOT prove other methods write data.

## 7. Reusable pointcuts

```java
@Aspect
@Component
public class LoggingAspect {
    @Pointcut("execution(* com.example.service..*.*(..))")
    public void serviceMethods() {}

    @Before("serviceMethods()")
    public void beforeExecution() { log.info("Started"); }

    @AfterReturning("serviceMethods()")
    public void afterSuccess() { log.info("Succeeded"); }

    @AfterThrowing("serviceMethods()")
    public void afterFailure() { log.info("Failed"); }
}
```

The empty void method provides a name for the expression; its body is not the advice.

## 8. Custom annotations

```java
package com.example.annotation;
import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface TrackExecutionTime {}
```

@Target limits placement, @Retention(RUNTIME) makes metadata available at runtime. The annotation does not implement behavior itself.

```java
@Aspect
@Component
@Slf4j
public class PerformanceAspect {
    @Around("@annotation(com.example.annotation.TrackExecutionTime)")
    public Object track(ProceedingJoinPoint point) throws Throwable {
        long start = System.nanoTime();
        try {
            return point.proceed();
        } finally {
            log.info("{} took {} ms", point.getSignature().toShortString(),
                     (System.nanoTime() - start) / 1_000_000.0);
        }
    }
}

@Service
public class PaymentService {
    @TrackExecutionTime
    public String processPayment() {
        return "Payment successful";
    }
    public String getPaymentDetails() { return "Details"; }
}
```

Only processPayment matches this aspect. Lombok @Slf4j generates the logger; it is optional. For production metrics use Micrometer/observability rather than relying solely on logs. Audit and idempotency need explicit correctness guarantees, not merely annotations.

## 9. How @Transactional uses AOP

```java
@Transactional
public void transfer(Long from, Long to, BigDecimal amount) {
    debitWallet(from, amount);
    creditWallet(to, amount);
}
```

Transaction advice starts or joins a transaction according to propagation, invokes business logic, and completes the transaction according to outcome and rollback rules. By default unchecked exceptions and Error cause rollback; checked exceptions ordinarily do not unless configured. E.g. @Transactional(rollbackFor = Exception.class). An existing transaction may be owned by the caller. A real transfer must also preserve balance invariants under concurrency.

## 10. Proxy mechanisms

| Feature | JDK dynamic proxy | CGLIB |
|---|---|---|
| Basis | Interfaces | Generated subclass |
| Requires interface | Yes | No |
| Advises interface methods | Yes | Eligible methods |
| Final classes | Can proxy via interfaces | Cannot subclass |
| Boot default | No | Yes |

Spring Boot configures CGLIB by default. Set spring.aop.proxy-target-class=false to prefer interface proxies. Private and static methods aren't advised; final methods cannot be overridden by CGLIB. Constructor execution is not a Spring AOP join point. Manually constructed objects normally do not have Spring advice.

## 11. Self-invocation

```java
@Service
public class PaymentService {
    public void processPayment() {
        savePayment(); // direct this call
    }
    @Transactional
    public void savePayment() { /* write to database */ }
}
```

The internal call bypasses the proxy. It does not independently trigger the transactional advice; an already-active transaction might still exist.

Recommended solution:
```java
@Service
public class PaymentPersistenceService {
    @Transactional
    public void savePayment() { /* database operations */ }
}

@Service
@RequiredArgsConstructor
public class PaymentService {
    private final PaymentPersistenceService persistenceService;
    public void processPayment() {
        persistenceService.savePayment();
    }
}
```

Cross-bean calls traverse the injected proxy. The same issue affects @Cacheable, @Async, @PreAuthorize and custom proxy-based advice. Full AspectJ weaving differs from runtime Spring proxies.

## 12. Ordering

@Order(1) has higher precedence than @Order(2). For around advice the higher-priority advice enters first and exits last. Opposite exit ordering is important with caching, retry, transaction and audit advice. Don't assume an ordering across unrelated aspects unless configured and tested.

## 13. AOP versus other mechanisms

| Requirement | Prefer |
|---|---|
| Cross-cutting method logging | AOP |
| Transaction management | @Transactional |
| Caching | @Cacheable |
| Method authorization | Spring Security |
| HTTP request/response logging | Servlet Filter |
| MVC handler logic | HandlerInterceptor |
| REST exceptions | @RestControllerAdvice |
| Domain rules | Service/domain layer |

HTTP filters act before MVC dispatch; MVC interceptors wrap handler execution; AOP proxies intercept matching bean method invocations.

## Revision questions

1. Why does @Aspect need bean registration? To ensure Spring discovers and wires it.
2. Difference between join point and pointcut? Actual execution vs match criteria.
3. What if proceed() is omitted? Invocation does not continue.
4. Why is @Transactional ineffective on self-invocation? Proxy bypass.
5. How can we time exceptions too? Use finally in @Around.
6. How are two around aspects ordered? Precedence controls nesting.

Official references:
- https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html
- https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/pointcuts.html
- https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html
- https://docs.spring.io/spring-framework/reference/core/aop/proxying.html
- https://docs.spring.io/spring-boot/reference/features/aop.html
