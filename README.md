# Titan Supernova – Web Vulnerability Scanner

Titan Supernova is a Python-based web application vulnerability scanner developed for academic and authorized security testing purposes. The system combines custom scanning logic with industry-standard security tools to detect common and critical web vulnerabilities, correlate findings with known CVEs, and generate structured reports.

The scanner supports multiple operational modes (Speed, Stealth, and In-Depth) to balance performance and scan coverage, making it suitable for quick assessments as well as comprehensive security analysis.


#Project Directory Tree

.env
requirements.txt
titan_supernova/
├── _init_.py
├── core.py
├── app.py
├── ai_agent.py
└── templates/
    ├── index.html
    ├── report.html
    └── status.html


---

## How to Run

Follow the steps below *exactly as written*.

### Step 1: Create and Activate the Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

Step 2: Start OWASP ZAP (Separate Terminal)
zaproxy -daemon -port 8080 -config api.disablekey=true


Step 3: Start the Application
pkill -f "titan_supernova.app" || true
python -m titan_supernova.app


Project Structure Overview

core.py
Contains the main scanning engine, vulnerability detection logic, CVE correlation, scan modes, and tool orchestration.

app.py
Application entry point and web interface logic.

ai_agent.py
Handles optional AI-based analysis and summarization of scan results.

templates/
HTML templates used for the web interface and report generation.

requirements.txt
Lists all Python dependencies required to run the project.

.env
Environment configuration file



Scan Modes

Speed Mode
Designed for fast scans with limited depth. Typical execution time ranges from 5 to 15 minutes.

Stealth Mode
Performs deeper scans with reduced aggressiveness and lower concurrency. Typical execution time ranges from 15 to 45 minutes.

In-Depth Mode
Executes comprehensive scanning with maximum coverage and active testing. Execution time may extend up to several hours depending on the target.

Disclaimer

This tool is intended for authorized security testing and educational use only.
Do not scan systems or applications without explicit permission from the owner.
