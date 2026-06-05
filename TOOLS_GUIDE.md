# Tools Guide: Security Testing 🛠️

## 1. OWASP ZAP (Automated Scanner)

### Download
https://www.zaproxy.org/download/

### Basic Usage
1. Open OWASP ZAP
2. Click Quick Start tab
3. Enter URL: http://localhost:4280
4. Click Attack button
5. Wait for scan to complete
6. Review Alerts tab

## 2. Browser Developer Tools

### How to Open
- Chrome/Edge: Press F12
- Firefox: Press F12

### Testing XSS
1. Go to DVWA Reflected XSS page
2. In input field, type: <script>alert('XSS')</script>
3. If alert pops up = XSS found

## 3. SQL Injection Testing

### Manual Test
1. Go to DVWA login page
2. In Username field, enter: admin' OR '1'='1
3. Click login
4. If you login = SQL Injection found

## 4. Burp Suite Community

### Download
https://portswigger.net/burp/communitydownload

### Setup
1. Open Burp Suite
2. Go to Proxy tab
3. Configure browser proxy
4. Burp will intercept requests
