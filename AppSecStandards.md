# Application Security Policies

This document outlines the mandatory application security policies based on the OWASP Application Security Verification Standard (ASVS) 5.0.

## V1 Encoding and Sanitization

### V1.1 Encoding and Sanitization Architecture
* **1.1.1:** Input shall be decoded or unescaped into a canonical form only once, only when expected, and before processing the input further.
* **1.1.2:** The application shall perform output encoding and escaping either as a final step before being used by the interpreter or by the interpreter itself.

### V1.2 Injection Prevention
* **1.2.1:** Output encoding for HTTP responses, HTML, or XML documents shall be relevant for the context required to avoid changing the message structure.
* **1.2.2:** When dynamically building URLs, untrusted data shall be encoded according to its context, and only safe URL protocols shall be permitted.
* **1.2.3:** Output encoding or escaping shall be used when dynamically building JavaScript content to avoid changing the message structure.
* **1.2.4:** Data selection or database queries shall use parameterized queries, ORMs, or entity frameworks to protect from injection attacks.
* **1.2.5:** The application shall protect against OS command injection by using parameterized OS queries or contextual command line output encoding.
* **1.2.6:** The application shall implement specific security controls to protect against LDAP injection vulnerabilities.
* **1.2.7:** The application shall protect against XPath injection attacks by using query parameterization or precompiled queries.
* **1.2.8:** LaTeX processors shall be configured securely, and an allowlist of commands shall be used to prevent LaTeX injection attacks.
* **1.2.9:** The application shall escape special characters in regular expressions to prevent them from being misinterpreted as metacharacters.
* **1.2.10:** The application shall protect against CSV and Formula Injection by following escaping rules defined in RFC 4180 and escaping special characters.

### V1.3 Sanitization
* **1.3.1:** All untrusted HTML input from WYSIWYG editors shall be sanitized using a well-known and secure HTML sanitization library.
* **1.3.2:** The application shall avoid the use of `eval()` or other dynamic code execution features; any user input included must be sanitized before execution.
* **1.3.3:** Data passed to a potentially dangerous context shall be sanitized beforehand to enforce safety measures.
* **1.3.4:** User-supplied SVG scriptable content shall be validated or sanitized to contain only safe tags and attributes.
* **1.3.5:** The application shall sanitize or disable user-supplied scriptable or expression template language content.
* **1.3.6:** The application shall protect against SSRF attacks by validating untrusted data against an allowlist and sanitizing dangerous characters.
* **1.3.7:** The application shall protect against template injection by preventing templates from being built on untrusted input, or by strictly sanitizing such input.
* **1.3.8:** The application shall sanitize untrusted input before use in JNDI queries, and JNDI shall be configured securely.
* **1.3.9:** The application shall sanitize content before it is sent to memcache to prevent injection attacks.
* **1.3.10:** Format strings that might resolve maliciously shall be sanitized before being processed.
* **1.3.11:** The application shall sanitize user input before passing it to mail systems to protect against SMTP/IMAP injection.
* **1.3.12:** Regular expressions shall be free from exponential backtracking elements, and untrusted input shall be sanitized to mitigate ReDoS.

### V1.4 Memory, String, and Unmanaged Code
* **1.4.1:** The application shall use memory-safe string handling, safer memory copy, and pointer arithmetic to prevent buffer/heap overflows.
* **1.4.2:** Sign, range, and input validation techniques shall be used to prevent integer overflows.
* **1.4.3:** Dynamically allocated memory shall be released, and references to freed memory shall be removed or set to null to prevent use-after-free vulnerabilities.

### V1.5 Safe Deserialization
* **1.5.1:** XML parsers shall be configured to use a restrictive configuration, disabling unsafe features like resolving external entities (XXE).
* **1.5.2:** Deserialization of untrusted data shall enforce safe input handling, such as using an allowlist of object types.
* **1.5.3:** Different parsers used for the same data type shall perform parsing consistently and use the same character encoding mechanism.

## V2 Validation and Business Logic

### V2.1 Validation and Business Logic Documentation
* **2.1.1:** The application's documentation shall define input validation rules for checking data items against an expected structure.
* **2.1.2:** The documentation shall define how to validate the logical and contextual consistency of combined data items.
* **2.1.3:** Expectations for business logic limits and validations shall be documented per-user and globally.

### V2.2 Input Validation
* **2.2.1:** Input shall be validated to enforce business or functional expectations using positive validation (allowlists) or structural checks.
* **2.2.2:** The application shall enforce input validation at a trusted service layer; client-side validation shall not be relied upon for security.
* **2.2.3:** The application shall ensure combinations of related data items are logically reasonable according to predefined rules.

### V2.3 Business Logic Security
* **2.3.1:** The application shall strictly process business logic flows in the expected sequential order without skipping steps.
* **2.3.2:** Business logic limits shall be implemented per documentation to avoid exploitation of logic flaws.
* **2.3.3:** Transactions shall be used at the business logic level to ensure operations succeed entirely or roll back fully.
* **2.3.4:** Business logic locking mechanisms shall be used to ensure limited quantity resources cannot be double-booked.
* **2.3.5:** High-value business logic flows shall require multi-user approval to prevent unauthorized actions.

### V2.4 Anti-automation
* **2.4.1:** Anti-automation controls shall be in place to protect against excessive calls that lead to resource exhaustion or denial-of-service.
* **2.4.2:** Business logic flows shall require realistic human timing to prevent excessively rapid transaction submissions.

## V3 Web Frontend Security

### V3.1 Web Frontend Security Documentation
* **3.1.1:** Documentation shall state the expected security features browsers must support and define application behavior if features are absent.

### V3.2 Unintended Content Interpretation
* **3.2.1:** Security controls shall be in place to prevent browsers from rendering content in HTTP responses in an incorrect context.
* **3.2.2:** Content intended to be displayed as text shall be handled using safe rendering functions to prevent unintended execution.
* **3.2.3:** The application shall avoid DOM clobbering by employing explicit variable declarations and strict type checking.

### V3.3 Cookie Setup
* **3.3.1:** Cookies shall have the `Secure` attribute set, and appropriate `__Host-` or `__Secure-` prefixes shall be used.
* **3.3.2:** The `SameSite` attribute shall be configured according to the cookie's purpose to limit CSRF exposure.
* **3.3.3:** Cookies shall use the `__Host-` prefix unless explicitly designed to be shared across hosts.
* **3.3.4:** Session tokens and cookies not meant for client-side scripts shall have the `HttpOnly` attribute set.
* **3.3.5:** The combined cookie name and value length shall not exceed 4096 bytes.

### V3.4 Browser Security Mechanism Headers
* **3.4.1:** A `Strict-Transport-Security` header shall be included on all responses with a maximum age of at least 1 year.
* **3.4.2:** The CORS `Access-Control-Allow-Origin` header shall use a fixed value or strictly validate the `Origin` against an allowlist.
* **3.4.3:** HTTP responses shall include a `Content-Security-Policy` header to ensure only trusted content is executed.
* **3.4.4:** All HTTP responses shall contain an `X-Content-Type-Options: nosniff` header.
* **3.4.5:** The application shall set a referrer policy to prevent leakage of sensitive data via the `Referer` header.
* **3.4.6:** The CSP `frame-ancestors` directive shall be used to ensure the application cannot be embedded inappropriately.
* **3.4.7:** The CSP header shall specify a location to report violations.
* **3.4.8:** Responses initiating document rendering shall include the `Cross-Origin-Opener-Policy` header.

### V3.5 Browser Origin Separation
* **3.5.1:** Cross-origin requests to sensitive functionality shall be validated using anti-forgery tokens or non-safelisted headers.
* **3.5.2:** When relying on CORS preflight, it shall not be possible to call sensitive functionality without triggering a preflight request.
* **3.5.3:** HTTP requests to sensitive functionality shall use appropriate HTTP methods (e.g., POST, PUT) and not "safe" methods like GET.
* **3.5.4:** Separate applications shall be hosted on different hostnames to leverage same-origin policy restrictions.
* **3.5.5:** Messages received by `postMessage` shall be discarded if the origin is not trusted or syntax is invalid.
* **3.5.6:** JSONP functionality shall not be enabled anywhere to avoid XSSI attacks.
* **3.5.7:** Data requiring authorization shall not be included in script resource responses.
* **3.5.8:** Authenticated resources shall be loaded securely using `Sec-Fetch-*` validation or `Cross-Origin-Resource-Policy` headers.

### V3.6 External Resource Integrity
* **3.6.1:** Client-side assets hosted externally shall use Subresource Integrity (SRI) to validate asset integrity.

### V3.7 Other Browser Security Considerations
* **3.7.1:** The application shall only use supported and secure client-side technologies (no Flash, ActiveX, etc.).
* **3.7.2:** Automatic redirects to external domains shall only occur if the destination is on an allowlist.
* **3.7.3:** The application shall notify users when redirecting to an external URL, offering an option to cancel.
* **3.7.4:** The application's top-level domain shall be added to the public HSTS preload list.
* **3.7.5:** The application shall behave as documented if the browser does not support expected security features.

## V4 API and Web Service

### V4.1 Generic Web Service Security
* **4.1.1:** Every HTTP response with a body shall contain a `Content-Type` header matching the actual content, including safe charset encoding.
* **4.1.2:** Only user-facing endpoints shall automatically redirect from HTTP to HTTPS; API endpoints shall not implement transparent redirects.
* **4.1.3:** HTTP headers used by the application and set by intermediaries (e.g., `X-Real-IP`) shall not be overridden by the end-user.
* **4.1.4:** Only explicitly supported HTTP methods shall be accepted by the API.
* **4.1.5:** Per-message digital signatures shall be used for highly sensitive transactions.

### V4.2 HTTP Message Structure Validation
* **4.2.1:** All components shall determine HTTP message boundaries using the appropriate mechanism for the HTTP version to prevent request smuggling.
* **4.2.2:** When generating HTTP messages, the `Content-Length` header shall not conflict with the actual content length.
* **4.2.3:** The application shall not send or accept HTTP/2 or HTTP/3 messages with connection-specific headers like `Transfer-Encoding`.
* **4.2.4:** The application shall only accept HTTP/2 and HTTP/3 requests where header values do not contain CR/LF sequences.
* **4.2.5:** The application shall validate and sanitize data to avoid creating URIs or request headers that are too long for receiving components.

### V4.3 GraphQL
* **4.3.1:** GraphQL endpoints shall use query allowlisting, depth limiting, or cost analysis to prevent DoS.
* **4.3.2:** GraphQL introspection queries shall be disabled in the production environment unless explicitly required.

### V4.4 WebSocket
* **4.4.1:** WebSocket over TLS (WSS) shall be used for all WebSocket connections.
* **4.4.2:** During the initial handshake, the `Origin` header shall be checked against a list of allowed origins.
* **4.4.3:** Dedicated session management tokens complying with session security requirements shall be used for WebSockets.
* **4.4.4:** Dedicated WebSocket tokens shall be obtained through an already authenticated HTTPS session.

## V5 File Handling

### V5.1 File Handling Documentation
* **5.1.1:** Documentation shall define permitted file types, expected extensions, maximum size, and safe handling procedures.

### V5.2 File Upload and Content
* **5.2.1:** The application shall only accept files of a size it can process without causing denial of service.
* **5.2.2:** Uploaded files shall be validated to ensure the extension matches expected types and contents correspond to the extension (e.g., checking magic bytes).
* **5.2.3:** Compressed files shall be checked against maximum allowed uncompressed size and file counts before decompression.
* **5.2.4:** File size quotas and maximum file counts per user shall be enforced.
* **5.2.5:** The application shall not allow uploading compressed files containing symlinks unless specifically required and restricted via an allowlist.
* **5.2.6:** Uploaded images shall be rejected if their pixel size exceeds the maximum allowed to prevent pixel flood attacks.

### V5.3 File Storage
* **5.3.1:** Uploaded files stored in a public folder shall not be executed as server-side program code when accessed.
* **5.3.2:** File paths shall be constructed using internally generated data; if user input is required, strict validation and sanitization shall be applied.
* **5.3.3:** Server-side file processing shall ignore user-provided path information to prevent path traversal and zip slip vulnerabilities.

### V5.4 File Download
* **5.4.1:** The application shall validate user-submitted filenames and specify the filename in the `Content-Disposition` header.
* **5.4.2:** File names served in responses shall be encoded or sanitized to preserve structure and prevent injection.
* **5.4.3:** Files obtained from untrusted sources shall be scanned by antivirus software before being served.

## V6 Authentication

### V6.1 Authentication Documentation
* **6.1.1:** Documentation shall define controls (rate limiting, anti-automation) protecting against brute force and credential stuffing.
* **6.1.2:** A list of context-specific words shall be documented to prevent their use in passwords.
* **6.1.3:** All multiple authentication pathways and their consistent security controls shall be documented.

### V6.2 Password Security
* **6.2.1:** User set passwords shall be at least 8 characters in length.
* **6.2.2:** Users shall be able to change their password.
* **6.2.3:** Password change functionality shall require the user's current and new password.
* **6.2.4:** Passwords shall be checked against an available set of the top 3000 breached/common passwords.
* **6.2.5:** Passwords of any composition shall be permitted without restrictive character rules.
* **6.2.6:** Password input fields shall use `type=password` to mask entry.
* **6.2.7:** Paste functionality and external password managers shall be permitted.
* **6.2.8:** The application shall verify the password exactly as received without truncation or case transformation.
* **6.2.9:** Passwords of at least 64 characters shall be permitted.
* **6.2.10:** Passwords shall stay valid until compromised or rotated; periodic credential rotation shall not be required.
* **6.2.11:** The documented list of context-specific words shall be used to prevent easy-to-guess passwords.
* **6.2.12:** Passwords submitted during registration or change shall be checked against a set of breached passwords.

### V6.3 General Authentication Security
* **6.3.1:** Controls to prevent credential stuffing and brute force shall be implemented per documentation.
* **6.3.2:** Default user accounts shall be disabled or not present.
* **6.3.3:** Multi-factor authentication (MFA) or combined single-factor mechanisms shall be required for application access.
* **6.3.4:** All authentication pathways shall enforce security controls and authentication strength consistently.
* **6.3.5:** Users shall be notified of suspicious authentication attempts.
* **6.3.6:** Email shall not be used as a single-factor or multi-factor authentication mechanism.
* **6.3.7:** Users shall be notified after updates to authentication details.
* **6.3.8:** Valid users shall not be deducible from failed authentication challenges or account recovery responses.

### V6.4 Authentication Factor Lifecycle and Recovery
* **6.4.1:** Initial passwords or activation codes shall be randomly generated, adhere to policy, and expire shortly after use.
* **6.4.2:** Password hints and knowledge-based authentication (secret questions) shall not be present.
* **6.4.3:** Password reset processes shall not bypass enabled MFA mechanisms.
* **6.4.4:** If an MFA factor is lost, identity proofing shall be performed at the same level as enrollment.
* **6.4.5:** Renewal instructions for expiring authentication mechanisms shall be sent with sufficient time.
* **6.4.6:** Administrators shall be able to initiate a reset but shall not be able to choose the user's new password.

### V6.5 General Multi-factor authentication requirements
* **6.5.1:** Lookup secrets, out-of-band codes, and TOTPs shall only be usable once.
* **6.5.2:** Lookup secrets with less than 112 bits of entropy shall be stored hashed with a salt.
* **6.5.3:** OTP seeds and out-of-band codes shall be generated using a CSPRNG.
* **6.5.4:** Lookup secrets and out-of-band codes shall have a minimum of 20 bits of entropy.
* **6.5.5:** Out-of-band codes and TOTPs shall have a strict defined lifetime (e.g., 10 mins for OOB, 30 seconds for TOTP).
* **6.5.6:** Any authentication factor shall be capable of being revoked.
* **6.5.7:** Biometrics shall only be used as a secondary factor.
* **6.5.8:** TOTPs shall be checked based on a trusted server time source.

### V6.6 Out-of-Band authentication mechanisms
* **6.6.1:** PSTN/SMS authentication shall only be offered if the number is validated, stronger methods are offered, and users are warned of risks.
* **6.6.2:** Out-of-band codes shall be securely bound to the original authentication request.
* **6.6.3:** Code-based out-of-band authentication shall be protected against brute-force attacks via rate limiting.
* **6.6.4:** Where push notifications are used, rate limiting or number matching shall prevent push bombing attacks.

### V6.7 Cryptographic authentication mechanism
* **6.7.1:** Certificates used to verify cryptographic assertions shall be protected from modification.
* **6.7.2:** The challenge nonce shall be at least 64 bits in length and statistically unique.

### V6.8 Authentication with an Identity Provider
* **6.8.1:** The user's identity shall not be able to be spoofed via another supported Identity Provider.
* **6.8.2:** The presence and integrity of digital signatures on authentication assertions shall always be validated.
* **6.8.3:** SAML assertions shall be uniquely processed and used only once within their validity period.
* **6.8.4:** The application shall verify specific authentication constraints (strength, recentness) using information returned by the IdP.

## V7 Session Management

### V7.1 Session Management Documentation
* **7.1.1:** The session inactivity timeout and absolute maximum session lifetime shall be documented.
* **7.1.2:** Documentation shall define the allowed number of concurrent sessions and behavior when the limit is reached.
* **7.1.3:** All systems managing federated user sessions shall be documented alongside controls coordinating session lifetimes.

### V7.2 Fundamental Session Management Security
* **7.2.1:** The application shall perform all session token verification using a trusted backend service.
* **7.2.2:** The application shall use dynamically generated self-contained or reference tokens for session management.
* **7.2.3:** Reference tokens shall be unique, generated via CSPRNG, and possess at least 128 bits of entropy.
* **7.2.4:** The application shall generate a new session token upon user authentication and terminate the previous token.

### V7.3 Session Timeout
* **7.3.1:** An inactivity timeout shall enforce re-authentication according to documented risk analysis.
* **7.3.2:** An absolute maximum session lifetime shall enforce re-authentication according to documented risk analysis.

### V7.4 Session Termination
* **7.4.1:** Upon logout or expiration, the application shall disallow any further use of the session.
* **7.4.2:** The application shall terminate all active sessions when a user account is disabled or deleted.
* **7.4.3:** The application shall optionally terminate all other active sessions after changing authentication factors.
* **7.4.4:** All authenticated pages shall provide easy and visible access to logout functionality.
* **7.4.5:** Administrators shall be able to terminate active sessions for individual or all users.

### V7.5 Defenses Against Session Abuse
* **7.5.1:** Full re-authentication shall be required before modifying sensitive account attributes affecting authentication.
* **7.5.2:** Users shall be able to view and terminate their currently active sessions.
* **7.5.3:** The application shall require secondary verification before performing highly sensitive transactions.

### V7.6 Federated Re-authentication
* **7.6.1:** Session lifetime and termination between RPs and IdPs shall require re-authentication as documented.
* **7.6.2:** Creation of a federated session shall require user consent or explicit action.

## V8 Authorization

### V8.1 Authorization Documentation
* **8.1.1:** Authorization documentation shall define rules restricting function-level and data-specific access.
* **8.1.2:** Documentation shall define rules for field-level access restrictions based on permissions and attributes.
* **8.1.3:** Environmental and contextual attributes used for security decisions shall be defined.
* **8.1.4:** Documentation shall define how environmental factors are used in decision-making alongside standard authorization.

### V8.2 General Authorization Design
* **8.2.1:** Function-level access shall be restricted to consumers with explicit permissions.
* **8.2.2:** Data-specific access shall be restricted to authorized consumers to mitigate IDOR and BOLA vulnerabilities.
* **8.2.3:** Field-level access shall be restricted to authorized consumers to mitigate BOPLA vulnerabilities.
* **8.2.4:** Adaptive security controls based on environmental context shall be applied to authorization decisions.

### V8.3 Operation Level Authorization
* **8.3.1:** Authorization rules shall be enforced at a trusted service layer and shall not rely on untrusted client-side controls.
* **8.3.2:** Changes to authorization values shall be applied immediately, with mitigating controls if self-contained tokens are used.
* **8.3.3:** Access to objects shall be based on the originating subject's permissions, not intermediary service permissions.

### V8.4 Other Authorization Considerations
* **8.4.1:** Multi-tenant applications shall enforce cross-tenant controls to isolate consumer operations.
* **8.4.2:** Access to administrative interfaces shall incorporate multiple layers of security and contextual risk analysis.

## V9 Self-contained Tokens

### V9.1 Token source and integrity
* **9.1.1:** Self-contained tokens shall be validated using their digital signature or MAC to protect against tampering.
* **9.1.2:** Only allowed algorithms shall be used to create and verify tokens; the 'None' algorithm shall be rejected.
* **9.1.3:** Key material used to validate tokens shall come from trusted, pre-configured sources.

### V9.2 Token content
* **9.2.1:** Token contents shall only be accepted if the verification time falls within the token's validity time span (`nbf`, `exp`).
* **9.2.2:** The receiving service shall validate that the token is of the correct type for the intended purpose.
* **9.2.3:** The service shall only accept tokens intended for use with that specific service (audience / `aud`).
* **9.2.4:** Tokens issued by the same private key for different audiences shall contain strict audience restrictions.

## V10 OAuth and OIDC

### V10.1 Generic OAuth and OIDC Security
* **10.1.1:** Tokens shall only be sent to components that strictly require them.
* **10.1.2:** The client shall only accept values from the AS if they result from an authorization flow initiated by the same user agent session.

### V10.2 OAuth Client
* **10.2.1:** The OAuth client shall implement protection against CSRF triggering token requests using PKCE or `state` parameters.
* **10.2.2:** The OAuth client shall implement defenses against mix-up attacks if interacting with multiple authorization servers.
* **10.2.3:** The OAuth client shall only request the minimum required scopes from the authorization server.

### V10.3 OAuth Resource Server
* **10.3.1:** The resource server shall only accept access tokens intended for its specific audience.
* **10.3.2:** The resource server shall enforce authorization decisions based on token claims.
* **10.3.3:** The resource server shall uniquely identify users via claims that cannot be reassigned (e.g., `iss` and `sub`).
* **10.3.4:** The resource server shall verify that the access token satisfies specific authentication strength constraints.
* **10.3.5:** The resource server shall prevent stolen token usage by requiring sender-constrained access tokens (mTLS or DPoP).

### V10.4 OAuth Authorization Server
* **10.4.1:** The AS shall validate redirect URIs based on a client-specific allowlist using exact string comparison.
* **10.4.2:** Authorization codes shall only be usable once; reuse shall trigger token revocation.
* **10.4.3:** Authorization codes shall be short-lived.
* **10.4.4:** The AS shall restrict clients to necessary grant types; implicit and password grants shall not be used.
* **10.4.5:** The AS shall mitigate refresh token replay attacks using sender-constrained tokens or strict refresh token rotation.
* **10.4.6:** The AS shall mandate PKCE for the code grant flow.
* **10.4.7:** Unauthenticated dynamic client registration shall be mitigated against malicious applications.
* **10.4.8:** Refresh tokens shall enforce an absolute expiration time.
* **10.4.9:** Tokens shall be revocable by authorized users.
* **10.4.10:** Confidential clients shall be properly authenticated for backchannel requests.
* **10.4.11:** The AS shall only assign the required scopes to the OAuth client.
* **10.4.12:** The AS shall restrict clients to expected `response_mode` values.
* **10.4.13:** The `code` grant type shall be used alongside pushed authorization requests (PAR).
* **10.4.14:** The AS shall issue only sender-constrained access tokens.
* **10.4.15:** The AS shall ensure `authorization_details` parameter values are secured from tampering via PAR or JAR.
* **10.4.16:** The AS shall require strong client authentication methods for confidential clients.

### V10.5 OIDC Client
* **10.5.1:** The relying party shall mitigate ID Token replay attacks using `nonce` claims.
* **10.5.2:** The client shall uniquely identify users from `sub` claims.
* **10.5.3:** The client shall reject impersonation attempts by strictly matching the AS metadata issuer URL.
* **10.5.4:** The client shall validate that the ID Token `aud` claim matches the `client_id`.
* **10.5.5:** OIDC back-channel logouts shall validate the logout token type, claims, and absent nonces.

### V10.6 OpenID Provider
* **10.6.1:** The OP shall only allow modern response modes; implicit `token` flow shall not be used.
* **10.6.2:** The OP shall mitigate forced logout DoS by requiring user confirmation or validating `id_token_hint`.

### V10.7 Consent Management
* **10.7.1:** The AS shall ensure explicit user consent for authorization requests if the client identity is unassured.
* **10.7.2:** The AS shall present sufficient, clear information about what is being consented to.
* **10.7.3:** Users shall be able to review, modify, and revoke granted consents.

## V11 Cryptography

### V11.1 Cryptographic Inventory and Documentation
* **11.1.1:** A documented policy for key management and lifecycle (e.g., NIST SP 800-57) shall be maintained.
* **11.1.2:** A cryptographic inventory shall be updated regularly, detailing all algorithms, keys, and certificates.
* **11.1.3:** Cryptographic discovery mechanisms shall be employed to identify all instances of cryptography in the system.
* **11.1.4:** The cryptographic inventory shall include a migration plan to new standards, such as post-quantum cryptography.

### V11.2 Secure Cryptography Implementation
* **11.2.1:** Industry-validated implementations shall be used for all cryptographic operations.
* **11.2.2:** The application shall be designed with crypto agility to seamlessly swap or upgrade algorithms and keys.
* **11.2.3:** Cryptographic primitives shall utilize a minimum of 128 bits of security.
* **11.2.4:** Cryptographic operations shall be constant-time to avoid leaking information.
* **11.2.5:** Cryptographic modules shall fail securely without enabling padding oracle or similar attacks.

### V11.3 Encryption Algorithms
* **11.3.1:** Insecure block modes (e.g., ECB) and weak padding schemes shall not be used.
* **11.3.2:** Only approved ciphers and modes (e.g., AES with GCM) shall be used.
* **11.3.3:** Encrypted data shall be protected from unauthorized modification using authenticated encryption.
* **11.3.4:** Nonces and IVs shall not be reused for more than one encryption key and data pair.
* **11.3.5:** Combinations of encryption and MAC algorithms shall operate in encrypt-then-MAC mode.

### V11.4 Hashing and Hash-based Functions
* **11.4.1:** Only approved hash functions shall be used; disallowed algorithms like MD5 shall not be used.
* **11.4.2:** Passwords shall be stored using an approved, computationally intensive key derivation function.
* **11.4.3:** Hash functions for data authentication shall be collision-resistant with appropriate bit-lengths.
* **11.4.4:** The application shall use approved key stretching parameters when deriving keys from passwords.

### V11.5 Random Values
* **11.5.1:** Random numbers and strings shall be generated using a CSPRNG with at least 128 bits of entropy.
* **11.5.2:** Random number generation mechanisms shall function securely even under heavy demand.

### V11.6 Public Key Cryptography
* **11.6.1:** Approved algorithms shall be used for key generation, seeding, and digital signature generation.
* **11.6.2:** Approved cryptographic algorithms with secure parameters shall be used for key exchange mechanisms.

### V11.7 In-Use Data Cryptography
* **11.7.1:** Full memory encryption shall be in use to protect sensitive data while being processed.
* **11.7.2:** Data minimization shall be enforced, and data shall be encrypted immediately after use.

## V12 Secure Communication

### V12.1 General TLS Security Guidance
* **12.1.1:** Only the latest recommended versions of the TLS protocol (TLS 1.2 and TLS 1.3) shall be enabled.
* **12.1.2:** Only recommended cipher suites shall be enabled; forward secrecy shall be preferred.
* **12.1.3:** mTLS client certificates shall be validated as trusted before authentication use.
* **12.1.4:** Proper certification revocation mechanisms, like OCSP Stapling, shall be enabled.
* **12.1.5:** Encrypted Client Hello (ECH) shall be enabled to prevent exposure of sensitive metadata like SNI.

### V12.2 HTTPS Communication with External Facing Services
* **12.2.1:** TLS shall be used for all external connections without falling back to insecure communication.
* **12.2.2:** External facing services shall use publicly trusted TLS certificates.

### V12.3 General Service to Service Communication Security
* **12.3.1:** Encrypted protocols (TLS) shall be used for all inbound/outbound application connections.
* **12.3.2:** TLS clients shall validate certificates received before communicating with servers.
* **12.3.3:** TLS or equivalent transport encryption shall secure all connectivity between internal services.
* **12.3.4:** TLS connections between internal services shall use trusted or strictly defined self-signed certificates.
* **12.3.5:** Intra-service communications shall use strong authentication (e.g., mTLS) to verify endpoint identity.

## V13 Configuration

### V13.1 Configuration Documentation
* **13.1.1:** All communication needs, including required external services, shall be fully documented.
* **13.1.2:** Concurrent connection limits and fallback behaviors shall be documented for external services.
* **13.1.3:** Resource-management strategies, timeouts, and retry logic shall be documented.
* **13.1.4:** Critical security secrets and their rotation schedules shall be documented.

### V13.2 Backend Communication Configuration
* **13.2.1:** Communications between backend components shall be authenticated using short-term tokens or certificates.
* **13.2.2:** Backend communications shall operate with least-privilege accounts.
* **13.2.3:** Service authentication credentials shall not use default values.
* **13.2.4:** Allowlists shall define permitted external resources for outbound requests.
* **13.2.5:** The server shall be configured with an allowlist restricting outbound data loading.
* **13.2.6:** Connected separate services shall enforce documented configurations for parallel connections and timeouts.

### V13.3 Secret Management
* **13.3.1:** A secrets management solution (e.g., key vault) shall be used to store secrets; secrets shall not exist in source code.
* **13.3.2:** Access to secrets shall adhere strictly to the principle of least privilege.
* **13.3.3:** Cryptographic operations shall occur within an isolated security module.
* **13.3.4:** Secrets shall be configured to expire and automatically rotate per documentation.

### V13.4 Unintended Information Leakage
* **13.4.1:** Source control metadata (`.git`, `.svn`) shall not be deployed or accessible externally.
* **13.4.2:** Debug modes shall be disabled for all components in production environments.
* **13.4.3:** Web servers shall not expose directory listings.
* **13.4.4:** The HTTP `TRACE` method shall not be supported in production.
* **13.4.5:** Internal documentation and monitoring endpoints shall not be exposed unintentionally.
* **13.4.6:** Detailed version information of backend components shall not be exposed.
* **13.4.7:** The web tier shall be configured to serve only specific file extensions to prevent code leakage.

## V14 Data Protection

### V14.1 Data Protection Documentation
* **14.1.1:** All sensitive data shall be identified and classified into specific protection levels.
* **14.1.2:** Each sensitive data level shall have a documented set of technical protection requirements.

### V14.2 General Data Protection
* **14.2.1:** Sensitive data shall only be sent via the HTTP message body or headers, not in the URL or query string.
* **14.2.2:** The application shall prevent sensitive data caching in server components and securely purge it after use.
* **14.2.3:** Sensitive data shall not be sent to untrusted third-party trackers.
* **14.2.4:** Controls around data encryption, retention, and access shall be enforced as defined by its protection level.
* **14.2.5:** Caching mechanisms shall prevent Web Cache Deception attacks by strict configuration.
* **14.2.6:** The application shall only return the minimum required sensitive data and apply data masking where appropriate.
* **14.2.7:** Sensitive data shall adhere to retention classifications and be deleted securely when outdated.
* **14.2.8:** Sensitive metadata shall be scrubbed from user-submitted files unless explicitly consented.

### V14.3 Client-side Data Protection
* **14.3.1:** Authenticated data shall be cleared from client storage after session termination.
* **14.3.2:** Anti-caching HTTP headers shall be configured so browsers do not store sensitive data.
* **14.3.3:** Data stored in browser storage shall not contain sensitive data (excluding secure session tokens).

## V15 Secure Coding and Architecture

### V15.1 Secure Coding and Architecture Documentation
* **15.1.1:** Documentation shall define remediation timeframes for updating vulnerable third-party components.
* **15.1.2:** An SBOM or inventory catalog shall be maintained for all third-party libraries.
* **15.1.3:** Documentation shall define defenses for functionality that is excessively time-consuming or resource-demanding.
* **15.1.4:** The application documentation shall highlight risky third-party libraries.
* **15.1.5:** The application documentation shall highlight areas where dangerous functionality is employed.

### V15.2 Security Architecture and Dependencies
* **15.2.1:** The application shall only use components that comply with documented update timeframes.
* **15.2.2:** Defenses against resource exhaustion DoS shall be implemented according to documented strategies.
* **15.2.3:** Production environments shall strip out unnecessary features, test code, and sample snippets.
* **15.2.4:** Dependency inclusion shall be verified from trusted repositories to prevent dependency confusion attacks.
* **15.2.5:** Sandboxing, containerization, or network isolation shall be used to restrict areas with dangerous functionality.

### V15.3 Defensive Coding
* **15.3.1:** The application shall only return the explicitly required subset of fields from data objects.
* **15.3.2:** Backend calls to external URLs shall be configured not to follow redirects unless explicitly intended.
* **15.3.3:** The application shall restrict allowed fields to prevent mass assignment vulnerabilities.
* **15.3.4:** Middleware components shall securely transfer the user's original IP address via trusted headers.
* **15.3.5:** Strict type checking and equality comparators shall be utilized to prevent type juggling.
* **15.3.6:** JavaScript code shall utilize constructs like `Set()` or `Map()` to prevent prototype pollution.
* **15.3.7:** Countermeasures shall be deployed to prevent HTTP parameter pollution attacks.

### V15.4 Safe Concurrency
* **15.4.1:** Shared objects in multi-threaded code shall utilize thread-safe types and synchronization locks.
* **15.4.2:** State and permission checks shall be performed as atomic operations to prevent TOCTOU race conditions.
* **15.4.3:** Locks shall be managed consistently within resource classes to prevent thread deadlocks.
* **15.4.4:** Resource allocation policies shall ensure fair access and prevent thread starvation.

## V16 Security Logging and Error Handling

### V16.1 Security Logging Documentation
* **16.1.1:** An inventory shall document what events are logged, formats, storage locations, and retention periods.

### V16.2 General Logging
* **16.2.1:** Log entries shall include standard metadata (when, where, who, what) for timeline investigation.
* **16.2.2:** Logging time sources shall be synchronized, using UTC or explicit timezone offsets.
* **16.2.3:** Logs shall only be sent to explicitly documented files or services.
* **16.2.4:** Logs shall use a structured, machine-readable format.
* **16.2.5:** Sensitive data within logs shall be hashed or masked based on its protection level.

### V16.3 Security Events
* **16.3.1:** All authentication operations (successes and failures) shall be logged with relevant metadata.
* **16.3.2:** All failed authorization attempts and authorization decisions shall be logged.
* **16.3.3:** Attempts to bypass security controls (input validation, logic, anti-automation) shall be logged.
* **16.3.4:** Unexpected errors and security control failures shall be strictly logged.

### V16.4 Log Protection
* **16.4.1:** All logged data shall be encoded to prevent log injection attacks.
* **16.4.2:** Logs shall be secured against unauthorized access and modification.
* **16.4.3:** Logs shall be securely transmitted to isolated systems for detection and escalation.

### V16.5 Error Handling
* **16.5.1:** The application shall display generic error messages, hiding stack traces and internal secrets.
* **16.5.2:** The application shall operate securely (e.g., via circuit breakers) when external resources fail.
* **16.5.3:** The application shall fail gracefully and securely, strictly avoiding fail-open scenarios.
* **16.5.4:** A "last resort" error handler shall catch unhandled exceptions to prevent service crashes.

## V17 WebRTC

### V17.1 TURN Server
* **17.1.1:** The TURN service shall only allow access to non-reserved IP addresses.
* **17.1.2:** The TURN service shall mitigate resource exhaustion attacks from mass port-opening attempts.

### V17.2 Media
* **17.2.1:** DTLS certificate keys shall be managed based on documented cryptographic key policies.
* **17.2.2:** The media server shall utilize approved DTLS cipher suites and DTLS-SRTP protection profiles.
* **17.2.3:** SRTP authentication shall be strictly checked to prevent RTP injection or DoS.
* **17.2.4:** The media server shall safely drop or handle malformed SRTP packets without crashing.
* **17.2.5:** The media server shall continue processing media during high-volume floods of legitimate SRTP packets.
* **17.2.6:** The media server shall mitigate the "ClientHello" Race Condition vulnerability.
* **17.2.7:** Associated media recording mechanisms shall withstand SRTP packet floods.
* **17.2.8:** The DTLS certificate shall be validated against the SDP fingerprint attribute to ensure authenticity.

### V17.3 Signaling
* **17.3.1:** The signaling server shall rate-limit incoming messages to withstand flood attacks.
* **17.3.2:** The signaling server shall securely handle malformed signaling messages to prevent buffer/integer overflows.