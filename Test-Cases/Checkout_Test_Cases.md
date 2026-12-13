# Checkout Module – Test Cases

## 1. Test Case: TC_CHECKOUT_001

**Title:** Verify Checkout Information Page Display

**Preconditions:** User is logged in and has added a product to the cart.

**Test Steps:**
1. Open the Shopping Cart.
2. Click Checkout.
3. Verify that the Checkout: Your Information page is displayed.

**Expected Result:** The Checkout Information page should be displayed with First Name, Last Name, and Zip/Postal Code fields.

**Actual Result:** The Checkout: Your Information page was displayed successfully with the First Name, Last Name, and Zip/Postal Code fields.

**Status:** PASSED.

---

## 2. Test Case: TC_CHECKOUT_002

**Title:** Verify Checkout with Valid Customer Information

**Preconditions:** User is on the Checkout Information page.

**Test Steps:**
1. Enter a valid First Name.
2. Enter a valid Last Name.
3. Enter a valid Zip/Postal Code.
4. Click Continue.

**Expected Result:** The application should navigate to the Checkout Overview page.

**Actual Result:** After entering valid customer information and clicking Continue, the application successfully navigated to the Checkout: Overview page.

**Status:** PASSED.

---

## 3. Test Case: TC_CHECKOUT_003

**Title:** Verify Checkout with Empty First Name

**Preconditions:** User is on the Checkout Information page.

**Test Steps:**
1. Leave First Name empty.
2. Enter a valid Last Name.
3. Enter a valid Zip/Postal Code.
4. Click Continue.

**Expected Result:** The application should display a validation message indicating that First Name is required.

**Actual Result:** The application displayed the validation error: "Error: First Name is required" when the First Name field was left empty.

**Status:** PASSED.

---

## 4. Test Case: TC_CHECKOUT_004

**Title:** Verify Checkout with Empty Last Name

**Preconditions:** User is on the Checkout Information page.

**Test Steps:**
1. Enter a valid First Name.
2. Leave Last Name empty.
3. Enter a valid Zip/Postal Code.
4. Click Continue.

**Expected Result:** The application should display a validation message indicating that Last Name is required.

**Actual Result:** The application displayed the validation error: "Error: Last Name is required" when the Last Name field was left empty.

**Status:** PASSED.

---

## 5. Test Case: TC_CHECKOUT_005

**Title:** Verify Checkout with Empty Zip/Postal Code

**Preconditions:** User is on the Checkout Information page.

**Test Steps:**
1. Enter a valid First Name.
2. Enter a valid Last Name.
3. Leave Zip/Postal Code empty.
4. Click Continue.

**Expected Result:** The application should display a validation message indicating that Postal Code is required.

**Actual Result:** The application displayed the validation error: "Error: Postal Code is required" when the Zip/Postal Code field was left empty.

**Status:** PASSED.

---

## 6. Test Case: TC_CHECKOUT_006

**Title:** Verify Checkout Overview Product Information

**Preconditions:** User has successfully completed the Checkout Information step.

**Test Steps:**
1. Navigate to the Checkout Overview page.
2. Verify the product name.
3. Verify the product price.
4. Verify the product quantity.

**Expected Result:** The Checkout Overview page should display the correct product information.

**Actual Result:** The Checkout Overview page displayed the Sauce Labs Backpack with the correct product name, price ($15.99), and quantity (1).

**Status:** PASSED.

---

## 7. Test Case: TC_CHECKOUT_007

**Title:** Verify Checkout Price Calculation

**Preconditions:** User is on the Checkout Overview page.

**Test Steps:**
1. Verify the Item Total.
2. Verify the Tax amount.
3. Verify the Total amount.
4. Check the calculation.

**Expected Result:** The Total should equal Item Total plus Tax.

**Actual Result:** The Item Total, Tax, and Total amounts were displayed correctly. The Total amount matched the sum of Item Total and Tax.

**Status:** PASSED.

---

## 8. Test Case: TC_CHECKOUT_008

**Title:** Verify Cancel Button on Checkout Overview

**Preconditions:** User is on the Checkout Overview page.

**Test Steps:**
1. Click Cancel.
2. Verify the page displayed after cancellation.

**Expected Result:** The application should return to the Products page.

**Actual Result:** After clicking the Cancel button on the Checkout Overview page, the application successfully navigated back to the Products page.

**Status:** PASSED.

---

## 9. Test Case: TC_CHECKOUT_009

**Title:** Verify Finish Order Functionality

**Preconditions:** User is on the Checkout Overview page with valid order information.

**Test Steps:**
1. Click Finish.
2. Verify that the order confirmation page is displayed.

**Expected Result:** The order should be completed successfully and the confirmation page should be displayed.

**Actual Result:** After clicking the Finish button on the Checkout Overview page, the application successfully displayed the order confirmation page.

**Status:** PASSED.

---

## 10. Test Case: TC_CHECKOUT_010

**Title:** Verify Order Confirmation Message

**Preconditions:** User has successfully completed the checkout process.

**Test Steps:**
1. Complete the checkout process.
2. Verify the confirmation message.
3. Verify the order completion information.

**Expected Result:** The application should display the order confirmation message: "Thank you for your order!"

**Actual Result:** The application successfully displayed the order confirmation message: "Thank you for your order!"

**Status:** PASSED.

---

## 11. Test Execution Summary – Checkout Module

| Metric | Result |
|---|---:|
| Total Test Cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 0 |
| Pass Rate | 100% |

**Module Status:** Completed

All 10 Checkout Module test cases were executed successfully. No failures were reported.

---

## 12. Evidence

Screenshots will be stored in the `Evidence/` directory after test execution.

| Test Case ID | Evidence File |
|---|---|
| TC_CHECKOUT_001 | TC_CHECKOUT_001_Passed.png |
| TC_CHECKOUT_002 | TC_CHECKOUT_002_Passed.png |
| TC_CHECKOUT_003 | TC_CHECKOUT_003_Passed.png |
| TC_CHECKOUT_004 | TC_CHECKOUT_004_Passed.png |
| TC_CHECKOUT_005 | TC_CHECKOUT_005_Passed.png |
| TC_CHECKOUT_006 | TC_CHECKOUT_006_Passed.png |
| TC_CHECKOUT_007 | TC_CHECKOUT_007_Passed.png |
| TC_CHECKOUT_008 | TC_CHECKOUT_008_Passed.png |
| TC_CHECKOUT_009 | TC_CHECKOUT_009_Passed.png |
| TC_CHECKOUT_010 | TC_CHECKOUT_010_Passed.png |
