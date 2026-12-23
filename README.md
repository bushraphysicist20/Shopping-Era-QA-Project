[README.md](https://github.com/user-attachments/files/36743855/README.md)
# Shopping-Era-QA-Project
E-commerce website testing project using Selenium and C#
# 🛍️ ShoppingEra — QA Testing Portfolio Project

> A complete AI-assisted automated QA testing project for the ShoppingEra e-commerce web application, covering functional testing, bug reporting, and test case management using Kiro IDE, OpenCode, and industry-standard tools.

---

## 👩‍💻 About This Project

This project demonstrates end-to-end **AI-assisted automated QA testing** of **ShoppingEra**, a demo e-commerce website, using **Kiro IDE** and **OpenCode**. It covers test planning, test case generation, automated test execution, bug reporting, and defect tracking — all organized as a professional QA portfolio.

| Detail | Info |
|--------|------|
| **Tester** | Bushra Kanwal |
| **Application** | ShoppingEra E-commerce Website |
| **App URL** | http://localhost:5080/ |
| **Testing Type** | AI-Assisted Automated Testing |
| **AI Tools Used** | Kiro IDE, OpenCode |
| **Test Management** | Testmo |
| **Bug Tracking** | Jira (KAN-5) |
| **Total Test Cases** | 28 |
| **Total Bugs Found** | 4 |

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| **Kiro IDE** | AI-assisted QA — test case generation, bug reporting, Testmo and Jira integration |
| **OpenCode** | AI-assisted website testing and exploratory test execution |
| **Testmo** | Test case management and test execution tracking |
| **Jira** | Bug tracking and ticket management |
| **Playwright MCP** | Automated browser interaction for live website testing |
| **GitHub** | Version control and portfolio showcase |
| **Markdown (.md)** | Documentation and report format |

---

## 📁 Project Structure

```
QA-Testing-Project/
│
├── README.md
│
└── KAN-5-ShoppingEra/
    ├── test-cases-shoppingera-KAN5.md
    └── bug-report-shoppingera-KAN5.md
```

---

## 🚀 Setup Instructions

### Prerequisites
- Node.js / .NET (to run ShoppingEra locally)
- Testmo account — [qacg.testmo.net](https://qacg.testmo.net)
- Jira account — [bushraphysicist20.atlassian.net](https://bushraphysicist20.atlassian.net)

### Run ShoppingEra Locally
```bash
dotnet run
# App runs at http://localhost:5080/
```

### Demo Credentials
```
Email:    demo@shoppingera.com
Password: Demo@123
```

---

## 🧪 Testing Approach

### Methodology
- **AI-Assisted Automated Testing** — Kiro IDE and OpenCode used to automate test execution, generate test cases, and report bugs
- **Black Box Testing** — tested from end-user perspective without code access
- **Exploratory Testing** — additional bugs found during AI-driven free exploration

### Test Categories

| Category | Description |
|----------|-------------|
| Positive | Valid inputs and expected happy path flows |
| Negative | Invalid inputs, empty fields, wrong credentials |
| Edge Cases | Boundary conditions, SQL injection, special characters, network issues |

### Modules Tested
1. **Login** — valid login, invalid credentials, empty fields, SQL injection
2. **Products** — listing, category filter, sorting, pagination
3. **Cart** — add, remove, update quantity, free shipping, clear cart
4. **Search** — valid search, no results, empty query
5. **Register** — valid registration, mismatched passwords, weak password, duplicate email

---

## 📋 Test Cases — KAN-5 ShoppingEra

| ID | Test Scenario | Steps to Reproduce | Actual Result | Expected Result | Priority |
|----|--------------|-------------------|---------------|-----------------|----------|
| TC-001 | Valid login with correct credentials | 1. Go to /Account/Login 2. Enter demo credentials 3. Click Sign in | PASS | User logged in. Redirected to homepage | High |
| TC-002 | Login using demo account shortcut | 1. Click Use demo account button | PASS | Credentials auto-filled. Login in one click | Medium |
| TC-003 | Login with wrong password | 1. Enter wrong password 2. Click Sign in | PASS | Error: Invalid email or password | High |
| TC-009 | Products listing page loads | 1. Go to /Products | PASS | 16 products shown, 9 per page | High |
| TC-011 | Add product to cart | 1. Click Add to cart on any product | PASS | Cart counter increments 0 to 1 | High |
| TC-012 | Cart shows correct total | 1. Add product 2. Go to /Cart | PASS | Correct price and total shown | High |
| TC-015 | Free shipping over $75 | 1. Add product over $75 2. Check cart | PASS | Shipping: Free shown | Medium |
| TC-021 | Search for existing product | 1. Type headphones 2. Press Enter | PASS | Aurora Headphones shown | High |
| TC-022 | Search for non-existing product | 1. Type xyz123 2. Press Enter | PASS | No products found shown | Medium |
| TC-025 | Register with mismatched passwords | 1. Enter different passwords 2. Submit | PASS | Error: Passwords do not match | High |
| TC-028 | Register — terms checkbox bug | 1. Check terms 2. Submit form | FAIL | Error should not show when checkbox is checked | Medium |

> Full 28 test cases — [KAN-5-ShoppingEra/test-cases-shoppingera-KAN5.md](./KAN-5-ShoppingEra/test-cases-shoppingera-KAN5.md)

---

## 🐛 Bug Reports — KAN-5 ShoppingEra

| Bug ID | Steps to Reproduce | Actual Result | Expected Result | Priority | Severity |
|--------|-------------------|---------------|-----------------|----------|----------|
| BUG-001 | 1. Login 2. Type /Account/Logout in address bar 3. Press Enter | HTTP 405 error. Page shows Something went wrong | User logged out. Redirected to homepage | Medium | Medium |
| BUG-002 | 1. Enter wrong credentials 2. Click Sign in 3. Clear fields 4. Click Sign in again | Two errors show at once — old error and new validation errors | Only current submission errors should show | Medium | Low |
| BUG-003 | 1. Search for xyz123notexist 2. Observe sidebar category counts | Sidebar shows full counts despite 0 search results | Category counts should reflect search results | Low | Low |
| BUG-004 | 1. Go to Register 2. Fill form 3. Check terms checkbox 4. Submit | Terms error appears even though checkbox is checked | No terms error when checkbox is checked | High | High |

> Full bug report — [KAN-5-ShoppingEra/bug-report-shoppingera-KAN5.md](./KAN-5-ShoppingEra/bug-report-shoppingera-KAN5.md)

---

## 📊 Test Execution Summary

| Module | Total | Pass | Fail | Not Tested | Bugs Found |
|--------|-------|------|------|------------|------------|
| Login | 8 | 6 | 0 | 2 | 2 |
| Products and Cart | 12 | 4 | 0 | 8 | 0 |
| Search and Register | 8 | 3 | 1 | 4 | 2 |
| **Total** | **28** | **13** | **1** | **14** | **4** |

---

## 🔗 References

- **Jira Project:** [My Software Team — KAN](https://bushraphysicist20.atlassian.net)
- **Testmo Project:** [ShoppingEra](https://qacg.testmo.net)
- **Jira Ticket:** KAN-5

---

## 👩‍💼 About the Tester

**Bushra Kanwal** — QA Engineer
📧 bushra.physicist20@gmail.com
🔧 AI-Assisted Testing | Kiro IDE | OpenCode | Testmo | Jira | Playwright | GitHub
