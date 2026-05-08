# Lab: User ID Controlled by Request Parameter with Unpredictable User IDs

## 📌 Overview

This lab demonstrates an **IDOR (Insecure Direct Object Reference)** vulnerability where the application exposes user data through an API request parameter.

Although the application uses unpredictable user IDs, the server fails to properly verify whether the authenticated user is authorized to access another user's information.

By obtaining another user's ID and modifying the request parameter, it becomes possible to access sensitive data belonging to another account.

---

## 🎯 Objective

Access Carlos's API key by modifying the user ID parameter.

---

## 🧠 Vulnerability Type

* Insecure Direct Object Reference (IDOR)
* Broken Access Control
* Horizontal Privilege Escalation

---

## 🛠️ Tools Used

* Burp Suite
* Web Browser

---

# 🔍 Step-by-Step Exploitation

## 1. Login as Wiener

Login using the provided credentials:

* Username: `wiener`
* Password: `peter`

After logging in, navigate to **My Account**.

Burp Suite captures the request containing Wiener's user ID.

---

## 2. Discover Carlos's User ID

While browsing the website posts/comments, locate content created by the user **carlos**.

Burp Suite intercepts a request that exposes Carlos's unpredictable user ID.

Example idea:

```id="cguxy9"
GET /blogs?userId=3f7a2c9...
```

Copy Carlos's user ID.

---

## 3. Modify the Request

Go back to the intercepted **My Account** request.

Replace Wiener's user ID with Carlos's user ID.

Example:

```id="6x1tqo"
GET /my-account?id=carlos-user-id
```

Forward the modified request.

---

## 4. Access Carlos's API Key

The application returns Carlos's account information instead of blocking access.

Carlos's API key becomes visible.

Submit the API key to solve the lab.

---

# 💥 Impact

An attacker can:

* Access other users' private information
* Retrieve API keys or sensitive tokens
* Compromise user accounts
* Escalate attacks further using stolen data

---

# 🛡️ How to Prevent This Vulnerability

## ✅ Enforce Server-Side Authorization

The server must verify that the authenticated user is allowed to access the requested resource.

Example:

* User A should never access User B's account simply by changing an ID.

---

## ✅ Never Trust User-Controlled Parameters

Do not rely solely on:

* IDs in URLs
* Request parameters
* Hidden fields

Authorization checks must happen on the backend.

---

## ✅ Use Access Control Checks Everywhere

Every sensitive request should validate:

* Who is making the request
* What resource they are requesting
* Whether they are permitted to access it

---

## ✅ Avoid Exposing Sensitive Data

Even unpredictable IDs should not be treated as secure protection mechanisms.

Security through obscurity is not real security.

---

# 📚 Key Takeaways

* Unpredictable IDs alone do NOT prevent IDOR vulnerabilities
* Access control must always be enforced server-side
* Burp Suite is extremely useful for analyzing and modifying requests
* Small parameter changes can expose sensitive information

---

# 📸 Screenshots

The following screenshots were included in this repository:

* `Screenshot_2026-05-08_02-00-20.png`
* `Screenshot_2026-05-08_02-01-09.png`

---

# 🧑‍💻 Author

* Stephen Schimid

---
