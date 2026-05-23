# What Actually Happens When You Type `google.com` in Browser?

## 1. User Types `google.com`
- User enters `google.com` into the browser address bar.
- Browser starts processing the request.

---

# 2. Browser Checks Local Cache

Before contacting the internet, browser checks whether the IP address is already available locally.

## Browser checks:
1. Browser Cache
2. OS Cache
3. DNS Cache

### Purpose
- To avoid unnecessary DNS lookup.
- To improve speed and reduce network traffic.

---

# 3. Is Google IP Already Available?

## YES
- Browser skips DNS lookup.
- Continues directly to sending request.

## NO
- Browser starts DNS Resolution process.

---

# 4. DNS Resolution Flow

DNS converts domain name (`google.com`) into IP address.

## Step-by-step DNS Flow

### 4.1 Browser → Recursive Resolver DNS
- Browser asks ISP DNS server:
  > "What is the IP address of google.com?"

---

### 4.2 Recursive Resolver → Root DNS
- Resolver contacts Root DNS server.

Root DNS says:
> "I don't know Google IP, but `.com` TLD server may know."

---

### 4.3 Resolver → `.com` TLD DNS
- Resolver contacts `.com` Top Level Domain server.

TLD server says:
> "Google authoritative DNS server knows the IP."

---

### 4.4 Resolver → Google Authoritative DNS
- Resolver asks Google’s authoritative DNS server.

Google DNS returns:
- Actual Google server IP address.

Example:
```text
142.250.xxx.xxx
```

---

### 4.5 DNS Response Returned to Browser
- Recursive resolver sends Google IP address back to browser.
- Browser stores it in cache for future use.

---

# 5. Browser Creates HTTP Request Packet

Now browser prepares an HTTP/HTTPS request.

## Request contains:
- URL
- HTTP Method (GET/POST)
- Headers
- Cookies
- Authentication data

Example:
```http
GET / HTTP/1.1
Host: google.com
```

---

# 6. Request Reaches WiFi Router

- Request first goes to:
  - WiFi Router / Modem

## Router Responsibilities
- Routes request outside local network.
- Sends request to ISP.

---

# 7. Request Goes to ISP

ISP = Internet Service Provider

Examples:
- Jio
- Airtel
- ACT

## ISP Responsibilities
- Acts as gateway to internet.
- Forwards request toward destination server.

---

# 8. Internet Routing

Now request travels through multiple routers across the internet.

## Important Points
- Routers dynamically choose best path.
- Data may travel across:
  - Cities
  - Countries
  - Undersea cables
  - Data centers

This process is called:
## Packet Routing

---

# 9. Request Reaches Google Server / Data Center

Finally request reaches Google's nearest server or data center.

## Google Server Processing
Server processes request and generates:
- HTML
- CSS
- JavaScript
- Images
- APIs response

---

# 10. CDN May Provide Static Files (Optional)

CDN = Content Delivery Network

## Purpose
- Deliver static content faster.

Examples of static files:
- Images
- CSS
- JavaScript
- Videos

## Benefit
- Content served from nearest geographic location.
- Reduces latency.

---

# 11. Response Travels Back to Browser

Server sends response packets back through internet.

## Response Path
Google Server
→ Internet Routers
→ ISP
→ WiFi Router
→ User Browser

---

# 12. Browser Rendering Flow

After receiving response, browser starts rendering webpage.

---

## 12.1 Parse HTML
Browser reads HTML document and creates:
- DOM Tree (Document Object Model)

---

## 12.2 Apply CSS
Browser applies styles to HTML elements.

Examples:
- Colors
- Fonts
- Layouts
- Animations

---

## 12.3 Execute JavaScript
Browser executes JavaScript code.

JavaScript can:
- Modify webpage dynamically
- Fetch APIs
- Handle user interactions

---

## 12.4 Render Webpage
Browser combines:
- HTML
- CSS
- JavaScript

And finally displays webpage visually.

---

# 13. Google Homepage Displayed Successfully

User can now interact with webpage.

Examples:
- Search
- Click buttons
- Type text
- Navigate pages

---

# Complete Flow Summary

```text
User Types google.com
        ↓
Browser Cache Check
        ↓
DNS Resolution
        ↓
Get Google IP Address
        ↓
Create HTTP Request
        ↓
WiFi Router
        ↓
ISP
        ↓
Internet Routing
        ↓
Google Server/Data Center
        ↓
Server Generates Response
        ↓
CDN (Optional)
        ↓
Response Back to Browser
        ↓
Parse HTML
        ↓
Apply CSS
        ↓
Execute JavaScript
        ↓
Render Webpage
        ↓
Google Homepage Displayed
```

---

# Important Concepts Used

| Concept | Purpose |
|---|---|
| DNS | Converts domain to IP |
| Cache | Improves speed |
| HTTP/HTTPS | Communication protocol |
| ISP | Internet connectivity |
| Router | Packet forwarding |
| CDN | Fast static content delivery |
| HTML | Webpage structure |
| CSS | Styling |
| JavaScript | Dynamic functionality |

---

# Real-Time Example

When you type:

```text
https://google.com
```

Actual internal activities happen within:
- Milliseconds
- Multiple servers
- Thousands of network devices
- Several security checks
- DNS lookups
- TLS/SSL handshakes

All before webpage appears on screen.


# Diagram - Request Processing Flow
<img width="1837" height="1007" alt="Request_Processing_Flow" src="https://github.com/user-attachments/assets/b07c47ae-d6d7-41c9-8349-13ef83b075fe" />



