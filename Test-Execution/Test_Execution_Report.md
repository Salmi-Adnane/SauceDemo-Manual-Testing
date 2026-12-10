# Test Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | SauceDemo Manual Testing |
| Application | SauceDemo |
| Test Modules | Login, Products |
| Testing Type | Manual Testing |
| Execution Status | In Progress |
| Total Test Cases Executed | 20 |

## 2. Test Execution Summary

| Status | Count |
|---|---:|
| Passed | 20 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 0 |
| **Total** | **20** |

**Pass Rate:** 100%

### Module Summary

| Module | Total | Passed | Failed |
|---|---:|---:|---:|
| Login | 10 | 10 | 0 |
| Products | 10 | 10 | 0 |
| **Total** | **20** | **20** | **0** |

## 3. Test Execution Results

### 3.1 Login Module

| Test Case ID | Test Scenario | Status |
|---|---|---|
| TC_LOGIN_001 | Login with valid credentials | PASSED |
| TC_LOGIN_002 | Login with locked-out user | PASSED |
| TC_LOGIN_003 | Login with invalid username | PASSED |
| TC_LOGIN_004 | Login with invalid password | PASSED |
| TC_LOGIN_005 | Login with invalid username and password | PASSED |
| TC_LOGIN_006 | Login with empty username | PASSED |
| TC_LOGIN_007 | Login with empty password | PASSED |
| TC_LOGIN_008 | Login with empty username and password | PASSED |
| TC_LOGIN_009 | Login with uppercase username | PASSED |
| TC_LOGIN_010 | Login with uppercase password | PASSED |

### 3.2 Products Module

| Test Case ID | Test Scenario | Status |
|---|---|---|
| TC_PRODUCT_001 | Verify Products Page Display | PASSED |
| TC_PRODUCT_002 | Verify Product Names and Prices | PASSED |
| TC_PRODUCT_003 | Verify Product Images | PASSED |
| TC_PRODUCT_004 | Sort Products by Name (A to Z) | PASSED |
| TC_PRODUCT_005 | Sort Products by Name (Z to A) | PASSED |
| TC_PRODUCT_006 | Sort Products by Price (Low to High) | PASSED |
| TC_PRODUCT_007 | Sort Products by Price (High to Low) | PASSED |
| TC_PRODUCT_008 | Verify Product Details Page | PASSED |
| TC_PRODUCT_009 | Verify Add to Cart Button | PASSED |
| TC_PRODUCT_010 | Verify Shopping Cart Badge Update | PASSED |

## 4. Test Environment

- Application: SauceDemo
- URL: https://www.saucedemo.com/
- Testing Approach: Manual Testing
- Browser: [Enter browser name and version]
- Operating System: [Enter operating system]
- Test Account: standard_user

## 5. Defects Summary

No unexpected behavior was reported during the execution of the 20 test cases across the Login and Products modules.

| Metric | Count |
|---|---:|
| Defects Reported | 0 |
| Failed Test Cases | 0 |

## 6. Overall Test Conclusion

All 20 test cases across the Login and Products modules were executed successfully.

The application behaved as expected for all tested scenarios.

**Overall Pass Rate:** 100%

**Completed Modules:**
- Login
- Products

**Final Project Status:** In Progress

Additional modules, including Shopping Cart, Checkout, and Navigation, are planned for future testing.

## 7. Evidence

Screenshots are stored in the `Evidence/` directory.

Each screenshot is named according to its corresponding test case ID.

- Login evidence: TC_LOGIN_001_Passed.png to TC_LOGIN_010_Passed.png
- Products evidence: TC_PRODUCT_001_Passed.png to TC_PRODUCT_010_Passed.png
