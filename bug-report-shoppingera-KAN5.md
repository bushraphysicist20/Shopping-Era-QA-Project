# Bug Report - ShoppingEra Website
**Jira Ticket:** KAN-5 | **Date:** 2026-11-11 | **Tested By:** Bushra Kanwal | **URL:** http://localhost:5080/

---

| Bug ID | Steps to Reproduce | Actual Result | Expected Result | Priority | Severity |
|--------|-------------------|---------------|-----------------|----------|----------|
| BUG-001 | 1. Login to the application 2. Type http://localhost:5080/Account/Logout directly in browser address bar 3. Press Enter | HTTP 405 Method Not Allowed error. Page shows "Something went wrong". Application crashes on direct URL logout. | User should be logged out and redirected to homepage or login page. No error should appear. | Medium | Medium |
| BUG-002 | 1. Go to /Account/Login 2. Enter wrong credentials 3. Click Sign in — error appears 4. Clear both fields 5. Click Sign in again with empty fields | Two errors show simultaneously — "Invalid email or password" from previous attempt AND "Please enter valid email" and "Please enter password" from current attempt. Very confusing for user. | Only errors from current submission should show. Previous server error should clear automatically when user submits again. | Medium | Low |
| BUG-003 | 1. Go to /Products 2. Search for a term with no results e.g. xyz123notexist 3. Observe left sidebar category counts | Sidebar shows full counts — Audio (3), Wearables (2), Footwear (2), Bags (2), Home and Living (4), Accessories (3) — even though search returned 0 products. Counts are misleading. | Category sidebar counts should reflect current search results and show 0, or categories should be hidden when search has no results. | Low | Low |
| BUG-004 | 1. Go to /Account/Register 2. Enter Full Name: Test QA User 3. Enter Email: testqa@shoppingera.com 4. Enter Password: TestPass@123 5. Enter Confirm Password: TestPass@456 (mismatch) 6. CHECK the terms checkbox 7. Click Create account | "Please accept the terms to continue" error appears even though terms checkbox is visually checked. Registration is incorrectly blocked. User cannot proceed. | When terms checkbox is checked, terms validation error should NOT appear. Only the password mismatch error should show. | High | High |
