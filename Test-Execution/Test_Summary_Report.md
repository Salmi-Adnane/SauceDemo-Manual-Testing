# Test Summary Report – SauceDemo

## 1. Project Overview

| Field | Details |
|---|---|
| Project Name | SauceDemo Manual Testing |
| Application Under Test | SauceDemo |
| Testing Type | Manual Functional Testing |
| Testing Approach | Black-Box Testing |
| Total Modules | 5 |
| Total Test Cases | 50 |
| Report Status | Completed |

## 2. Testing Objectives

The main objectives of this testing project were to:

- Validate the main functionalities of SauceDemo.
- Verify application behavior against expected results.
- Identify and document functional defects.
- Evaluate the results of test execution.
- Provide structured QA documentation and test evidence.

## 3. Testing Scope

The following modules were tested:

| Module | Test Cases | Passed | Failed |
|---|---:|---:|---:|
| Login | 10 | 10 | 0 |
| Products | 10 | 10 | 0 |
| Shopping Cart | 10 | 10 | 0 |
| Checkout | 10 | 10 | 0 |
| Navigation | 10 | 9 | 1 |
| **Total** | **50** | **49** | **1** |

## 4. Test Execution Results

| Metric | Result |
|---|---:|
| Total Test Cases | 50 |
| Passed | 49 |
| Failed | 1 |
| Blocked | 0 |
| Not Executed | 0 |
| Pass Rate | 98% |
| Fail Rate | 2% |

## 5. Defects Identified

One defect was identified during test execution.

| Field | Details |
|---|---|
| Bug ID | BUG_NAV_001 |
| Related Test Case | TC_NAV_007 |
| Module | Navigation |
| Severity | Medium |
| Priority | High |
| Status | New |

**Defect Summary:**

After clicking Reset App State, the shopping cart badge disappears, but the product button remains "Remove" instead of returning to "Add to cart".

**Expected Result:**

The application should reset the product button state along with the shopping cart state.

**Actual Result:**

The cart badge disappears, but the product button remains "Remove".

## 6. Testing Activities Performed

The following QA activities were performed:

- Test planning.
- Test scenario and test case design.
- Manual test execution.
- Actual result documentation.
- Pass/Fail status assignment.
- Screenshot evidence collection.
- Defect identification and reporting.
- Test metrics calculation.
- Test summary preparation.

## 7. Test Evidence

Screenshots were organized in the Evidence directory using the test case IDs as filenames.

Examples:

- TC_LOGIN_001_Passed.png
- TC_PRODUCT_001_Passed.png
- TC_CART_001_Passed.png
- TC_CHECKOUT_001_Passed.png
- TC_NAV_007_Failed.png

## 8. Risks and Limitations

- Testing was limited to the documented functional scope.
- One unresolved defect remains in the Navigation module.
- No automated testing has been included in this project.
- API and performance testing are outside the current scope.

## 9. Recommendations

- Investigate and fix BUG_NAV_001.
- Execute regression testing after the correction.
- Expand test coverage with additional negative and edge cases.
- Consider future API testing using Postman.
- Consider future UI automation using Selenium or Playwright.

## 10. Final Conclusion

The SauceDemo Manual Testing project completed 50 test cases across five functional modules.

A total of 49 test cases passed and one test case failed, resulting in an overall pass rate of 98%.

One defect, BUG_NAV_001, remains in New status and requires further investigation and retesting.

This project demonstrates practical skills in manual functional testing, test documentation, execution reporting, defect management, and QA metrics analysis.
