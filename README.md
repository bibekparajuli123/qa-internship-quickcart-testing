<div align="center">

# QuickCart — QA Testing Portfolio

**End-to-end manual and automated testing across a 6-week e-commerce QA lifecycle**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](week-3/)
[![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?style=flat-square&logo=selenium&logoColor=white)](week-3/)
[![Pytest](https://img.shields.io/badge/Pytest-POM-0A9EDC?style=flat-square&logo=pytest&logoColor=white)](week-3/)
[![Manual QA](https://img.shields.io/badge/Manual_QA-Design_%26_Regression-2B3A4A?style=flat-square)](week-2/)
[![Status](https://img.shields.io/badge/Status-Completed-2E7D32?style=flat-square)](week-6/)

</div>

---

## Overview

Six weeks of QA work for **QuickCart**, a hypothetical B2C e-commerce web app (browse, cart, checkout/payment, admin panel).

```mermaid
flowchart LR
    W1["W1<br/>Test Plan"] --> W2["W2<br/>100 Cases"]
    W2 --> W3["W3<br/>Automation"]
    W3 --> W4["W4<br/>Defects"]
    W4 --> W5["W5<br/>Regression"]
    W5 --> W6["W6<br/>Final Report"]
```

> **Note:** Week 3 automation ran on **[Sauce Demo](https://www.saucedemo.com/)** (QuickCart isn’t live). Weeks 4 and 5 document simulated manual cycles and are labeled as such.

---

## Deliverables & Key Results

| Week | Focus | Key Outcome | Folder |
| :---: | :--- | :--- | :---: |
| **01** | Test Planning | 10-section plan (6 FR, 6 NFR, 8-week schedule, risks) | [`week-1/`](week-1/) |
| **02** | Test Case Design | **100 cases** (55 Auth, 45 Cart) · 100% rule coverage | [`week-2/`](week-2/) |
| **03** | UI Automation | **14/14 passed** in 48.69s · smoke **3/3** in 14.93s (POM) | [`week-3/`](week-3/) |
| **04** | Defect Tracking | 23 executed (17 pass, 6 fail, 2 blocked) · **5 bugs logged** | [`week-4/`](week-4/) |
| **05** | Regression Testing | [X] run · [XX%] pass rate · Verdict: [Go / Hold] | [`week-5/`](week-5/) |
| **06** | Capstone Evaluation | Final QA report (`.docx`) & slide deck (`.pptx`) | [`week-6/`](week-6/) |

---

## Structure

```text
qa-internship-quickcart-testing/
├── README.md
├── week-1/   # Test plan (.docx)
├── week-2/   # 2 Excel suites + summary report (.docx)
├── week-3/   # Python/Selenium/Pytest POM suite + report (.docx)
├── week-4/   # Defect tracking report (.docx)
├── week-5/   # Regression report (.docx), CSV suite, defect_log.md
└── week-6/   # Final QA report (.docx) + slide deck (.pptx)
```

*Each folder includes its own `README.md` with details and results. Start with [`week-6/`](week-6/) for the final overview or [`week-3/`](week-3/) for automation code and setup steps.*

---

**Stack:** Python · Selenium WebDriver · Pytest (POM) · Excel · Word · PowerPoint · CSV · Markdown
