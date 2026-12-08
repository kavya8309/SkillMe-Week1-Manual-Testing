# SkillMe – Week 1: Test Planning and Manual Testing

## 1. Project Overview

This project was completed as part of the SkillMe Software Quality Internship – Week 1 assignment. It focuses on test planning, manual functional testing, exploratory testing, test execution, and defect reporting using the SauceDemo web application.

## 2. Application Under Test

- **Application:** SauceDemo
- **URL:** https://www.saucedemo.com/
- **Testing Type:** Manual Functional Testing
- **Environment:** Windows 11, Google Chrome

## 3. Scope of Testing

The following application modules were tested:

- Login and Authentication
- Product Listing
- Product Sorting
- Shopping Cart
- Checkout
- Order Confirmation

## 4. Test Coverage

15 planned test cases were prepared and executed, covering:

- Happy Path Testing
- Edge Case Testing
- Negative Testing
- Input Validation
- Functional Testing

Exploratory testing was also performed using the `problem_user` account.

## 5. Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 15 |
| Passed | 14 |
| Failed | 0 |
| Partially Verified | 1 |
| Confirmed Bugs | 1 |
| Issues Requiring Confirmation | 1 |

## 6. Defects Identified

### BUG-001: Incorrect Product Images

- **Module:** Product Listing
- **Test Account:** `problem_user`
- **Actual Result:** All six products displayed the same incorrect image.
- **Expected Result:** Each product should display its corresponding image.
- **Status:** Confirmed

### BUG-002: Product Sorting Issue

- **Module:** Product Sorting
- **Test Account:** `problem_user`
- **Status:** Needs Confirmation

## 7. Project Deliverables

| File | Description |
|---|---|
| `Week1-Test-Plan.docx` | Test planning document |
| `Manual-Test-Cases.xlsx` | Planned manual test cases |
| `Week1-Test-Execution.xlsx` | Execution results, exploratory testing, bug report, and test summary |
| `Bug Report.xlsx` | Separate defect report |
| `invalid product image.png` | Evidence for BUG-001 |

## 8. Conclusion

Manual functional testing was performed on the main e-commerce workflow of SauceDemo. Test cases were executed, actual results were documented, and an observed defect was reported. One exploratory issue requires further confirmation.

