# Expected SAST issues: WebGoat (written before scanning, SC4)

| # | Issue | Where | ISO 27001 control(s) |
|---|---|---|---|
| 1 | SQL injection via string concatenation | src/main/java/org/owasp/webgoat/lessons/sqlinjection/** (for example advanced/SqlInjectionChallenge.java, advanced/SqlInjectionLesson6a.java) | A.8.28 Secure coding |
| 2 | Weak hashing (MD5) | src/main/java/org/owasp/webgoat/lessons/cryptography/HashingAssignment.java:39 | A.8.24 Use of cryptography |
| 3 | JWT key/claim misuse (kid header injection) | src/main/java/org/owasp/webgoat/lessons/jwt/claimmisuse/JWTHeaderKIDEndpoint.java | A.8.5 Secure authentication, A.8.24 |
| 4 | No account lockout on login | Spring Security config (container/WebSecurityConfig.java) | A.8.5 Secure authentication |
| 5 | Plain HTTP URLs, no TLS configured | src/main/resources/application-webgoat.properties:44,49 | A.8.24, A.8.20 (encryption in transit) |
| 6 | Insufficient security logging of auth failures | container login flow | A.8.15 Logging |
| 7 | Outdated or vulnerable dependencies (lessons rely on them on purpose) | pom.xml | A.8.8 Technical vulnerabilities |
