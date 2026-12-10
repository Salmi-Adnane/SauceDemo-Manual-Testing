# Products Module – Test Cases

## 1. Test Case: TC_PRODUCT_001

**Title:** Verify Products Page Display

**Preconditions:** User is logged in with valid credentials.

**Test Steps:**
1. Log in using standard_user.
2. Navigate to the Products page.
3. Verify that the page is displayed.

**Expected Result:** The Products page should be displayed successfully.

**Actual Result:** The Products page was displayed successfully, and the product listing was visible.

**Status:** PASSED.

---

## 2. Test Case: TC_PRODUCT_002

**Title:** Verify Product Names and Prices

**Preconditions:** User is logged in and on the Products page.

**Test Steps:**
1. Review the displayed products.
2. Check each product name.
3. Check each product price.

**Expected Result:** Product names and prices should be displayed correctly.

**Actual Result:** All six product names and their corresponding prices were displayed correctly on the Products page.

**Status:** PASSED.

---

## 3. Test Case: TC_PRODUCT_003

**Title:** Verify Product Images

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Review the product images.
2. Verify that images are displayed.
3. Check for missing or broken images.

**Expected Result:** Product images should be displayed correctly.

**Actual Result:** All six product images were displayed correctly without missing or broken images.

**Status:** PASSED.

---

## 4. Test Case: TC_PRODUCT_004

**Title:** Sort Products by Name (A to Z)

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Open the sorting dropdown.
2. Select Name (A to Z).
3. Review the product order.

**Expected Result:** Products should be sorted alphabetically from A to Z.

**Actual Result:** Products were sorted correctly in alphabetical ascending order (A to Z).

**Status:** PASSED.

---

## 5. Test Case: TC_PRODUCT_005

**Title:** Sort Products by Name (Z to A)

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Open the sorting dropdown.
2. Select Name (Z to A).
3. Review the product order.

**Expected Result:** Products should be sorted alphabetically from Z to A.

**Actual Result:** Products were sorted correctly in alphabetical descending order (Z to A).

**Status:** PASSED.

---

## 6. Test Case: TC_PRODUCT_006

**Title:** Sort Products by Price (Low to High)

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Open the sorting dropdown.
2. Select Price (low to high).
3. Review the product order.

**Expected Result:** Products should be sorted by ascending price.

**Actual Result:** Products were sorted correctly by price in ascending order (lowest to highest).

**Status:** PASSED.

---

## 7. Test Case: TC_PRODUCT_007

**Title:** Sort Products by Price (High to Low)

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Open the sorting dropdown.
2. Select Price (high to low).
3. Review the product order.

**Expected Result:** Products should be sorted by descending price.

**Actual Result:** Products were sorted correctly by price in descending order (highest to lowest).

**Status:** PASSED.

---

## 8. Test Case: TC_PRODUCT_008

**Title:** Verify Product Details Page

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Select a product.
2. Open its details page.
3. Review the product name, description, image, and price.

**Expected Result:** The product details page should display the correct product information.

**Actual Result:** The Sauce Labs Backpack details page was displayed successfully, showing the correct product name, description, image, and price.

**Status:** PASSED.

---

## 9. Test Case: TC_PRODUCT_009

**Title:** Verify Add to Cart Button

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Select a product.
2. Click Add to Cart.
3. Observe the button state.

**Expected Result:** The product should be added to the cart, and the button should change to Remove.

**Actual Result:** After clicking Add to Cart, the button changed to Remove, confirming that the product was added to the cart.

**Status:** PASSED.

---

## 10. Test Case: TC_PRODUCT_010

**Title:** Verify Shopping Cart Badge Update

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Add one product to the cart.
2. Observe the shopping cart icon.
3. Check the displayed badge.

**Expected Result:** The cart badge should display the correct number of added products.

**Actual Result:** The shopping cart badge displayed the number 1, and Sauce Labs Backpack was successfully displayed in the shopping cart.

**Status:** PASSED.

---

## 11. Test Execution Summary – Products Module

| Metric | Result |
|---|---:|
| Total Test Cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 0 |
| Pass Rate | 100% |

**Module Status:** Completed

All 10 Products Module test cases were executed successfully. No failures were reported.

---

## 12. Evidence

Screenshots are stored in the `Evidence/` directory.

| Test Case ID | Evidence File |
|---|---|
| TC_PRODUCT_001 | TC_PRODUCT_001_Passed.png |
| TC_PRODUCT_002 | TC_PRODUCT_002_Passed.png |
| TC_PRODUCT_003 | TC_PRODUCT_003_Passed.png |
| TC_PRODUCT_004 | TC_PRODUCT_004_Passed.png |
| TC_PRODUCT_005 | TC_PRODUCT_005_Passed.png |
| TC_PRODUCT_006 | TC_PRODUCT_006_Passed.png |
| TC_PRODUCT_007 | TC_PRODUCT_007_Passed.png |
| TC_PRODUCT_008 | TC_PRODUCT_008_Passed.png |
| TC_PRODUCT_009 | TC_PRODUCT_009_Passed.png |
| TC_PRODUCT_010 | TC_PRODUCT_010_Passed.png |
