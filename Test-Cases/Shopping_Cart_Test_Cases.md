# Shopping Cart Module – Test Cases

## 1. Test Case: TC_CART_001

**Title:** Verify Shopping Cart Page Display

**Preconditions:** User is logged in.

**Test Steps:**
1. Navigate to the Products page.
2. Click the shopping cart icon.
3. Verify that the cart page is displayed.

**Expected Result:** The Shopping Cart page should be displayed successfully.

**Actual Result:** The Shopping Cart page was displayed successfully.

**Status:** PASSED.

---

## 2. Test Case: TC_CART_002

**Title:** Verify Added Product in Shopping Cart

**Preconditions:** At least one product has been added to the cart.

**Test Steps:**
1. Add Sauce Labs Backpack to the cart.
2. Open the shopping cart.
3. Verify the product name and price.

**Expected Result:** The selected product should appear correctly in the shopping cart.

**Actual Result:** Sauce Labs Backpack was displayed correctly in the shopping cart with the price $29.99.

**Status:** PASSED.

---

## 3. Test Case: TC_CART_003

**Title:** Verify Product Quantity in Shopping Cart

**Preconditions:** A product has been added to the cart.

**Test Steps:**
1. Open the shopping cart.
2. Check the quantity displayed for the product.

**Expected Result:** The product quantity should be displayed correctly.

**Actual Result:** The Sauce Labs Backpack quantity was displayed correctly as 1 in the shopping cart.

**Status:** PASSED.

---

## 4. Test Case: TC_CART_004

**Title:** Remove Product from Shopping Cart

**Preconditions:** At least one product is available in the cart.

**Test Steps:**
1. Open the shopping cart.
2. Click Remove for the selected product.
3. Verify that the product is removed.

**Expected Result:** The selected product should be removed from the shopping cart.

**Actual Result:** Sauce Labs Backpack was successfully removed from the shopping cart, and the cart became empty.

**Status:** PASSED.

---

## 5. Test Case: TC_CART_005

**Title:** Verify Cart Badge After Removing Product

**Preconditions:** At least one product has been added to the cart.

**Test Steps:**
1. Add one product to the cart.
2. Open the cart and remove the product.
3. Return to the Products page.
4. Observe the shopping cart badge.

**Expected Result:** The cart badge should disappear when the cart becomes empty.

**Actual Result:** The shopping cart badge disappeared after the product was removed and the cart became empty.

**Status:** PASSED.

---

## 6. Test Case: TC_CART_006

**Title:** Add Multiple Products to Shopping Cart

**Preconditions:** User is on the Products page.

**Test Steps:**
1. Add Sauce Labs Backpack to the cart.
2. Add Sauce Labs Bike Light to the cart.
3. Open the shopping cart.
4. Verify both products.

**Expected Result:** Both selected products should appear in the shopping cart.

**Actual Result:** Sauce Labs Backpack ($29.99) and Sauce Labs Bike Light ($9.99) were both displayed correctly in the shopping cart.

**Status:** PASSED.

---

## 7. Test Case: TC_CART_007

**Title:** Verify Cart Badge with Multiple Products

**Preconditions:** Two products have been added to the cart.

**Test Steps:**
1. Return to the Products page.
2. Observe the shopping cart badge.

**Expected Result:** The cart badge should display the number 2.

**Actual Result:** The shopping cart badge correctly displayed the number 2 after adding two products.

**Status:** PASSED.

---

## 8. Test Case: TC_CART_008

**Title:** Continue Shopping Navigation

**Preconditions:** User is on the Shopping Cart page.

**Test Steps:**
1. Click Continue Shopping.
2. Verify that the application returns to the Products page.

**Expected Result:** The Products page should be displayed successfully.

**Actual Result:** The application successfully navigated back to the Products page after clicking Continue Shopping.

**Status:** PASSED.

---

## 9. Test Case: TC_CART_009

**Title:** Verify Checkout Button Navigation

**Preconditions:** At least one product has been added to the cart.

**Test Steps:**
1. Open the Shopping Cart.
2. Click Checkout.
3. Verify that the Checkout Information page is displayed.

**Expected Result:** The application should navigate to the Checkout Information page.

**Actual Result:** The Checkout: Your Information page was displayed successfully with the First Name, Last Name, and Zip/Postal Code fields.

**Status:** PASSED.

---

## 10. Test Case: TC_CART_010

**Title:** Verify Empty Shopping Cart

**Preconditions:** Shopping cart contains no products.

**Test Steps:**
1. Open the Shopping Cart.
2. Verify that no product items are displayed.
3. Check that the cart is empty.

**Expected Result:** The Shopping Cart page should display no products.

**Actual Result:** The Shopping Cart page displayed no products, and the cart badge was no longer visible.

**Status:** PASSED.

---

## 11. Test Execution Summary – Shopping Cart Module

| Metric | Result |
|---|---:|
| Total Test Cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 0 |
| Pass Rate | 100% |

**Module Status:** Completed

All 10 Shopping Cart Module test cases were executed successfully. No failures were reported.

---

## 12. Evidence

Screenshots are stored in the `Evidence/` directory.

| Test Case ID | Evidence File |
|---|---|
| TC_CART_001 | TC_CART_001_Passed.png |
| TC_CART_002 | TC_CART_002_Passed.png |
| TC_CART_003 | TC_CART_003_Passed.png |
| TC_CART_004 | TC_CART_004_Passed.png |
| TC_CART_005 | TC_CART_005_Passed.png |
| TC_CART_006 | TC_CART_006_Passed.png |
| TC_CART_007 | TC_CART_007_Passed.png |
| TC_CART_008 | TC_CART_008_Passed.png |
| TC_CART_009 | TC_CART_009_Passed.png |
| TC_CART_010 | TC_CART_010_Passed.png |
