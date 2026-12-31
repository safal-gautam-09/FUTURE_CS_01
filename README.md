# Future Interns – Cyber Security Task 1 (FUTURE_CS_01)

# Vulnerability Assessment Report for a Web Application

# Assessment target: 
OWASP Juice Shop hosted locally at http[:][/][/]localhost[:]3000

# Environment: 
Windows 11

# Assessment date: 
31 December 2026

# Tools: 
Google Chrome DevTools, OWASP ZAP 2.17.1, Nmap 7.993, Npcap 1.90

# Project overview
This repository documents a read-only, non-destructive assessment of a locally hosted OWASP Juice Shop practice application. The work included inspection of HTTP response headers and cookies, passive traffic analysis with OWASP ZAP, and a basic TCP connection check of the local machine with Nmap.

# Scope clarification: 
This assessment was performed against a local practice instance, not an externally hosted live website.

# Tools used
- Chrome DevTools: inspected HTTP response headers, cookies and browser security information.
- OWASP ZAP 2.17.1: Manual Explore / passive inspection only.
- Nmap 7.993: checked TCP port 3000 on 127.0.0.1.
- Npcap 1.90: installed for Nmap packet-capture support.
- OWASP Juice Shop: local practice application launched with Node.js.

# Nmap command and result
Command:
nmap -sT -p 3000 127.0.0.1

# Observed result:
Host is up (0.00s latency).
PORT     STATE SERVICE
3000/tcp open  ppp
Nmap done: 1 IP address (1 host up) scanned in 0.19 seconds
Port 3000 was accepting TCP connections on the local machine. The ppp label is Nmap's port-based service label and does not independently identify the application.

# Key observations
The ZAP passive scan reported potential observations including:
- Content Security Policy (CSP) Header Not Set (Medium, High confidence).
- Cross-Domain Misconfiguration (Medium, Medium confidence).
- Missing Anti-clickjacking Header on a Socket.IO endpoint (Medium, Medium confidence).
- Session ID in URL Rewrite on a Socket.IO connection (Medium, High confidence; may be a transport connection ID, not an authentication token).
- Private IP Disclosure (Low, Medium confidence).
- Timestamp Disclosure – Unix (Low, Low confidence).
- X-Content-Type-Options Header Missing on a Socket.IO polling endpoint (Low, Medium confidence).
- Modern Web Application (informational).

These are scanner observations and have not all been verified as exploitable vulnerabilities.
Alerts associated with a Google third-party resource were excluded from target findings.

# Repository structure

FUTURE_CS_01/

├── README.md

├── Vulnerability_Assessment_Report.pdf

└── evidence
    ├── 01-http-request-details.png
    ├── 02-http-response-headers.png
    ├── 03-cookie-inspection.png
    ├── 04-security-overview.png
    ├── 05-zap-passive-scan-alerts.png
    └── 06-nmap-localhost-scan.png

# Evidence
Genuine screenshots captured during my assessment were saved to the evidence/ folder and update evidence-log.md.

# Limitations
- Local practice application only; not a production website.
- Passive inspection and a single-port local TCP check only.
- No active scanning, exploitation, brute force or authentication testing.
- ZAP alerts require verification and contextual review.
- Nmap checked only 127.0.0.1:3000.

# Disclaimer
This repository is for educational and defensive cybersecurity documentation. Testing was limited to the locally hosted practice application. Do not scan systems without explicit authorization.
