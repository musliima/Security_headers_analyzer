# HTTP Security Header Analyzer

Python CLI tool that analyzes HTTP response headers to identify missing security configurations on websites.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Security](https://img.shields.io/badge/Web-Security-green)
![CLI](https://img.shields.io/badge/Interface-CLI-lightgrey)

## ✨ Features

- 🔍 Analyze 10 HTTP security headers
- 🛡️ Detect missing security headers
- 📊 Export results to CSV and JSON
- 🕒 Record scan timestamps
- 🌐 Automatically add HTTPS to URLs
- ⚠️ Handle connection errors and timeouts
- 📋 Display a scan summary

## 🛠️ Technologies

**Python** · **Requests** · **HTTP** · **CSV** · **JSON**

## 🚀 Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/http-security-header-analyzer.git
cd http-security-header-analyzer
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the analyzer**

```bash
python main.py
```

## 💻 Usage

**Input:**

```text
Enter a website you want to check: example.com
```

**Example output:**

```text
Analyzing https://example.com...

Security Header Analysis
----------------------------------------
[FOUND]   X-Frame-Options: DENY
[FOUND]   Content-Security-Policy: default-src 'self'
[MISSING] Referrer-Policy
[MISSING] Permissions-Policy
...

Summary
----------------------------------------
Headers checked: 10
Found: 2
Missing: 8
----------------------------------------
```

*Illustrative output; actual results vary by website.*

## 📁 Project Structure

```text
http-security-header-analyzer/
├── main.py
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 Reports

Scan results are exported to:

- `resultsc.csv` — Appends scan history
- `resultsj.json` — Stores the latest scan

Each report includes the website, timestamp, header names, statuses, and values.

## 🎯 Purpose

Built to practice Python automation, HTTP fundamentals, web security, error handling, and structured data processing.

> **Note:** This tool checks header presence, not whether the header values are securely configured. Missing headers do not necessarily indicate exploitable vulnerabilities.
