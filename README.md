🌐 HTTP (HyperText Transfer Protocol) 

This repository contains detailed notes about **HTTP (HyperText Transfer Protocol)**, including its architecture, request–response model, methods, status codes, headers, and security aspects.

HTTP is the foundation of communication on the **World Wide Web (WWW)** and is widely used in **web applications, networking, and cybersecurity analysis**.

---

# 📖 Table of Contents

* Introduction to HTTP
* How HTTP Works
* HTTP Request Structure
* HTTP Response Structure
* HTTP Methods
* HTTP Status Codes
* HTTP Headers
* HTTP vs HTTPS
* HTTP Versions
* Security Considerations

---

# 📚 What is HTTP?

**HTTP (HyperText Transfer Protocol)** is an **application-layer protocol** used for communication between a **client (web browser)** and a **web server**.

It allows users to request web resources such as:

* HTML pages
* Images
* Videos
* APIs
* Files

Default Ports:

* **HTTP → 80**
* **HTTPS → 443**

---

# ⚙️ How HTTP Works

### Step-by-Step Process

1. User enters a URL in the browser
2. DNS resolves the domain to an IP address
3. Browser sends an **HTTP Request**
4. Server processes the request
5. Server sends an **HTTP Response**
6. Browser renders the webpage

```
Client (Browser)  ---> HTTP Request --->  Web Server
Client (Browser)  <--- HTTP Response ---  Web Server
```

---

# 📨 HTTP Request Structure

An HTTP request contains four parts:

1. Request Line
2. Headers
3. Blank Line
4. Body (optional)

### Example

```
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

Explanation:

| Component   | Description        |
| ----------- | ------------------ |
| GET         | Request method     |
| /index.html | Requested resource |
| HTTP/1.1    | HTTP version       |
| Host        | Domain name        |

---

# 📤 HTTP Response Structure

The server responds with:

1. Status Line
2. Headers
3. Blank Line
4. Response Body

### Example

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 120

<html>
<body>
Hello World
</body>
</html>
```

---

# 🔧 HTTP Methods

| Method  | Description               |
| ------- | ------------------------- |
| GET     | Retrieve data from server |
| POST    | Send data to server       |
| PUT     | Update existing resource  |
| DELETE  | Remove resource           |
| PATCH   | Partial update            |
| HEAD    | Retrieve headers only     |
| OPTIONS | Check supported methods   |

Example:

```
GET /products HTTP/1.1
Host: example.com
```

---

# 📊 HTTP Status Codes

HTTP status codes indicate the result of a request.

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 301  | Moved Permanently     |
| 302  | Redirect              |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 500  | Internal Server Error |

---

# 📑 HTTP Headers

Headers provide additional information in HTTP communication.

### Common Request Headers

| Header        | Description                |
| ------------- | -------------------------- |
| Host          | Domain name                |
| User-Agent    | Browser details            |
| Accept        | Accepted file types        |
| Authorization | Authentication credentials |

### Common Response Headers

| Header         | Description            |
| -------------- | ---------------------- |
| Content-Type   | Type of content        |
| Content-Length | Size of response       |
| Set-Cookie     | Store session cookies  |
| Server         | Web server information |

---

# 🔒 HTTP vs HTTPS

| Feature    | HTTP       | HTTPS         |
| ---------- | ---------- | ------------- |
| Security   | Not Secure | Secure        |
| Encryption | No         | Yes           |
| Protocol   | TCP        | TCP + SSL/TLS |
| Port       | 80         | 443           |

Example:

```
http://example.com
https://example.com
```

---

# 🚀 HTTP Versions

| Version  | Description                   |
| -------- | ----------------------------- |
| HTTP/1.0 | Basic protocol                |
| HTTP/1.1 | Persistent connections        |
| HTTP/2   | Multiplexing & faster loading |
| HTTP/3   | Uses QUIC protocol            |

---

# 🛡️ HTTP in Cybersecurity

HTTP traffic is often analyzed during **penetration testing and SOC monitoring**.

Common tools:

* Wireshark
* Burp Suite
* Nmap
* OWASP ZAP

Common attacks:

* SQL Injection
* Cross-Site Scripting (XSS)
* CSRF
* Session Hijacking

---

# 🧪 Example Using Curl

```
curl http://example.com
```

Response:

```
HTTP/1.1 200 OK
Content-Type: text/html
Server: Apache
```

---

# 📂 Repository Structure

```
HTTP-Networking-Notes
│
├── README.md
├── http-request-examples.md
├── http-status-codes.md
└── http-security-notes.md
```

---

# 👨‍💻 Author  Saurabh Kumar
Networking & Cybersecurity Learner

---

# ⭐ Support

If you found this repository helpful, please **star ⭐ the repo** to support the project.
