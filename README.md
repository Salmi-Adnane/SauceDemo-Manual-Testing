# 🧪 SauceDemo – Manual Testing Portfolio

## 📌 Project Overview

This project demonstrates practical skills in **Manual Software Testing and Functional Quality Assurance (QA)** using the SauceDemo demo e-commerce application.

The objective is to validate the main functionalities of an e-commerce application, identify potential defects, execute test cases, and document testing results using structured QA documentation.

**Application Under Test:** [SauceDemo](https://www.saucedemo.com/)

**Testing Type:** Manual Functional Testing

**Testing Approach:** Black-Box Testing

**Project Status:** Test Execution Completed – 5 Modules

---

## 🎯 Project Objectives

- Validate the main functionalities of an e-commerce application.
- Design and execute structured manual test cases.
- Verify positive and negative scenarios.
- Identify, document, and report software defects.
- Validate user navigation and application behavior.
- Capture screenshots as test execution evidence.
- Produce professional QA documentation.

---

## 🛠️ Testing Scope

The project covers five functional modules:

| Module | Description | Test Cases |
|---|---|---:|
| Login | Authentication and input validation | 10 |
| Products | Product listing, details, and sorting | 10 |
| Shopping Cart | Cart operations and product management | 10 |
| Checkout | Customer information and order processing | 10 |
| Navigation | Menu, navigation, logout, and application state | 10 |
| **Total** | **5 Modules** | **50** |

---

## 🧪 Testing Activities

### 1. Login Module

- Login with valid credentials.
- Login with invalid username.
- Login with invalid password.
- Locked-out user validation.
- Empty username and password validation.
- Case sensitivity validation.

### 2. Products Module

- Products page display.
- Product names and prices verification.
- Product images verification.
- Sorting products alphabetically.
- Sorting products by price.
- Product details verification.
- Add to Cart functionality.
- Shopping cart badge updates.

### 3. Shopping Cart Module

- Shopping cart page display.
- Product information verification.
- Product quantity verification.
- Remove product functionality.
- Cart badge updates.
- Adding multiple products.
- Continue Shopping navigation.
- Checkout navigation.
- Empty shopping cart validation.

### 4. Checkout Module

- Checkout Information page display.
- Valid customer information.
- First Name required validation.
- Last Name required validation.
- Postal Code required validation.
- Checkout Overview product information.
- Price and tax calculation.
- Cancel button functionality.
- Finish order functionality.
- Order confirmation message.

### 5. Navigation Module

- Main menu display.
- All Items navigation.
- About link navigation.
- Logout functionality.
- Login after logout.
- Menu close button.
- Reset App State functionality.
- Shopping Cart navigation.
- Browser Back navigation.
- Browser Forward navigation.

---

## 📊 Test Execution Summary

A total of **50 test cases** were executed across five functional modules.

| Module | Total | Passed | Failed | Pass Rate |
|---|---:|---:|---:|---:|
| Login | 10 | 10 | 0 | 100% |
| Products | 10 | 10 | 0 | 100% |
| Shopping Cart | 10 | 10 | 0 | 100% |
| Checkout | 10 | 10 | 0 | 100% |
| Navigation | 10 | 9 | 1 | 90% |
| **Total** | **50** | **49** | **1** | **98%** |

### Overall Results

- **Total Test Cases:** 50
- **Passed:** 49
- **Failed:** 1
- **Blocked:** 0
- **Not Executed:** 0
- **Overall Pass Rate:** 98%
- **Defects Identified:** 1

For detailed results, see [Test Execution Report](Test-Execution/Test_Execution_Report.md).

For additional analysis, see [Test Metrics](Test-Execution/Test_Metrics.md).

For the final execution overview, see [Test Summary Report](Test-Execution/Test_Summary_Report.md).

---

## 🐞 Defect Reporting

During Navigation Module execution, one defect was identified.

### BUG_NAV_001 – Reset App State Does Not Reset Product Button State

| Field | Details |
|---|---|
| Bug ID | BUG_NAV_001 |
| Module | Navigation |
| Related Test Case | TC_NAV_007 |
| Severity | Medium |
| Priority | High |
| Status | New |

**Description:**

After clicking Reset App State, the shopping cart badge disappeared successfully. However, the product button remained in the "Remove" state instead of returning to "Add to cart".

**Expected Result:**

The application should reset the shopping cart and restore the product button to its initial "Add to cart" state.

**Actual Result:**

The cart badge disappeared, but the product button remained in the "Remove" state.

**Detailed Bug Report:** [BUG_NAV_001](Bug-Reports/BUG_NAV_001.md)

**Related Documentation:**
- [Bug Life Cycle](Bug-Reports/Bug_Life_Cycle.md)
- [Bug Tracking Report](Bug-Reports/Bug_Tracking_Report.md)

**Note:** The defect remains unresolved. No fix or successful retest has been confirmed.

---

## 📁 Project Structure

```text
saucedemo-manual-testing/
│
├── README.md
│
├── Test-Plan/
│   └── Test_Plan.md
│
├── Test-Cases/
│   ├── Login_Test_Cases.md
│   ├── Products_Test_Cases.md
│   ├── Shopping_Cart_Test_Cases.md
│   ├── Checkout_Test_Cases.md
│   └── Navigation_Test_Cases.md
│
├── Test-Execution/
│   ├── Test_Execution_Report.md
│   ├── Test_Metrics.md
│   └── Test_Summary_Report.md
│
├── Bug-Reports/
│   ├── BUG_NAV_001.md
│   ├── Bug_Life_Cycle.md
│   └── Bug_Tracking_Report.md
│
└── Evidence/
    ├── TC_LOGIN_001_Passed.png
    ├── TC_PRODUCT_001_Passed.png
    ├── TC_CART_001_Passed.png
    ├── TC_CHECKOUT_001_Passed.png
    ├── TC_NAV_001_Passed.png
    └── TC_NAV_007_Failed.png
```

*Note: The Evidence directory contains screenshots associated with the executed test cases. The filenames above are examples.*

---

## 📸 Test Evidence

Screenshots are used to document actual test execution results and provide visual evidence.

**Evidence Naming Convention:**

```text
TC_[MODULE]_[NUMBER]_[STATUS].png
```

Examples:

```text
TC_LOGIN_001_Passed.png
TC_PRODUCT_001_Passed.png
TC_CART_001_Passed.png
TC_CHECKOUT_001_Passed.png
TC_NAV_001_Passed.png
TC_NAV_007_Failed.png
```

---

## 📚 QA Documentation

| Document | Description |
|---|---|
| [Test Plan](Test-Plan/Test_Plan.md) | Testing objectives, scope, and approach |
| [Login Test Cases](Test-Cases/Login_Test_Cases.md) | Login test scenarios and results |
| [Products Test Cases](Test-Cases/Products_Test_Cases.md) | Products test scenarios and results |
| [Shopping Cart Test Cases](Test-Cases/Shopping_Cart_Test_Cases.md) | Cart test scenarios and results |
| [Checkout Test Cases](Test-Cases/Checkout_Test_Cases.md) | Checkout test scenarios and results |
| [Navigation Test Cases](Test-Cases/Navigation_Test_Cases.md) | Navigation test scenarios and results |
| [Test Execution Report](Test-Execution/Test_Execution_Report.md) | Actual execution results and statistics |
| [Test Metrics](Test-Execution/Test_Metrics.md) | Test execution metrics and percentages |
| [Test Summary Report](Test-Execution/Test_Summary_Report.md) | Final testing overview |
| [Bug Report](Bug-Reports/BUG_NAV_001.md) | Detailed defect description |
| [Bug Life Cycle](Bug-Reports/Bug_Life_Cycle.md) | Defect management process |
| [Bug Tracking Report](Bug-Reports/Bug_Tracking_Report.md) | Defect tracking and status overview |

---

## 💡 Skills Demonstrated

### Manual Testing

- Functional Testing
- Positive and Negative Testing
- Black-Box Testing
- UI Testing
- Validation Testing
- Regression Testing concepts
- End-to-End Testing concepts

### Test Documentation

- Test Planning
- Test Case Design
- Test Execution
- Actual vs Expected Results
- Bug Reporting
- Test Evidence Management
- Test Summary Reporting

### Quality Assurance

- Defect Identification
- Severity and Priority Classification
- Bug Life Cycle Documentation
- Test Result Analysis
- Functional Validation
- Application Behavior Verification

---

## 🚀 Future Improvements

Planned enhancements to extend this portfolio:

- Expand test coverage with additional edge cases.
- Re-test documented defects after fixes.
- Introduce API testing using Postman.
- Develop automated test scripts using Selenium or Playwright.
- Explore AI-assisted test case generation and test analysis.

---

## 👨‍💻 Author

**QA Engineer | Software Testing & Quality Assurance**

GitHub: [Salmi-Adnane](https://github.com/Salmi-Adnane)

LinkedIn: [Adnane Salmi](https://www.linkedin.com/in/salmi-adnane/)

---

## ⭐ Project Conclusion

This project demonstrates a structured approach to manual functional testing through the design and execution of 50 test cases across five functional modules.

The execution resulted in 49 passed test cases and one identified defect, achieving an overall pass rate of 98%.

It reflects practical QA activities, including test design, execution, defect reporting, evidence collection, test metrics, and results analysis.

**Project Status:** Test Execution Completed – 5 Modules.

**Overall Test Pass Rate:** 98%.

**Open Defects:** 1.
