# Navigation Module – Test Cases

## 1. Test Case: TC_NAV_001

**Title:** Verify Main Menu Display

**Preconditions:** User is logged in and on the Products page.

**Test Steps:**
1. Click the menu button in the top-left corner.
2. Verify that the navigation menu is displayed.

**Expected Result:** The navigation menu should be displayed with available menu options.

**Actual Result:** The navigation menu opened successfully and displayed all four options: All Items, About, Logout, and Reset App State.

**Status:** PASSED.

---

## 2. Test Case: TC_NAV_002

**Title:** Verify All Items Navigation

**Preconditions:** Navigation menu is open.

**Test Steps:**
1. Click All Items.
2. Verify the destination page.

**Expected Result:** The application should navigate to the Products page.

**Actual Result:** After clicking All Items, the application successfully navigated to the Products page and displayed the product listing.

**Status:** PASSED.

---

## 3. Test Case: TC_NAV_003

**Title:** Verify About Link Navigation

**Preconditions:** User is logged in and the navigation menu is open.

**Test Steps:**
1. Click About.
2. Verify the destination page.

**Expected Result:** The application should navigate to the Sauce Labs website.

**Actual Result:** After clicking About, the application successfully redirected to the official Sauce Labs website.

**Status:** PASSED.

---

## 4. Test Case: TC_NAV_004

**Title:** Verify Logout Functionality

**Preconditions:** User is logged in.

**Test Steps:**
1. Open the navigation menu.
2. Click Logout.
3. Verify that the login page is displayed.

**Expected Result:** The user should be logged out and redirected to the login page.

**Actual Result:** After clicking Logout, the user was successfully logged out and redirected to the Login page.

**Status:** PASSED.

---

## 5. Test Case: TC_NAV_005

**Title:** Verify Login After Logout

**Preconditions:** User has successfully logged out.

**Test Steps:**
1. Enter valid login credentials.
2. Click Login.
3. Verify the destination page.

**Expected Result:** The user should successfully log in and access the Products page.

**Actual Result:** After entering valid credentials and clicking Login, the user successfully logged in and was redirected to the Products page.

**Status:** PASSED.

---

## 6. Test Case: TC_NAV_006

**Title:** Verify Menu Close Button

**Preconditions:** User is on the Products page and the navigation menu is open.

**Test Steps:**
1. Click the menu button.
2. Click the Close button.
3. Verify the menu state.

**Expected Result:** The navigation menu should close and the Products page should remain visible.

**Actual Result:** The navigation menu closed successfully after clicking the X button, and the Products page remained visible.

**Status:** PASSED.

---

## 7. Test Case: TC_NAV_007

**Title:** Verify Reset App State Functionality

**Preconditions:** User is logged in and at least one product has been added to the cart.

**Test Steps:**
1. Open the navigation menu.
2. Click Reset App State.
3. Verify the shopping cart badge and product button states.

**Expected Result:** The application state should be reset. The cart badge should disappear and product buttons should return to their initial states.

**Actual Result:** After clicking Reset App State, the shopping cart badge disappeared successfully. However, the product button remained in the "Remove" state instead of returning to "Add to cart".

**Status:** FAILED.

**Defect:** The Reset App State functionality does not correctly reset the product button state.

**Severity:** Medium

**Priority:** High

---

## 8. Test Case: TC_NAV_008

**Title:** Verify Navigation to Shopping Cart

**Preconditions:** User is logged in.

**Test Steps:**
1. Click the shopping cart icon.
2. Verify the destination page.

**Expected Result:** The application should navigate to the Shopping Cart page.

**Actual Result:** After clicking the shopping cart icon, the application successfully navigated to the Shopping Cart page.

**Status:** PASSED.

---

## 9. Test Case: TC_NAV_009

**Title:** Verify Browser Back Navigation

**Preconditions:** User is on the Shopping Cart page.

**Test Steps:**
1. Navigate from Products to Shopping Cart.
2. Use the browser Back button.
3. Verify the destination page.

**Expected Result:** The application should return to the previous Products page.

**Actual Result:** After clicking the browser Back button from the Shopping Cart page, the application successfully returned to the Products page.

**Status:** PASSED.

---

## 10. Test Case: TC_NAV_010

**Title:** Verify Browser Forward Navigation

**Preconditions:** User has navigated back from Shopping Cart to Products using the browser Back button.

**Test Steps:**
1. Click the browser Forward button.
2. Verify the destination page.

**Expected Result:** The application should return to the Shopping Cart page.

**Actual Result:** After clicking the browser Forward button, the application successfully returned to the Shopping Cart page.

**Status:** PASSED.

---

## 11. Test Execution Summary – Navigation Module

| Metric | Result |
|---|---:|
| Total Test Cases | 10 |
| Passed | 9 |
| Failed | 1 |
| Blocked | 0 |
| Not Executed | 0 |
| Pass Rate | 90% |

**Module Status:** Completed with 1 Open Defect.

**Failed Test Case:** TC_NAV_007

**Related Bug:** BUG_NAV_001

All Navigation test cases were executed. One defect was identified in the Reset App State functionality.

---

## 12. Evidence

Screenshots will be stored in the `Evidence/` directory after test execution.

| Test Case ID | Evidence File |
|---|---|
| TC_NAV_001 | TC_NAV_001_Passed.png |
| TC_NAV_002 | TC_NAV_002_Passed.png |
| TC_NAV_003 | TC_NAV_003_Passed.png |
| TC_NAV_004 | TC_NAV_004_Passed.png |
| TC_NAV_005 | TC_NAV_005_Passed.png |
| TC_NAV_006 | TC_NAV_006_Passed.png |
| TC_NAV_007 | TC_NAV_007_Passed.png |
| TC_NAV_008 | TC_NAV_008_Passed.png |
| TC_NAV_009 | TC_NAV_009_Passed.png |
| TC_NAV_010 | TC_NAV_010_Passed.png |
