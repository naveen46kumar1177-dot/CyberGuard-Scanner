# Vulnerability Scanner

## Project Description
A simple Python mini project that checks selected TCP ports and common HTTP security headers on a target that you own or are authorized to test.

## Features
- Checks selected common TCP ports.
- Reports ports that accept a connection.
- Checks common HTTP security headers.
- Displays the Server response header when available.
- Saves observations to `vulnerability_report.txt`.

## Requirements
- Python 3
- No third-party packages are required.

## How to Run
1. Save or download `vulnerability_scanner.py`.
2. Open a terminal in the project folder.
3. Run:
   ```bash
   python vulnerability_scanner.py
   ```
4. Enter an authorized hostname.
5. Optionally enter an HTTP or HTTPS URL.
6. Review the generated `vulnerability_report.txt`.

## Safety
Only scan systems you own or have explicit permission to test. An open port or missing security header is an observation for further review, not automatic proof of a vulnerability.

## Technologies
Python 3, socket, urllib.request, datetime.
