I had class about the website vulnerability.
in which i have learned about the OWASP vulnerability of TOP10
1.**Broken access control**-restriction on user action are not properly enforced, allowing unauthorized access to data.
2.**cryptographic failures**- inadequate protection of sensitive data, leading to exposure of passwords, credit card details and PII.
3.**Injection**- Unvalidated user input allows malicious code (SQL, NoSQL, OScommands) to be executed by the interpreter.
4.**Insecure Design**- A broad category focusing on flaws in the software's design and architecture, emphasizing secure development life cycles.
5.**Security Misconfiguration**- Insecure default settings, open cloud storage, or misconfigured HTTP headers.
6.**Vulnerable and outdated components**- Risks from using unpatched, outdated library or framework components.
7.**Identification & Authentication failures**- Weaknesses in session management or login functions [eg: brute force]
8.**Software & Data integrity failure**- code or data is modified without validation.[eg: insecure deserialization or CI/CD pipelines issues]
9.**Security logging and monitoring failures**- Lack of monitoring allows attackers to remain undetected for logger.
10.**Server-side request forgery(SSRF)**- manipulating a web app to send crafted request to unauthorized internal/external destination.