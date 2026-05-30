# FUTURE_CS_03 — API Security Risk Analysis Report

![Track](https://img.shields.io/badge/Track-Cyber%20Security-blue)
![Task](https://img.shields.io/badge/Task-03-orange)
![Internship](https://img.shields.io/badge/Internship-Future%20Interns-yellow)
![Status](https://img.shields.io/badge/Status-Completed-green)

---

## About This Project

This project was completed as part of the Future Interns
Cyber Security Internship — Task 3 (2026).

It involves performing a read-only API Security Risk Analysis
on two public demo APIs following OWASP API Security Top 10
guidelines and producing a professional security report.

---

## APIs Tested

| API | URL | Type |
|-----|-----|------|
| JSONPlaceholder | https://jsonplaceholder.typicode.com | Fake REST API |
| ReqRes | https://reqres.in | Real Response API |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Postman | API endpoint testing and inspection |
| curl (Kali Linux) | Command-line API requests and header inspection |
| Kali Linux Terminal | Saving and analyzing API responses |
| MS Word + PDF | Professional report creation |
| GitHub | Project documentation and submission |

---

## Scope

- Testing public and demo APIs only
- Read-only requests (GET, safe POST as documented)
- Documentation based analysis
- Header, token and response inspection
- No exploitation or bypass attempts
- No flooding or DoS testing

---

## Methodology
Step 1 → Selected public demo APIs for testing
Step 2 → Reviewed official API documentation
Step 3 → Tested all endpoints using Postman
Step 4 → Tested endpoints with and without authentication
Step 5 → Inspected API responses for excessive data exposure
Step 6 → Checked security headers using Postman and curl
Step 7 → Identified risks based on OWASP API Security Top 10
Step 8 → Classified each risk by severity level
Step 9 → Documented all findings in professional PDF report

---

## Risk Summary

| No | Risk | Affected API | Severity | OWASP |
|----|------|-------------|----------|-------|
| 1 | Unauthenticated Access to User Data | JSONPlaceholder | HIGH | API2 |
| 2 | Unauthenticated POST and DELETE | JSONPlaceholder | HIGH | API1 |
| 3 | Excessive Data Exposure | JSONPlaceholder | HIGH | API3 |
| 4 | CORS Wildcard Misconfiguration | Both | HIGH | API7 |
| 5 | XSS Protection Disabled | ReqRes | MEDIUM | API7 |
| 6 | Sensitive Technology Disclosure | ReqRes | MEDIUM | API7 |
| 7 | Weak Token Authentication | ReqRes | MEDIUM | API2 |
| 8 | Information Disclosure in Errors | ReqRes | MEDIUM | API9 |
| 9 | No Input Validation | JSONPlaceholder | LOW | API6 |

---

## Key Findings

### JSONPlaceholder
- Zero authentication required on all endpoints
- POST and DELETE operations work without any token
- Full user data returned including address and company
- CORS wildcard allows requests from any domain
- No input validation on POST requests

### ReqRes
- API key required but no user level authorization
- XSS protection explicitly disabled in headers
- Static token returned with no expiry time
- Sensitive trial information exposed in headers
- Error messages reveal internal API field structure

---

## Folder Structure
FUTURE_CS_03/
├── api-responses/                    → Saved JSON responses
│     ├── jsonplaceholder_users.json
│     ├── jsonplaceholder_user1.json
│     ├── jsonplaceholder_posts.json
│     ├── jsonplaceholder_post_noauth.json
│     ├── jsonplaceholder_delete_noauth.json
│     ├── jsonplaceholder_headers.txt
│     ├── reqres_users.json
│     ├── reqres_user2.json
│     ├── reqres_login.json
│     ├── reqres_login_nopassword.json
│     ├── reqres_register_nopassword.json
│     └── reqres_headers.txt
│
├── analysis/                         → Risk analysis files
│     └── security_risks.txt
│
├── screenshots/                      → Postman evidence
│     ├── jsonplaceholder_users.png
│     ├── jsonplaceholder_user1.png
│     ├── jsonplaceholder_posts.png
│     ├── jsonplaceholder_post_noauth.png
│     ├── jsonplaceholder_delete_noauth.png
│     ├── jsonplaceholder_headers.png
│     ├── reqres_users.png
│     ├── reqres_user2.png
│     ├── reqres_noauth_access.png
│     ├── reqres_headers.png
│     ├── reqres_login_token.png
│     ├── reqres_login_nopassword.png
│     └── reqres_register_nopassword.png
│
├── report/                           → Final PDF report
│     └── API_Security_Risk_Analysis_FutureInterns_2026.pdf
│
└── README.md                         → Project overview
---

## Deliverables

- API Security Risk Analysis Report (PDF)
- Raw API response files (JSON and TXT)
- Evidence screenshots from Postman
- Security risk analysis documentation

---

## Internship Details

| Detail | Info |
|--------|------|
| Organization | Future Interns |
| Track | Cyber Security |
| Track Code | CS |
| Task Number | 03 |
| Repository | FUTURE_CS_03 |
| Completed | May 2026 |

---

## References

- [OWASP API Security Top 10](https://github.com/OWASP/API-Security)
- [API Security Checklist](https://github.com/shieldfy/API-Security-Checklist)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com)
- [ReqRes](https://reqres.in)
- [Public APIs](https://github.com/public-apis/public-apis)

---

*Report prepared as part of Future Interns Cyber Security Internship — Task 3 — May 2026*
