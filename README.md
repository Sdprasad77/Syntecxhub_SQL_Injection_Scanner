SQL Injection Scanner

A Python-based web form inspection and SQL injection testing tool built for the Syntecxhub Cybersecurity Internship (Week 3 Task). This project demonstrates how automated scripts parse HTML forms, construct HTTP requests, and analyze server responses for common database error indicators in authorized lab environments.

Disclaimer & Ethical Use

This tool is created strictly for educational purposes and authorized security testing on permitted lab environments (such as DVWA or local test applications). Never run this script against live websites or systems without explicit written permission.

Features

• Automated Form Discovery: Uses requests and BeautifulSoup to extract <form> elements, HTTP methods (GET/POST), and <input> fields from a target URL.
• Dynamic Target Input: Accepts the target lab URL at runtime via command-line prompt.
• Database Error Detection: Inspects HTTP responses for common SQL syntax and quotation error indicators.
• Session Persistence: Uses requests.Session() with custom User-Agent headers to maintain session state across requests.

Prerequisites

• Python 3.8+
• requests
• beautifulsoup4

Installation

1. Clone this repository or download the source files:bash
git clone https://github.com/Sdprasad77/Syntecxhub_SQL_Injection_Scanner.git
cd Syntecxhub_SQL_Injection_Scanner
Use code with caution.
2. Install the required Python libraries:bash
pip install requests beautifulsoup4
Use code with caution.

Usage

1. Run the script in your terminal:bash
python scan.py
Use code with caution.
2. When prompted, enter the URL of your local or authorized lab target (for example, your local DVWA SQL Injection module):text
Enter the target URL to scan: http://127.0.0
Use code with caution.
3. Review the terminal output for detected forms and response indicators.

Remediation & Prevention

To protect web applications against SQL injection vulnerabilities:
• Use Parameterized Queries (Prepared Statements): Separate SQL logic from user-supplied data so inputs are never executed as commands.
• Input Validation: Enforce strict allow-lists for expected data types and formats.
• Generic Error Messages: Disable verbose database error output in production environments.
