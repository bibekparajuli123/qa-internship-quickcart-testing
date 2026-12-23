# Week 3: Test Automation

Automated end-to-end tests built with **Python, Selenium WebDriver, and Pytest** using the Page Object Model (POM). Because QuickCart is a hypothetical app, scripts were run against **Sauce Demo**.

## What’s Included
- Automation test suite (`BasePage`, `LoginPage`, `InventoryPage`, `CartPage`, `CheckoutPage`)
- `conftest.py` (includes screenshot-on-failure hook)
- `pytest.ini` (configured with test markers)
- `QuickCart_Automation_Report_Week3.docx`

## Execution Summary
- Explicit waits used throughout (no `time.sleep()`).
- **Full suite:** 14 / 14 passed in **48.69s**
- **Smoke suite:** 3 / 3 passed in **14.93s**
- **Defects found:** 0
