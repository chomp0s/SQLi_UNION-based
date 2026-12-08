# 💉 SQL-injection 

This repository contains the results of a security assessment focused on SQL Injection vulnerabilities within the OWASP Juice Shop application. The Login form was tested for UNION-based SQLi, leading to Authentication Bypass and API logic destabilization.

## 🎯 Target Information

*   **Target URL:** `http://localhost:3000`
*   **Application:** OWASP Juice Shop
*   **Vulnerable Endpoints Tested:** `POST /rest/user/login`
*   **Tools Used:** [Burp Suite](https://portswigger.net/burp) & Browser

## 🛠 The Test

The objective was to determine if the login form is susceptible to SQL injection. The assessment aimed to bypass authentication, enumerate database columns, and intentionally trigger an unhandled exception (Logic Destabilization) by breaking the SQL query structure.

## 💥 Proof of Concept

*   **Detection:** Injected a single quote (`'`) into the Email field, causing a raw database error displayed as `[object Object]`.
*   **Enumeration:** Determined the query returns exactly **13 columns** using `' ORDER BY 13--`.
*   **Auth Bypass:** Logged in as Admin using `' UNION SELECT 1,2,3,4,5,6,7,8,9,10,11,12,13--`.
*   **Logic Crash:** Sent a payload with 14 columns to intentionally break the API, resulting in the required `[object Object]` error.

## 🚨 Impact & Risk

*   **Severity:** 🔴 Critical
*   **CWE:** [CWE-89](https://cwe.mitre.org/data/definitions/89.html) (Improper Neutralization of Special Elements used in an SQL Command)
*   **Impact:** Full authentication bypass, arbitrary database extraction (data breach), and Denial of Service (DoS) via API destabilization.

## 🛡️ Remediation

1.  **Prepared Statements:** Use parameterized queries to separate code from data.
2.  **Error Handling:** Implement generic error messages to prevent leaking internal database structures.
3.  **Input Validation:** Strictly validate the Email format on the server side.
