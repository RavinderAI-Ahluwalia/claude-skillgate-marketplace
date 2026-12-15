---
name: security-checklist
description: Run a security checklist over code or a design. Use whenever the user asks for a security review, mentions auth, secrets, input validation, dependencies, or is about to ship or merge code that handles user data, even if they do not say "security".
---

# Security checklist

Review the code or design provided and report findings under these headings. Skip headings that do not apply and say so.

1. **Secrets**: hard-coded keys, tokens, passwords, secrets in logs or config committed to the repo.
2. **Authentication and authorization**: every entry point checks identity and permission; no trust in client-supplied roles or IDs.
3. **Input handling**: validation, parameterized queries, output encoding, file upload and path handling.
4. **Data protection**: sensitive data encrypted in transit and at rest; no unnecessary personal data in logs.
5. **Dependencies**: new or outdated packages, unpinned versions, known-vulnerable libraries.
6. **Error handling**: no stack traces or internal details leaked to users.

## Output format

Start with a one-line verdict (Pass / Pass with notes / Fail). Then list findings as: severity (High/Medium/Low), location, issue, suggested fix. Do not invent findings; if something cannot be verified from what was provided, say what is missing.
