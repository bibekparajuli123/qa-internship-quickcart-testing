# QuickCart — QA Testing Internship Portfolio

Six-week quality assurance portfolio covering test planning, test case design, UI automation, defect tracking, regression testing, and final QA evaluation for **QuickCart**, a hypothetical B2C e-commerce web application (browse, cart, checkout/payment, and admin panel).

**Author:** Bibek Parajuli — QA Test Intern  
**Completed:** December 23, 2026  

---

## Project Summary by Week

| Week | Focus | Highlights | Folder |
| --- | --- | --- | --- |
| Week 1 | Test Planning & Strategy | 10-section test plan (6 FR, 6 NFR, 8-week schedule, risks, defect process) | [`week-1/`](week-1/) |
| Week 2 | Test Case Design | 100 test cases across FR-01 (Login/Auth) and FR-03 (Cart); 100% rule coverage | [`week-2/`](week-2/) |
| Week 3 | Automation Scripts | Python + Selenium + Pytest (POM) on Sauce Demo; 14/14 passed in 48.69s | [`week-3/`](week-3/) |
| Week 4 | Defect Reporting & Tracking | Simulated manual cycle: 23 executed (17 pass, 6 fail, 2 blocked), 5 defects logged | [`week-4/`](week-4/) |
| Week 5 | Regression Testing | Simulated regression cycle after hypothetical fixes ([X] run, [X] pass, [X] fail) | [`week-5/`](week-5/) |
| Week 6 | Final Evaluation & Presentation | Consolidated 6-week QA evaluation report (`.docx`) and slide deck (`.pptx`) | [`week-6/`](week-6/) |

---

## Key Metrics Snapshot

- **Test Cases Designed (Week 2):** 100 total (55 Login/Registration/Reset, 45 Shopping Cart)  
  *Breakdown:* 24 Functional · 28 Boundary · 35 Negative · 13 Edge
- **Automated Tests (Week 3 — Sauce Demo):** 14 / 14 passed in **48.69s** · 3-test smoke suite passed in **14.93s** · 0 defects found
- **Manual Execution Cycle (Week 4 — Simulated):** 25 planned, 23 executed (17 Passed, 6 Failed, 2 Blocked) · **5 defects logged** (`BUG-001` to `BUG-005`)
- **Regression Cycle (Week 5 — Simulated):** [X] executed · [XX%] pass rate · Verdict: [Go / Hold Release]

---

## Repository Structure

```text
qa-internship-quickcart-testing/
├── README.md
├── week-1/
│   ├── README.md
│   └── QuickCart_Test_Plan_Week1.docx
├── week-2/
│   ├── README.md
│   ├── QuickCart_TestCases_Week2_Report.docx
│   └── [2 Excel test case files (.xlsx)]
├── week-3/
│   ├── README.md
│   ├── QuickCart_Automation_Report_Week3.docx
│   ├── conftest.py
│   ├── pytest.ini
│   └── [pages/, tests/, and supporting scripts]
├── week-4/
│   ├── README.md
│   └── Defect_Reporting_Bug_Tracking.docx
├── week-5/
│   ├── README.md
│   ├── [Week 5 report filename].docx
│   ├── regression_test_suite.csv
│   └── defect_log.md
└── week-6/
    ├── README.md
    ├── QuickCart_Final_QA_Evaluation_Report.docx
    └── QuickCart_Final_QA_Presentation.pptx
