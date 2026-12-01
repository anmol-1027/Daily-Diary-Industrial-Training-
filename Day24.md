# Cybersecurity Training – Day 24

## Topic: Web Application Vulnerability Basics (Burp Suite, SQL Injection & XSS)

### Objective
To understand how HTTP requests and responses can be intercepted and inspected using **Burp Suite**, and to study the fundamentals of **SQL Injection (SQLi)** and **Cross-Site Scripting (XSS)** on a deliberately vulnerable lab application.

---

### Tasks Performed

#### Task 1 – Configuring Burp Suite Proxy
We launched Burp Suite Community Edition in Kali Linux and configured our browser proxy (`127.0.0.1:8080`) to intercept and modify live HTTP traffic.

**Steps & Commands:**
```bash
burpsuite
```
* Configured browser proxy settings to `127.0.0.1` on port `8080`.
* Enabled **Intercept is on** under the `Proxy > Intercept` tab.
* Captured a login `POST` request and sent it to **Repeater** (`Ctrl + R`) to test modified inputs cleanly.

#### Task 2 – Understanding SQL Injection (SQLi)
We tested a vulnerable login form in our local training lab (DVWA / OWASP Juice Shop) to observe how unsanitized user input manipulates backend SQL queries.

**Example Lab Payload Tested:**
```sql
' OR 1=1 --
```

**Purpose:**
* `'` – Closes the expected SQL string literal early.
* `OR 1=1` – Evaluates to `TRUE` regardless of the username or password.
* `--` – Comments out the remainder of the original SQL query.

#### Task 3 – Understanding Reflected Cross-Site Scripting (XSS)
We tested a vulnerable search input field to see how unescaped JavaScript input executes inside a user's browser.

**Example Lab Payload Tested:**
```html
<script>alert('XSS Lab Test')</script>
```

**Purpose:**
* Observed how the application reflected the raw `<script>` tag directly into the HTML response without output encoding.

#### Task 4 – Studying Defensive Remediation
We reviewed how developers prevent SQLi and XSS vulnerabilities in modern web applications:
* Using **Parameterized Queries (Prepared Statements)** to separate SQL code from user input.
* Applying **Context-Aware Output Encoding** and Content Security Policy (CSP) headers to block script injection.

---

### Important Tools & Concepts Practised

| Tool / Concept | Purpose |
| :--- | :--- |
| `Burp Suite Proxy` | Intercepts, inspects, and modifies browser HTTP/HTTPS traffic |
| `Burp Repeater` | Allows manual modification and re-sending of individual HTTP requests |
| `SQL Injection (SQLi)` | Exploits unsanitized database queries via user-controlled input |
| `Cross-Site Scripting (XSS)` | Injects client-side scripts into web pages viewed by users |

---

### What I Learned
1. Learned how a web proxy sits between the browser and the web server to inspect raw HTTP headers and parameters.
2. Understood the root cause of SQL Injection: concatenating untrusted user input directly into SQL statements.
3. Understood how Reflected XSS occurs when web applications fail to sanitize or HTML-encode user input.
4. Learned primary defenses against both flaws: **Parameterized Queries** for SQLi and **Output Encoding** for XSS.

---

### Conclusion
On Day 24, I gained hands-on exposure to web application security testing using Burp Suite. Testing basic SQLi and XSS payloads on an authorized lab target clarified how input validation failures occur and how developers prevent them.

> **Note:** All vulnerability testing was conducted exclusively on local, intentionally vulnerable training applications.
