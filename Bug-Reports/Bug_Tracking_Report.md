# Bug Tracking Report – SauceDemo

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | SauceDemo Manual Testing |
| Application | SauceDemo |
| Testing Type | Manual Functional Testing |
| Report Type | Bug Tracking Report |
| Total Reported Bugs | 1 |

## 2. Bug Summary

| Metric | Count |
|---|---:|
| Total Bugs | 1 |
| New | 1 |
| Open | 0 |
| Assigned | 0 |
| Fixed | 0 |
| Retest | 0 |
| Closed | 0 |
| Reopened | 0 |

## 3. Bug Tracking Details

| Bug ID | Summary | Module | Severity | Priority | Status | Test Case |
|---|---|---|---|---|---|---|
| BUG_NAV_001 | Reset App State does not reset product button | Navigation | Medium | High | New | TC_NAV_007 |

## 4. Bug Description

**Bug ID:** BUG_NAV_001

**Title:** Reset App State Does Not Reset Product Button

**Steps to Reproduce:**
1. Log in to SauceDemo.
2. Navigate to the Products page.
3. Add a product to the shopping cart.
4. Open the main menu.
5. Click Reset App State.
6. Check the product button.

**Expected Result:**

The shopping cart should be cleared, and the product button should return to "Add to cart".

**Actual Result:**

The shopping cart badge disappears, but the product button remains "Remove" instead of returning to "Add to cart".

**Severity:** Medium

**Priority:** High

**Current Status:** New

## 5. Bug Status Overview

| Bug ID | Current Status | Next Action |
|---|---|---|
| BUG_NAV_001 | New | Awaiting review and assignment |

## 6. Important Notes

- Only one defect has been identified and documented so far.
- BUG_NAV_001 remains unresolved.
- No fix or retest has been confirmed.
- The bug statistics must be updated when the defect status changes.

## 7. Conclusion

This report provides a centralized overview of the defects identified during SauceDemo Manual Testing.

It supports defect tracking, communication between QA Engineers and developers, and verification of future corrections.
