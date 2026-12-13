# Test Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | SauceDemo Manual Testing |
| Application | SauceDemo |
| Test Type | Manual Functional Testing |
| Testing Approach | Black-Box Testing |
| Test Environment | SauceDemo Web Application |
| Test Execution | Completed for 5 Modules |

## 2. Overall Test Execution Summary

| Module | Total | Passed | Failed | Pass Rate |
|---|---:|---:|---:|---:|
| Login | 10 | 10 | 0 | 100% |
| Products | 10 | 10 | 0 | 100% |
| Shopping Cart | 10 | 10 | 0 | 100% |
| Checkout | 10 | 10 | 0 | 100% |
| Navigation | 10 | 9 | 1 | 90% |
| **Total** | **50** | **49** | **1** | **98%** |

## 3. Login Module Results

- Total Test Cases: 10
- Passed: 10
- Failed: 0
- Pass Rate: 100%
- Status: Completed

Test coverage:
- Valid login credentials.
- Locked-out user.
- Invalid username and password.
- Empty input validation.
- Case sensitivity validation.

## 4. Products Module Results

- Total Test Cases: 10
- Passed: 10
- Failed: 0
- Pass Rate: 100%
- Status: Completed

Test coverage:
- Products page display.
- Product names and prices.
- Product images.
- Sorting by name and price.
- Product details.
- Add to Cart functionality.
- Shopping cart badge updates.

## 5. Shopping Cart Module Results

- Total Test Cases: 10
- Passed: 10
- Failed: 0
- Pass Rate: 100%
- Status: Completed

Test coverage:
- Shopping cart page display.
- Product information and quantity.
- Remove product functionality.
- Cart badge updates.
- Multiple products.
- Continue Shopping navigation.
- Checkout navigation.
- Empty shopping cart.

## 6. Checkout Module Results

- Total Test Cases: 10
- Passed: 10
- Failed: 0
- Pass Rate: 100%
- Status: Completed

Test coverage:
- Checkout Information page.
- Valid customer information.
- Required field validation.
- Checkout Overview product information.
- Price and tax calculation.
- Cancel functionality.
- Finish order functionality.
- Order confirmation message.

## 7. Navigation Module Results

- Total Test Cases: 10
- Passed: 9
- Failed: 1
- Pass Rate: 90%
- Status: Completed with 1 reported defect.

Test coverage:
- Main menu display.
- All Items navigation.
- About link navigation.
- Logout functionality.
- Login after logout.
- Menu close button.
- Reset App State.
- Shopping Cart navigation.
- Browser Back navigation.
- Browser Forward navigation.

### Failed Test Case

**Test Case ID:** TC_NAV_007

**Title:** Verify Reset App State Functionality

**Actual Result:**

After clicking Reset App State, the shopping cart badge disappeared successfully. However, the product button remained in the "Remove" state instead of returning to "Add to cart".

**Related Bug ID:** BUG_NAV_001

**Severity:** Medium

**Priority:** High

**Status:** New

## 8. Bug Summary

| Bug ID | Description | Severity | Priority | Status |
|---|---|---|---|---|
| BUG_NAV_001 | Product button remains in Remove state after Reset App State | Medium | High | New |

**Total Bugs Identified:** 1

## 9. Test Evidence

Screenshots are organized in the `Evidence/` directory.

Naming convention:

`TC_[MODULE]_[NUMBER]_[STATUS].png`

Examples:
- TC_LOGIN_001_Passed.png
- TC_PRODUCT_001_Passed.png
- TC_CART_001_Passed.png
- TC_CHECKOUT_001_Passed.png
- TC_NAV_001_Passed.png
- TC_NAV_007_Failed.png

## 10. Conclusion

Manual functional testing was completed across five SauceDemo application modules.

A total of 50 test cases were executed:
- 49 test cases passed.
- 1 test case failed.
- 1 defect was documented.

The overall pass rate is 98%.

The identified defect concerns the Reset App State functionality and is documented in BUG_NAV_001.

**Overall Test Execution Status:** Completed

**Overall Pass Rate:** 98%

**Defect Status:** 1 New Defect
