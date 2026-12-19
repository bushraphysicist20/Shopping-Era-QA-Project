# Test Cases - ShoppingEra Website
**Jira Ticket:** KAN-5 | **Date:** 2026-11-11 | **Tested By:** Bushra Kanwal | **URL:** http://localhost:5080/

---

## Login Module

| ID | Test Scenario | Steps to Reproduce | Actual Result | Expected Result | Priority |
|----|--------------|-------------------|---------------|-----------------|----------|
| TC-001 | Valid login with correct credentials | 1. Go to /Account/Login 2. Enter demo@shoppingera.com 3. Enter Demo@123 4. Click Sign in | - | User logged in. Redirected to homepage. Username shown in navbar. | High |
| TC-002 | Login using demo account shortcut button | 1. Go to Login page 2. Click Use demo account button | - | Email and password auto-filled. User logs in with one click. | Medium |
| TC-003 | Login with wrong password | 1. Go to Login 2. Enter valid email 3. Enter wrong password 4. Click Sign in | - | Error shown: Invalid email or password. User stays on login page. | High |
| TC-004 | Login with empty email field | 1. Go to Login 2. Leave email empty 3. Enter password 4. Click Sign in | - | Validation error: Email is required. Login not attempted. | High |
| TC-005 | Login with empty password field | 1. Go to Login 2. Enter email 3. Leave password empty 4. Click Sign in | - | Validation error: Password is required. Login not attempted. | High |
| TC-006 | Login with invalid email format | 1. Go to Login 2. Enter notanemail 3. Enter any password 4. Click Sign in | - | Validation error: Enter a valid email address. | Medium |
| TC-007 | Login with SQL injection in email | 1. Go to Login 2. Enter: OR 1=1 in email 3. Click Sign in | - | Login fails. No unauthorized access. Input sanitized. | High |
| TC-008 | Access login page when already logged in | 1. Login successfully 2. Navigate to /Account/Login again | - | Redirected to homepage. Login page not shown again. | Medium |

---

## Products and Cart Module

| ID | Test Scenario | Steps to Reproduce | Actual Result | Expected Result | Priority |
|----|--------------|-------------------|---------------|-----------------|----------|
| TC-009 | Products listing page loads correctly | 1. Go to /Products 2. Observe listing | - | 16 products displayed. 9 per page. Product name, price, rating visible. | High |
| TC-010 | Filter products by category Audio | 1. Go to Products 2. Click Audio in sidebar | - | Only 3 Audio products shown. URL updates to ?category=audio. | Medium |
| TC-011 | Add product to cart from listing page | 1. Go to Products 2. Click Add Aurora Headphones to cart | - | Cart counter increments from 0 to 1. Product added successfully. | High |
| TC-012 | Cart page shows correct product and total | 1. Add product 2. Go to /Cart 3. Check order summary | - | Correct product name, price and total shown. | High |
| TC-013 | Update product quantity in cart | 1. Add product 2. Go to Cart 3. Click plus button 4. Click Update | - | Quantity updates. Total price recalculates correctly. | High |
| TC-014 | Remove product from cart | 1. Add product 2. Go to Cart 3. Click Remove button | - | Product removed. Cart shows empty state. Counter goes to 0. | High |
| TC-015 | Free shipping unlocked for orders over $75 | 1. Add product worth over $75 2. Go to Cart 3. Check shipping | - | Shipping shows as Free. You have unlocked free delivery message shown. | Medium |
| TC-016 | Sort products by price low to high | 1. Go to Products 2. Select Price low to high from sort dropdown | - | Products reordered from lowest to highest price. | Medium |
| TC-017 | View cart when empty | 1. Go to /Cart without adding any product | - | Empty cart state shown. Continue shopping button visible. | Medium |
| TC-018 | Clear entire cart using Clear Cart button | 1. Add products 2. Go to Cart 3. Click Clear Cart button | - | All products removed. Cart shows empty state. | Medium |
| TC-019 | Guest cart merges with account cart after login | 1. Add product as guest 2. Login 3. Check cart | - | Guest cart items merged with account cart after login. | High |
| TC-020 | Pagination navigate to page 2 | 1. Go to Products page 1 2. Click page 2 | - | Next 7 products shown. URL updates to ?page=2. | Medium |

---

## Search and Register Module

| ID | Test Scenario | Steps to Reproduce | Actual Result | Expected Result | Priority |
|----|--------------|-------------------|---------------|-----------------|----------|
| TC-021 | Search for existing product | 1. Type headphones in search box 2. Press Enter | - | Aurora Wireless Headphones shown. URL: ?q=headphones | High |
| TC-022 | Search for non-existing product | 1. Type xyz123notexist in search box 2. Press Enter | - | No products found message shown. | Medium |
| TC-023 | Search with empty query | 1. Leave search box empty 2. Press Enter | - | All products shown or validation message. No crash. | Medium |
| TC-024 | Register new account with valid details | 1. Go to /Account/Register 2. Enter all valid fields 3. Check terms 4. Click Create account | - | Account created. User redirected. Logged in automatically. | High |
| TC-025 | Register with mismatched passwords | 1. Go to Register 2. Enter Password: Pass@123 3. Enter Confirm: Pass@456 4. Click Create account | - | Error: Passwords do not match. Account not created. | High |
| TC-026 | Register with weak password | 1. Go to Register 2. Enter password: 12345 3. Click Create account | - | Error: Password must be at least 8 chars with uppercase, lowercase and number. | High |
| TC-027 | Register with already existing email | 1. Go to Register 2. Enter already registered email 3. Click Create account | - | Error: Email already in use. Account not created. | High |
| TC-028 | Register without accepting terms | 1. Go to Register 2. Leave terms checkbox unchecked 3. Click Create account | - | Error: Please accept the terms to continue. Account not created. | Medium |

---

## Test Execution Summary

| Module | Total | Pass | Fail | Not Tested |
|--------|-------|------|------|------------|
| Login | 8 | 6 | 0 | 2 |
| Products and Cart | 12 | 4 | 0 | 8 |
| Search and Register | 8 | 3 | 1 | 4 |
| **TOTAL** | **28** | **13** | **1** | **14** |
