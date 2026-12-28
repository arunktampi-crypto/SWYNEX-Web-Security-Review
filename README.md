# SWYNEX Task 3: Defensive Web Security Review

## 1. Overview
This project documents a defensive web security review performed in an authorized local lab environment as part of my cybersecurity internship with SWYNEX Technologies. Instead of exploitation, the focus was on identifying web server and application misconfigurations, evaluating their severity, and outlining practical remediation steps from a blue-team perspective.

## 2. Lab Setup & Tools Used
* **Analysis Machine:** Kali Linux (VirtualBox, Host-Only Network)
* **Target Application:** DVWA (Damn Vulnerable Web Application) running on Metasploitable 2 (`http://192.168.89.4/dvwa/`)
* **Tools Used:**
  * `curl` — For inspecting raw HTTP response headers and cookie attributes
  * `Nikto` — For automated web server misconfiguration and vulnerability scanning

---

## 3. Key Findings & Remediation Plan

| # | Finding | Severity | Risk / Impact | Recommended Remediation |
| :--- | :--- | :---: | :--- | :--- |
| 1 | **Outdated Web Server & PHP (`Apache/2.2.8`, `PHP/5.2.4`)** | **High** | End-of-life software lacks security patches and is exposed to multiple known remote vulnerabilities. | Upgrade Apache and PHP to actively supported versions and maintain a regular patching schedule. |
| 2 | **Missing Defensive HTTP Security Headers** | **Medium** | Absence of `Content-Security-Policy`, `X-Frame-Options`, and `X-Content-Type-Options` increases exposure to Clickjacking, XSS, and MIME-sniffing. | Configure Apache to enforce `Content-Security-Policy`, `X-Frame-Options: DENY`, and `X-Content-Type-Options: nosniff`. |
| 3 | **Insecure Session Cookie (`PHPSESSID`)** | **Medium** | Missing `HttpOnly` and `Secure` flags allow session cookies to be accessed by client-side scripts or intercepted over plain HTTP. | Set `session.cookie_httponly = 1`, `session.cookie_secure = 1`, and `SameSite=Strict` in `php.ini`, and enforce HTTPS. |
| 4 | **Server Version & Technology Disclosure** | **Low** | `Server` and `X-Powered-By` headers reveal exact software versions, helping attackers tailor exploits during reconnaissance. | Configure `ServerTokens Prod` and `ServerSignature Off` in Apache, and set `expose_php = Off` in `php.ini`. |
| 5 | **Exposed Default Files & Directory Listings** | **Low** | Unnecessary default files or browsable directories can leak internal application structure and setup details. | Disable directory indexing (`Options -Indexes`) and remove default/test files before production deployment. |

---

## 4. Scan Evidence & Screenshots

### HTTP Header Inspection (`curl -I`)
![HTTP Headers Inspection](headers.png)

### Automated Web Vulnerability Scan (`Nikto` - Part 1)
![Nikto Scan Part 1](nikto_scan_1.png)

### Automated Web Vulnerability Scan (`Nikto` - Part 2)
![Nikto Scan Part 2](nikto_scan_2.png)

---

## 5. Key Takeaways
* Even basic defensive checks like header inspection (`curl -I`) and automated scanning (`Nikto`) immediately highlight critical server hardening gaps.
* Addressing foundational issues—such as keeping server software updated, hiding version banners, securing session cookies, and adding defensive HTTP headers—greatly reduces the overall attack surface.
