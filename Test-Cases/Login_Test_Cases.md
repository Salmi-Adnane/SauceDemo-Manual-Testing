
# Login Module – Test Cases

## 1. Test Information

| Item | Description |
|---|---|
| Project | SauceDemo Manual Testing |
| Module | Login |
| Test Type | Functional Testing |
| Prepared By | Adnane SALMI |
| Test Environment | Web Browser |
| Application | https://www.saucedemo.com/ |
| Test Status | Not Executed |

## 2. Test Data

| Username | Password | Description |
|---|---|---|
| standard_user | secret_sauce | Valid user |
| locked_out_user | secret_sauce | Locked user |
| invalid_user | secret_sauce | Invalid username |
| standard_user | wrong_password | Invalid password |

## TC_LOGIN_001 – Login with Valid Credentials

**Priority:** High

**Type:** Positive Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: standard_user
- Password: secret_sauce

**Test Steps:**
1. Open the SauceDemo application.
2. Enter a valid username.
3. Enter a valid password.
4. Click the Login button.

**Expected Result:**
- User is successfully authenticated.
- The products page is displayed.
- The Products title is visible.


**Actual Result:** User successfully logged in and the Products page was displayed.

**Status:** PASSED

---

## TC_LOGIN_002 – Login with Locked User

**Priority:** High

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: locked_out_user
- Password: secret_sauce

**Test Steps:**
1. Enter locked_out_user.
2. Enter secret_sauce.
3. Click Login.

**Expected Result:**
- Login is rejected.
- An error message indicates that the user is locked out.
- The user remains on the login page.

**Actual Result:** The login attempt was rejected, and an error message was displayed for the locked-out user.

**Status:** PASSED

---

## TC_LOGIN_003 – Login with Invalid Username

**Priority:** High

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: invalid_user
- Password: secret_sauce

**Test Steps:**
1. Enter an invalid username.
2. Enter a valid password.
3. Click Login.

**Expected Result:**
- Authentication fails.
- An appropriate error message is displayed.
- The user remains on the login page.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username and password do not match any user in this service."

**Status:** PASSED

---

## TC_LOGIN_004 – Login with Invalid Password

**Priority:** High

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: standard_user
- Password: wrong_password

**Test Steps:**
1. Enter standard_user.
2. Enter an incorrect password.
3. Click Login.

**Expected Result:**
- Authentication fails.
- An appropriate error message is displayed.
- The user remains on the login page.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username and password do not match any user in this service."

**Status:** PASSED

---

## TC_LOGIN_005 – Login with Invalid Username and Password

**Priority:** Medium

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: invalid_user
- Password: wrong_password

**Test Steps:**
1. Enter an invalid username.
2. Enter an invalid password.
3. Click Login.

**Expected Result:**
- Authentication fails.
- An appropriate error message is displayed.
- The user remains on the login page.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username and password do not match any user in this service."

**Status:** PASSED

---

## TC_LOGIN_006 – Login with Empty Username

**Priority:** High

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: Empty
- Password: secret_sauce

**Test Steps:**
1. Leave the username field empty.
2. Enter secret_sauce in the password field.
3. Click Login.

**Expected Result:**
- Login is rejected.
- A username required validation message is displayed.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username is required".

**Status:** PASSED

---

## TC_LOGIN_007 – Login with Empty Password

**Priority:** High

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: standard_user
- Password: Empty

**Test Steps:**
1. Enter standard_user.
2. Leave the password field empty.
3. Click Login.

**Expected Result:**
- Login is rejected.
- A password required validation message is displayed.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Password is required".

**Status:** PASSED

---

## TC_LOGIN_008 – Login with Both Fields Empty

**Priority:** High

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: Empty
- Password: Empty

**Test Steps:**
1. Leave the username field empty.
2. Leave the password field empty.
3. Click Login.

**Expected Result:**
- Login is rejected.
- A username required validation message is displayed.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username is required".

**Status:** PASSED

---

## TC_LOGIN_009 – Login with Uppercase Username

**Priority:** Medium

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: STANDARD_USER
- Password: secret_sauce

**Test Steps:**
1. Enter STANDARD_USER.
2. Enter secret_sauce.
3. Click Login.

**Expected Result:**
- Login is rejected if username matching is case-sensitive.
- An appropriate error message is displayed.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username and password do not match any user in this service."

**Status:** PASSED

---

## TC_LOGIN_010 – Login with Uppercase Password

**Priority:** Medium

**Type:** Negative Testing

**Preconditions:** User is on the login page.

**Test Data:**
- Username: standard_user
- Password: SECRET_SAUCE

**Test Steps:**
1. Enter standard_user.
2. Enter SECRET_SAUCE.
3. Click Login.

**Expected Result:**
- Login is rejected if password matching is case-sensitive.
- An appropriate error message is displayed.

**Actual Result:** The login attempt was rejected, and the following error message was displayed: "Epic sadface: Username and password do not match any user in this service".

**Status:** PASSED

---

## 3. Test Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 10 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 10 |

**Note:** Test results will be updated after actual execution.
