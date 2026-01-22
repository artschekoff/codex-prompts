---
# Security Audit Command

Perform a comprehensive security audit on the specified code.

## Scan For
- SQL injection vulnerabilities
- Cross-site scripting (XSS) risks
- Authentication and authorization issues
- Exposed secrets, API keys, or tokens
- Insecure dependencies
- CSRF vulnerabilities
- Input validation gaps
- Insecure data handling
- Path traversal vulnerabilities
- Insufficient encryption

## Output Format
For each issue found, provide:
- **Severity level:** Critical/High/Medium/Low
- **Location:** Specific file and line numbers
- **Vulnerability type:** What kind of security issue
- **Risk explanation:** Why this is dangerous
- **Exploit scenario:** How an attacker could use this
- **Recommended fix:** Specific code example to resolve it
- **Prevention tips:** How to avoid this pattern

**Target file/directory:** $1

Prioritize issues by severity. Include CVE references where applicable.
