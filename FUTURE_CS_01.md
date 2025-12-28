# Web Application Security Testing - Task 01

**Program:** Future Interns - Cyber Security  
**Submission by:** Abdul Hayee  
**CIN:** FIT/DEC25/CS5330  
**Date:** December 2025  

---

## 1. Executive Summary

* **Target:** `www.itsecgames.com` (31.3.96.40)
* **Assessment Date:** December 28, 2025
* **Risk Rating:** Medium

A vulnerability assessment was conducted on the web application hosted at `www.itsecgames.com` to identify security weaknesses and configuration flaws. [cite_start]The assessment utilized both automated scanning tools and manual verification methods[cite: 983, 984].

The assessment identified **5 key findings** primarily related to server configuration and encryption standards. [cite_start]The most critical issue is the **invalid SSL/TLS certificate configuration**, which compromises the integrity of encrypted connections[cite: 985, 986]. Additionally, several HTTP security headers are missing, exposing the application to client-side attacks such as Clickjacking, MIME sniffing, and Cross-Site Scripting (XSS). [cite_start]No critical code-level vulnerabilities (such as SQL Injection or RCE) were confirmed during this specific scan[cite: 987, 988].

---

## 2. Scope and Methodology

### Scope
* **Domain:** `www.itsecgames.com`
* **IP Address:** `31.3.96.40`
* [cite_start]**Services:** TCP Port 80 (HTTP) and 443 (HTTPS)[cite: 991, 992, 993].

### Methodology
[cite_start]The assessment followed a black-box approach using standard industry tools to identify vulnerabilities without prior access to credentials or source code[cite: 995].

1.  [cite_start]**Network Enumeration:** Used **Ping** and **Nmap** to verify host availability, identify open ports, and detect service versions[cite: 996].
2.  [cite_start]**Web Server Scanning:** Used **Nikto** to scan for outdated server software, dangerous files, and missing configuration headers[cite: 997].
3.  [cite_start]**Vulnerability Scanning:** Used **OWASP ZAP** to identify security alerts and confirm the absence of standard security controls[cite: 998].
4.  [cite_start]**Manual Verification:** Used **Curl** and manual browser inspection to validate SSL certificate chains and response headers[cite: 999].

---

## 3. Detailed Findings

### Finding 01: Invalid SSL Certificate (Hostname Mismatch & Self-Signed)
* **Severity:** High
* **Description:** The SSL certificate presented by the server is self-signed and issued to `web.mmebvba.com`, which does not match the target domain `www.itsecgames.com`. [cite_start]This mismatch causes browsers to flag the connection as insecure[cite: 1004, 1005].
* [cite_start]**Impact:** Users cannot verify the server's identity, making them vulnerable to Man-in-the-Middle (MITM) attacks where an attacker intercepts or modifies traffic[cite: 1006].
* **Evidence:**
    ```bash
    $ curl -I -v [https://www.itsecgames.com](https://www.itsecgames.com)
    * Host [www.itsecgames.com:443](https://www.itsecgames.com:443) was resolved.
    * ...
    * Server certificate:
    * subject: CN=web.mmebvba.com
    * issuer: CN=web.mmebvba.com
    * SSL: certificate subject name 'web.mmebvba.com' does not match target hostname '[www.itsecgames.com](https://www.itsecgames.com)'
    * curl: (60) SSL certificate subject name 'web.mmebvba.com' does not match target hostname
    ```

### Finding 02: Missing Anti-Clickjacking Header (X-Frame-Options)
* **Severity:** Medium
* [cite_start]**Description:** The application response does not include the `X-Frame-Options` or `Content-Security-Policy: frame-ancestors` header[cite: 1057].
* **Impact:** Attackers can embed this website within an `<iframe>` on a malicious site. [cite_start]This facilitates "Clickjacking" attacks, where users are tricked into clicking invisible overlays to perform unintended actions[cite: 1058, 1059].
* **Evidence:**
    * [cite_start]**Nikto Scan:** "The anti-clickjacking X-Frame-Options header is not present." [cite: 1061]
    * [cite_start]**OWASP ZAP Alert:** "Missing Anti-clickjacking Header." [cite: 1062]
    * **PoC:** A test HTML page successfully loaded the target site in an iframe.

### Finding 03: Missing HTTP Strict Transport Security (HSTS)
* **Severity:** Medium
* [cite_start]**Description:** The web server does not enforce HSTS (`Strict-Transport-Security` header)[cite: 1165].
* **Impact:** Browsers are not forced to use HTTPS. [cite_start]An attacker on the same network can downgrade a user's connection from HTTPS to HTTP (SSL Stripping), exposing sensitive data in plaintext[cite: 1166].
* **Evidence:**
    * [cite_start]**Nikto Scan:** "The site uses TLS and the Strict-Transport-Security HTTP header is not defined." [cite: 1168]

### Finding 04: Missing Content Security Policy (CSP)
* **Severity:** Medium
* [cite_start]**Description:** No Content Security Policy (CSP) is defined to restrict the sources from which scripts, images, and other resources can be loaded[cite: 1192].
* [cite_start]**Impact:** Without a CSP, the application is more susceptible to Cross-Site Scripting (XSS) and data injection attacks, as the browser will execute any script injected into the page[cite: 1193].
* **Evidence:**
    * **OWASP ZAP Alert:** "Content Security Policy (CSP) Header Not Set." (Confidence: High) [cite_start][cite: 1195].

### Finding 05: Missing Sub-Resource Integrity (SRI)
* **Severity:** Low
* [cite_start]**Description:** The application loads external resources (e.g., scripts/fonts) without an `integrity` hash attribute[cite: 1245].
* [cite_start]**Impact:** If the third-party provider hosting the script is compromised, attackers can modify the script to execute malicious code on your website[cite: 1246].
* **Evidence:**
    * [cite_start]**OWASP ZAP Alert:** "Sub Resource Integrity Attribute Missing." [cite: 1248]
    * **Source Code:**
        ```html
        <link rel="stylesheet" type="text/css" href="[https://fonts.googleapis.com/css?family=Architects+Daughter](https://fonts.googleapis.com/css?family=Architects+Daughter)">
        ```

---

## 4. Remediation Plan

[cite_start]The following recommendations are tailored for the **Apache** web server (identified in the scan headers)[cite: 1305].

### A. Fix SSL Certificate
* [cite_start]**Action:** Replace the current self-signed certificate with a valid certificate from a trusted Certificate Authority (CA) such as Let's Encrypt, DigiCert, or Sectigo[cite: 1306].
* [cite_start]**Requirement:** Ensure the Common Name (CN) or Subject Alternative Name (SAN) includes `www.itsecgames.com`[cite: 1307].

### B. Implement Security Headers
[cite_start]Update the Apache configuration file (e.g., `.htaccess` or `httpd.conf`) to include the following directives[cite: 1309]:

**1. Prevent Clickjacking:**
```apache
Header always set X-Frame-Options "SAMEORIGIN"
