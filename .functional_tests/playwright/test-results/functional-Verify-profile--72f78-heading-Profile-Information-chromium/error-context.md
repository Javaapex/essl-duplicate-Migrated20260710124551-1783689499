# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: functional.spec.ts >> Verify /profile displays heading Profile Information
- Location: functional.spec.ts:70:5

# Error details

```
Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:50451/profile
Call log:
  - navigating to "http://localhost:50451/profile", waiting until "load"

```

# Test source

```ts
  1   |         import { test, expect } from '@playwright/test';
  2   | 
  3   | const baseUrl = process.env.BASE_URL || 'http://localhost:50451';
  4   | 
  5   | // Quick application health check (non-blocking — tests proceed even if unavailable)
  6   | test.beforeAll(async ({ request }) => {
  7   |   try {
  8   |     const resp = await request.get(baseUrl);
  9   |     if (resp.status() >= 500) {
  10  |       console.warn(`Warning: Application at ${baseUrl} returned status ${resp.status()}`);
  11  |     }
  12  |   } catch (e) {
  13  |     console.warn(`Warning: Application at ${baseUrl} is not reachable — tests will proceed`);
  14  |   }
  15  | });
  16  | 
  17  | test.describe('Login Page', () => {
  18  |   test.beforeEach(async ({ page }) => {
  19  |     try {
  20  |       await page.goto(`${baseUrl}/`);
  21  |       await page.waitForLoadState('networkidle');
  22  |       await page.screenshot({ path: 'screenshots/navigate-home.png', fullPage: true });
  23  |     } catch (e) {
  24  |       test.skip(true, `Application not reachable at ${baseUrl}/: ${e.message}`);
  25  |     }
  26  |   });
  27  | 
  28  |   test('/ displays heading Sign in to your account page renders correctly', async ({ page }) => {
  29  | await expect(page.locator('text=Sign in to your account')).toBeVisible();
  30  |   });
  31  | 
  32  |   test('form submission works correctly', async ({ page }) => {
  33  | await page.locator('[placeholder="Enter email"]').fill('test@example.com');  
  34  |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Enter email].png', fullPage: true });
  35  | await page.locator('[placeholder="Enter password"]').fill('TestPassword123!');  
  36  |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Enter password].png', fullPage: true });
  37  | await page.locator('button:has-text("Login"), input[type=submit], button').click();  
  38  |   await page.waitForTimeout(500);  
  39  |   await page.screenshot({ path: 'screenshots/click-button:has-text(Login), input[type=submit], button.png', fullPage: true });
  40  | await expect(page.locator('text=500')).toBeHidden();
  41  | await expect(page.locator('text=Exception')).toBeHidden();
  42  |   });
  43  | });
  44  | test('Page / renders without errors', async ({ page }) => {
  45  |   const response = await page.goto(`${baseUrl}/`);  
  46  |   expect(response).not.toBeNull();  
  47  |   expect(response!.status()).toBeLessThan(500);  
  48  |   await page.waitForLoadState('networkidle');  
  49  |   await page.screenshot({ path: 'screenshots/page-loaded.png', fullPage: true });
  50  | await expect(page.locator('text=Internal Server Error')).toBeHidden();
  51  | await expect(page.locator('text=NullPointerException')).toBeHidden();
  52  | await expect(page.locator('body')).toBeVisible();
  53  | await expect(page.locator('text=Sign in to your account')).toBeVisible();
  54  |   await page.screenshot({ path: 'screenshots/result.png', fullPage: true });
  55  | });
  56  | test('Submit empty form on / shows validation error', async ({ page }) => {
  57  |   const response = await page.goto(`${baseUrl}/`);  
  58  |   expect(response).not.toBeNull();  
  59  |   expect(response!.status()).toBeLessThan(500);  
  60  |   await page.waitForLoadState('networkidle');  
  61  |   await page.screenshot({ path: 'screenshots/page-loaded.png', fullPage: true });
  62  | await page.locator('button:has-text("Login"), input[type=submit], button').click();  
  63  |   await page.waitForTimeout(500);  
  64  |   await page.screenshot({ path: 'screenshots/click-button:has-text(Login), input[type=submit], button.png', fullPage: true });
  65  | await expect(page.locator('text=500 Internal Server Error')).toBeHidden();
  66  | await expect(page.locator('text=NullPointerException')).toBeHidden();
  67  | await expect(page.locator('body')).toBeVisible();
  68  |   await page.screenshot({ path: 'screenshots/result.png', fullPage: true });
  69  | });
  70  | test('Verify /profile displays heading Profile Information', async ({ page }) => {
> 71  |   const response = await page.goto(`${baseUrl}/profile`);  
      |                               ^ Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:50451/profile
  72  |   expect(response).not.toBeNull();  
  73  |   expect(response!.status()).toBeLessThan(500);  
  74  |   await page.waitForLoadState('networkidle');  
  75  |   await page.screenshot({ path: 'screenshots/page-loaded.png', fullPage: true });
  76  | await expect(page.locator('text=Profile Information')).toBeVisible();
  77  |   await page.screenshot({ path: 'screenshots/result.png', fullPage: true });
  78  | });
  79  | test('Page /profile renders without errors', async ({ page }) => {
  80  |   const response = await page.goto(`${baseUrl}/profile`);  
  81  |   expect(response).not.toBeNull();  
  82  |   expect(response!.status()).toBeLessThan(500);  
  83  |   await page.waitForLoadState('networkidle');  
  84  |   await page.screenshot({ path: 'screenshots/page-loaded.png', fullPage: true });
  85  | await expect(page.locator('text=Internal Server Error')).toBeHidden();
  86  | await expect(page.locator('text=NullPointerException')).toBeHidden();
  87  | await expect(page.locator('body')).toBeVisible();
  88  | await expect(page.locator('text=Profile Information')).toBeVisible();
  89  |   await page.screenshot({ path: 'screenshots/result.png', fullPage: true });
  90  | });
  91  | test.describe('Registration Page', () => {
  92  |   test.beforeEach(async ({ page }) => {
  93  |     try {
  94  |       await page.goto(`${baseUrl}/register`);
  95  |       await page.waitForLoadState('networkidle');
  96  |       await page.screenshot({ path: 'screenshots/navigate-register.png', fullPage: true });
  97  |     } catch (e) {
  98  |       test.skip(true, `Application not reachable at ${baseUrl}/register: ${e.message}`);
  99  |     }
  100 |   });
  101 | 
  102 |   test('/register displays heading Registration page renders correctly', async ({ page }) => {
  103 | await expect(page.locator('text=Registration')).toBeVisible();
  104 |   });
  105 | 
  106 |   test('form submission works correctly', async ({ page }) => {
  107 | await page.locator('[placeholder="Firstname"]').fill('Firstname');  
  108 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Firstname].png', fullPage: true });
  109 | await page.locator('[placeholder="Lastname"]').fill('Lastname');  
  110 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Lastname].png', fullPage: true });
  111 | await page.locator('[placeholder="Email"]').fill('test@example.com');  
  112 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Email].png', fullPage: true });
  113 | await page.locator('[placeholder="Password"]').fill('TestPassword123!');  
  114 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Password].png', fullPage: true });
  115 | await page.locator('[placeholder="Birthdate"]').fill('2026-01-15');  
  116 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Birthdate].png', fullPage: true });
  117 | await page.locator('[placeholder="Phone"]').fill('Phone');  
  118 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Phone].png', fullPage: true });
  119 | await page.locator('[placeholder="Address"]').fill('Address');  
  120 |   await page.screenshot({ path: 'screenshots/fill-[placeholder=Address].png', fullPage: true });
  121 | await page.locator('button:has-text("Register"), input[type=submit], button').click();  
  122 |   await page.waitForTimeout(500);  
  123 |   await page.screenshot({ path: 'screenshots/click-button:has-text(Register), input[type=submit], button.png', fullPage: true });
  124 | await expect(page.locator('text=500')).toBeHidden();
  125 | await expect(page.locator('text=Exception')).toBeHidden();
  126 | await expect(page.locator('a[href*=\'/\']')).toBeVisible();
  127 | await expect(page.locator('a[href*=\'/\']')).toBeVisible();
  128 |   });
  129 | });
  130 | test('Page /register renders without errors', async ({ page }) => {
  131 |   const response = await page.goto(`${baseUrl}/register`);  
  132 |   expect(response).not.toBeNull();  
  133 |   expect(response!.status()).toBeLessThan(500);  
  134 |   await page.waitForLoadState('networkidle');  
  135 |   await page.screenshot({ path: 'screenshots/page-loaded.png', fullPage: true });
  136 | await expect(page.locator('text=Internal Server Error')).toBeHidden();
  137 | await expect(page.locator('text=NullPointerException')).toBeHidden();
  138 | await expect(page.locator('body')).toBeVisible();
  139 | await expect(page.locator('text=Registration')).toBeVisible();
  140 |   await page.screenshot({ path: 'screenshots/result.png', fullPage: true });
  141 | });
  142 | test('Submit empty form on /register shows validation error', async ({ page }) => {
  143 |   const response = await page.goto(`${baseUrl}/register`);  
  144 |   expect(response).not.toBeNull();  
  145 |   expect(response!.status()).toBeLessThan(500);  
  146 |   await page.waitForLoadState('networkidle');  
  147 |   await page.screenshot({ path: 'screenshots/page-loaded.png', fullPage: true });
  148 | await page.locator('button:has-text("Register"), input[type=submit], button').click();  
  149 |   await page.waitForTimeout(500);  
  150 |   await page.screenshot({ path: 'screenshots/click-button:has-text(Register), input[type=submit], button.png', fullPage: true });
  151 | await expect(page.locator('text=500 Internal Server Error')).toBeHidden();
  152 | await expect(page.locator('text=NullPointerException')).toBeHidden();
  153 | await expect(page.locator('body')).toBeVisible();
  154 |   await page.screenshot({ path: 'screenshots/result.png', fullPage: true });
  155 | });
  156 | 
```