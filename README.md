# 🔎 Web Vuln Scanner

A basic web vulnerability scanner I built to practice finding common web app issues like SQL injection, XSS, and missing security headers.

It's an educational tool for learning how these vulnerabilities work and how to spot them during authorized testing.

**Use only on systems you have permission to test.**

## What it checks

- SQL Injection points
- Cross-Site Scripting (XSS)
- Missing security headers (like CSP, X-Frame-Options)
- Some common misconfigurations

## Running it

```bash
git clone https://github.com/MurtezaSelim/web-vuln-scanner.git
cd web-vuln-scanner
python web_vuln_scanner.py --help
```

I created this while studying web application security. The code shows how to make simple HTTP requests and parse responses for signs of problems. It's a starting point for understanding web pentesting tools.

Check the Python file for details and examples.

*Murteza Selim | Hands-on learning project | June 2026*