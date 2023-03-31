**Broken Access Control**

Permissions to view or change data are not properly checked, allowing unauthorized individuals to gain access to sensitive data via API calls.
Access to shoppers' personal data and admins' permissions must be thoroughly checked to ensure data privacy.

**Ref:** [https://owasp.org/Top10/A01_2021-Broken_Access_Control/](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

---

**Cryptographic Failures**

Sensitive data is not properly protected by encryption, allowing data to be intercepted and revealed to unauthorized individuals.
Store data and personal shopper data must be adequately encrypted to ensure the sensitive data cannot be compromised by interceptions.

**Ref:** [https://owasp.org/Top10/A02_2021-Cryptographic_Failures/](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

---

**Vulnerable and Outdated Components**

Components are used that have publicly known vulnerabilities, allowing attacks to become very likely.
Location data, authentication, and store data components must all be kept up-to-date to ensure no publicly known vulnerabilities are present in the project.

**Ref:** [https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)

---

**Security Logging and Monitoring Failures**

Authentication, data access, and API calls are not properly logged and monitored for suspicious activity, allowing attacks to go unnoticed.
Sensitive data activity must be securely monitored to ensure attacks are stopped before or soon after they happen.

**Ref:** [https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/)