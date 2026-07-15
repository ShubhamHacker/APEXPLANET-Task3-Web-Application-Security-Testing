# APEXPLANET-Task-3-Web-Application-Security-Testing
# Web Application Security Testing using DVWA and Burp Suite

## Objective

To perform Web Application Security Testing using DVWA by demonstrating SQL Injection, XSS, CSRF, File Inclusion, Burp Suite request interception, and HTTP Security Headers analysis along with mitigation techniques.

---
## Tools Used

- VMware Workstation Pro
- Kali Linux
- DVWA (Damn Vulnerable Web Application)
- Apache2
- MySQL
- Burp Suite Community Edition
- Mozilla Firefox
- SecurityHeaders.com

---

## Step 1: Start DVWA Environment

Start services:

```bash
sudo service apache2 start
sudo service mysql start
```

Open:

```
http://localhost/dvwa
```

Login

Username:
```
admin
```

Password:
```
password
```

Set DVWA Security Level to **Low**.

<img width="1918" height="1028" alt="Screenshot 2026-07-06 224447" src="https://github.com/user-attachments/assets/ed3aa4e3-351c-4bc4-a79b-2b4791fdf259" />

---

## Step 2: SQL Injection

Open **SQL Injection**.

Input:
```
1
```

Then test:

```sql
1' OR '1'='1
```

Observation

- User information displayed.
- SQL Injection vulnerability demonstrated.

<img width="1917" height="1021" alt="Screenshot 2026-07-06 224612" src="https://github.com/user-attachments/assets/b072fa22-c9df-4187-955e-a78bff459a79" />
<img width="1877" height="1021" alt="Screenshot 2026-07-06 224819" src="https://github.com/user-attachments/assets/770d42fb-b442-41ac-bb5b-ea42502ba451" />

---

## Step 3: SQL Injection Mitigation

- Prepared Statements
- Parameterized Queries
- Input Validation

<img width="627" height="402" alt="image" src="https://github.com/user-attachments/assets/ecb22237-c285-42e4-9c57-7fd66cb46e34" />

---

## Step 4: Stored XSS

Open **XSS (Stored)**

Name:
```
Shubham
```

Message:

```html
<script>alert('XSS')</script>
```

Observation

Stored XSS executed successfully.

<img width="1913" height="1013" alt="Screenshot 2026-07-06 225727" src="https://github.com/user-attachments/assets/81153f4c-8f92-4063-8db6-15924e8b8b0e" />

---

## Step 5: Reflected XSS

Payload:

```html
<script>alert('Hacked by shubham')</script>
```

Observation

Reflected XSS executed.

<img width="1918" height="1022" alt="Screenshot 2026-07-06 230101" src="https://github.com/user-attachments/assets/f1df5c63-5123-400e-9ce4-718f73b7c50c" />

---

## Step 6: XSS Mitigation

- Input Validation
- Output Encoding
- Content Security Policy

<img width="582" height="232" alt="image" src="https://github.com/user-attachments/assets/0d63fa08-95de-4801-bd1d-b23eb330cbc7" />

---

## Step 7: CSRF

Open CSRF module.

Password:
```
12345
```

Confirm:
```
12345
```

Observation

Password changed successfully.

<img width="1918" height="1021" alt="Screenshot 2026-07-06 230335" src="https://github.com/user-attachments/assets/181f6326-f12c-489c-b36f-0ba890955fff" />

---

## Step 8: CSRF Mitigation

- CSRF Token
- SameSite Cookies
- Authentication

<img width="647" height="238" alt="image" src="https://github.com/user-attachments/assets/c931b962-5f98-4577-978a-cf4b8558ad82" />

---

## Step 9: File Inclusion

Open File Inclusion.

Test:

```
../../../../etc/passwd
```

Observation

LFI demonstrated (if vulnerable).

<img width="1908" height="940" alt="Screenshot 2026-07-06 230605" src="https://github.com/user-attachments/assets/4782452b-ee76-4775-92ea-13cc57bf0365" />

---

## Step 10: File Inclusion Mitigation

- Whitelist Files
- Disable Remote File Inclusion
- Input Validation

<img width="601" height="227" alt="image" src="https://github.com/user-attachments/assets/421176b0-369f-4f15-bb15-a2559a800694" />

---

## Step 11: Burp Suite

- Proxy ON
- Intercept Request
- Forward Request

<img width="1597" height="843" alt="Screenshot 2026-07-08 211201" src="https://github.com/user-attachments/assets/2928b8d5-3b71-44e8-815d-1907b1f97ed1" />

---

## Step 12: Burp Suite Intruder

- Send to Intruder
- Configure Payload
- Start Attack

<img width="1620" height="851" alt="Screenshot 2026-07-08 214354" src="https://github.com/user-attachments/assets/ad54cf67-2fb5-4c90-8f7c-79e2f3b92ee0" />

---

## Step 13: Security Headers

Analyze using:

```
https://securityheaders.com
```

Headers:

- X-Frame-Options
- Content-Security-Policy
- Strict-Transport-Security
- X-Content-Type-Options

<img width="1912" height="971" alt="Screenshot 2026-07-09 215307" src="https://github.com/user-attachments/assets/682dfd7c-a91e-4971-83f6-87e059023236" />

<img width="1222" height="763" alt="Screenshot 2026-07-09 220907" src="https://github.com/user-attachments/assets/0e2d26c6-3b96-4a87-b593-89d3f00f99eb" />


---

## Results

- Successfully tested SQL Injection.
- Demonstrated Stored and Reflected XSS.
- Tested CSRF.
- Demonstrated File Inclusion.
- Intercepted HTTP requests using Burp Suite.
- Performed Intruder testing.
- Analyzed HTTP Security Headers.

---

## Conclusion

This task provided practical hands-on experience in Web Application Security Testing using DVWA and Burp Suite. Multiple web vulnerabilities were demonstrated along with industry-standard mitigation techniques.
