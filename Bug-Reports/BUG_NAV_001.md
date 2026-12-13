# Bug Report – BUG_NAV_001

## Bug Information

| Field | Details |
|---|---|
| Bug ID | BUG_NAV_001 |
| Related Test Case | TC_NAV_007 |
| Module | Navigation |
| Bug Title | Product button remains in Remove state after Reset App State |
| Severity | Medium |
| Priority | High |
| Status | New |

## Environment

- Application: SauceDemo
- Testing Type: Manual Functional Testing

## Preconditions

1. User is logged in.
2. Products page is displayed.

## Steps to Reproduce

1. Add a product to the shopping cart.
2. Verify that the cart badge displays 1.
3. Open the navigation menu.
4. Click Reset App State.
5. Observe the cart badge and product button.

## Expected Result

The cart should be emptied, the cart badge should disappear, and the product button should return to "Add to cart".

## Actual Result

The cart badge disappeared successfully, but the product button remained in the "Remove" state.

## Severity

Medium

## Priority

High

## Status

New
