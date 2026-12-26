# OWASP Top 10 for Web Applications — Part 1 (A01–A05)

In this write-up, we'll consider the first five of the OWASP Top 10 vulnerabilities in
web applications.

## 1. Broken Access Control

This is a highly dangerous vulnerability, especially in multi-tenant applications that
don't have properly configured boundaries, which allows users from entirely different
tenancies to access the information/resources of another tenancy. In this vulnerability,
a user is able to act outside their intended permissions, e.g. a regular user calling an
admin endpoint.

**Root Cause**
Failure to enforce authorization server-side, and trusting user-controlled values (IDs,
roles) to make access decisions instead of deriving permissions from the authenticated
session.

After development, the developer should create different accounts with different
privilege levels and stress-test the endpoints with different HTTP methods.

**Defense Methods**
- Deny by default (fail closed)
- Enforce authorization server-side; never trust user input for access decisions
- Use CORS from a trusted origin (to prevent cross-origin browser leakage)
- Log all access control failures and alert on repeated attempts

## 2. Security Misconfiguration

Modern applications rely on a lot more than code; they call on external tools, frameworks,
APIs, and packages. Even something as small as how request header values are configured
can be the shield against a huge security risk (as seen above with CORS, where a
misconfigured header that lets any website read responses is a serious risk). So you have
to ensure the configuration of the infrastructure *surrounding* your application is also
secure, e.g. object storage holding sensitive information set to public, or an API
endpoint misconfigured to expose unnecessary data.

**Root Cause**
- Failure to change default accounts
- Leaving debug mode on
- Error messages that expose too much and leak stack traces

To ensure secure configuration, the developer must change all default account passwords,
enforce the same security standards during and after development, use a secrets manager,
and test everything, especially how the application handles error output, ensuring any
error responses are securely logged.

**Defense Methods**
- Maintain a clear, repeatable hardening procedure
- Remove any unnecessary features and files
- Disable debug mode before deployment
- Restrict IAM and bucket policies with least privilege

## 3. Software Supply Chain Failures

When you build an application, it relies on far more than code (as mentioned in the flaw
above). It also relies on third-party code, packages, and tools, rather than the developer
coding everything from scratch. So an attacker doesn't have to attack the application
directly; they can instead target infrastructure the application relies on. Because the
attacker is now coming in through a channel the application already trusts, they can get
past firewalls and WAFs.

**Root Cause**
- Vulnerable or outdated dependencies
- Unmaintained packages
- Uncontrolled/unvalidated vendor updates rolled out to all environments

Even within the development environment one has to be careful: installing a malicious
package could run a payload that scans the environment for CI tokens, and if found, uses
them to deploy a tampered artifact into production. So it really is about the
infrastructure relied upon both before and after the production stage.

**Defense Methods**
- Maintain an SBOM and review it rigorously
- Promote signed artifacts instead of rebuilding at each stage
- Maintain least privilege in the build pipeline's permission model
- Use trusted dependency sources and valid registries

## 4. Cryptographic Failure

This is when sensitive data is protected with missing, weak, or incorrect cryptography.
It isn't enough to say encryption has been used; the question is whether it's actually
protecting the data. Some common mistakes are: storing sensitive data in plaintext, using
weak hashes, and reusing the same key across different environments/tenants.
(In another write-up, I'll discuss why SHA-256 is a poor choice for password storage.)
It also isn't just about encrypting everything, one has to apply judgment about what
should be tokenized and what should or shouldn't be stored at all.

**Important Questions Every Security Professional Should Ask**
- Where is the sensitive data stored, and how is it protected?
- Are there any secrets present in repos, logs, or images?
- Is the TLS configuration correct?
- How is key management handled?

**Defense Methods**
- Use a suitable adaptive hashing algorithm like Argon2 for passwords
- Store secrets in a secret manager
- Do not store sensitive data unless absolutely necessary
- Always use authenticated encryption
- Disable old, weak protocols and ciphers

## 5. Injection

There are three main types of injection in this category: XSS, SQL injection, and OS
command injection. Injection is what happens when untrusted input is executed by an
interpreter as a query or command. It's dangerous because, to the application, it has just
received *data*, but the interpreter downstream (the database, the shell, or the browser)
treats that data as an *instruction*.

**Root Cause**
- Failure to separate data from commands
- Failure to use parameterized queries
- Failure to validate that the user supplied valid input
- Failure to pass arguments as an array instead of building a shell string (keeping input
  as data, not code)
- Failure to apply context-aware encoding

**Defense Methods**
- Use SAST, DAST, IAST, and fuzzing to test the application before deployment
- Avoid concatenating shell strings; pass arguments as an array
- Use parameterized queries, including inside stored procedures that build dynamic SQL
- Apply context-aware output encoding (for XSS)
