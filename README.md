# Artemis Financial Portfolio Artifact

**Repository Link:** <https://github.com/arifreites96/snhu-cs-portfolio-artemis>

**Artifact Included:** Artemis Financial Practices for Secure Software Report

## Reflection

**Client & Requirements:**  
Artemis Financial is a financial services company that needed secure communication and data integrity features for its Java-based web app. The client required checksum verification, HTTPS implementation, and vulnerability assessment to meet industry security standards.

**What I Did Well & Why Security Matters:**  
I successfully implemented SHA-256 hashing and HTTPS encryption, configured a Java keystore and certificate, and validated no new vulnerabilities were introduced. Secure coding is essential because it protects client data, maintains trust, and reduces long-term business risk.

**Challenges & Helpful Aspects:**  
Running OWASP Dependency-Check and interpreting vulnerability reports was challenging but valuable. It taught me how to assess dependencies and verify remediation through re-testing.

**Layers of Security & Future Tools:**  
I increased security by adding HTTPS, SHA-256 hashing, TLS encryption, input validation, and dependency checks. In the future, I’d continue using SAST/DAST tools, OWASP guidelines, and automated CI scans.

**Ensuring Functionality & Security:**  
After refactoring, I tested the /hash endpoint, validated secure connections on port 8443, and re-ran the OWASP scan to confirm no new vulnerabilities were introduced.

**Resources & Practices for Future Projects:**  
Used OWASP Dependency-Check, Maven, Java Keytool, and SHA-256 hashing. Followed OWASP Top 10 best practices like avoiding hardcoded secrets, using HTTPS, and implementing least privilege.

**What I Can Show Employers:**  
This project demonstrates my ability to identify, mitigate, and document software vulnerabilities while implementing secure communications and cryptographic protections. It’s a full example of secure development in action.
