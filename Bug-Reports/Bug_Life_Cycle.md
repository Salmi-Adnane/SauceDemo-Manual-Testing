# Bug Life Cycle – SauceDemo

## 1. Introduction

The Bug Life Cycle describes the different stages a defect goes through, from its initial discovery to its final closure.

This document explains the standard defect management process using the real defect identified during the SauceDemo Manual Testing project.

## 2. Bug Information

| Field | Details |
|---|---|
| Bug ID | BUG_NAV_001 |
| Related Test Case | TC_NAV_007 |
| Module | Navigation |
| Title | Reset App State Does Not Reset Product Button |
| Severity | Medium |
| Priority | High |
| Current Status | New |

## 3. Bug Life Cycle Stages

### 3.1 New
The QA Engineer discovers the defect and creates a bug report.

**Project Example:** BUG_NAV_001 was identified during the Reset App State test.

### 3.2 Open
The defect is reviewed and confirmed for investigation.

**Expected Action:** The development team reviews the reported behavior.

### 3.3 Assigned
The defect is assigned to a developer for investigation and correction.

**Expected Action:** A developer investigates the Reset App State functionality.

### 3.4 Fixed
The developer implements a correction and marks the defect as fixed.

**Expected Action:** The product button should return from "Remove" to "Add to cart" after resetting the application state.

### 3.5 Retest
The QA Engineer executes the failed test case again to verify the correction.

**Test Case:** TC_NAV_007 – Reset App State.

### 3.6 Closed
If the retest passes and the expected behavior is restored, the QA Engineer closes the defect.

### 3.7 Reopened
If the defect still exists after the correction, the QA Engineer reopens the defect and sends it back to the development team.

## 4. Bug Life Cycle Flow

New → Open → Assigned → Fixed → Retest → Closed

If the retest fails:

Retest → Reopened → Fixed → Retest

## 5. Current Defect Status

BUG_NAV_001 is currently documented as **New**.

No fix or retest has been confirmed. The remaining stages are included to demonstrate the standard QA defect management workflow.

## 6. Conclusion

Understanding the Bug Life Cycle helps QA Engineers track defects, communicate effectively with developers, verify corrections, and ensure software quality.
