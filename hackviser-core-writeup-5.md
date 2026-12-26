# The OWASP Top 10 — Notes

OWASP is a foundation that regularly curates documents to help various people gain the
knowledge needed to understand the more critical and common security risks. They cover
mobile apps, web apps, LLMs, and more.

There isn't really a single flaw to memorize; rather, the OWASP Top 10 represents
**families of vulnerabilities that share similar root causes.**

In the course of my study, I worked through the OWASP Top 10 for Web Applications (and,
further down the line, the OWASP Top 10 for LLMs).

It's important for anyone in the security industry to know the Top 10 well, especially
when it's time to prepare reports.

## Writing a finding

When preparing a report, it's important to state:
- the affected endpoint and the HTTP method used
- the required privilege level and any other prerequisites that set the stage for the attacker
- a comparison of a failed and a successful request
- the data impact (what was read, what was modified, etc.)

## The root cause: three flavors of missing defense

In defense, failures tend to come in three flavors:
- **Wrong trust boundary:** the system trusted something it shouldn't have.
- **Wrong control location:** security existed, but the developer didn't place it where it
  would actually be effective.
- **Absent control:** it simply doesn't exist.

In other words, a strong finding should comfortably be able to say: *at this point
(endpoint + method), an attacker at this level (privilege) performed this action (data
impact); we know this is true because of (success/fail comparison); and it happened
because this defense was missing (root cause). All of which means this (impact) for the
business.*

## Building securely

So when implementing security on a system, one should always consider the following:
- Always **fail closed.**
- Always **positively validate** (allowlist).
- Always **enforce server-side**, and never blindly trust user input.
- Always be **aware of the trust boundaries** on the system.
