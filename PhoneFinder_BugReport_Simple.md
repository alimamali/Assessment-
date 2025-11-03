# Phone Finder - Bug Report & RCA

---

### Bug ID: BUG_001
**Title:** Signup form accepts invalid email format  
**Severity:** High  
**Steps to Reproduce:**
1. Open the Signup page  
2. Enter email as `user@`  
3. Enter a valid password  
4. Click on Sign Up  
**Expected Result:** System should show an error message for invalid email.  
**Actual Result:** Form is submitted without showing any validation message.  
**Evidence:** Screenshot – email_validation_bug.png  
**Root Cause:** Frontend – Missing regex validation for email format.  

---

### Bug ID: BUG_002
**Title:** Login page doesn’t show error for wrong credentials  
**Severity:** Medium  
**Steps to Reproduce:**
1. Go to Login page  
2. Enter wrong email or password  
3. Click on Login  
**Expected Result:** User should see “Invalid credentials” message.  
**Actual Result:** No message appears, page just reloads.  
**Evidence:** Screenshot – login_error_missing.png  
**Root Cause:** Backend – API doesn’t return proper error message, frontend fails to display message.  

---

### Bug ID: BUG_003
**Title:** Enrichment data not loading on slow network  
**Severity:** High  
**Steps to Reproduce:**
1. Open Enrichment page  
2. Use slow 3G network mode  
3. Observe data loading behavior  
**Expected Result:** Data should load after delay with visible loader.  
**Actual Result:** Loader disappears but data remains blank.  
**Evidence:** Screenshot – enrichment_blank_state.png  
**Root Cause:** Both – API timeout not handled, frontend lacks retry logic.  

---

### Bug ID: BUG_004
**Title:** Verification page accessible without login  
**Severity:** Critical  
**Steps to Reproduce:**
1. Logout from the app  
2. Directly visit /verification page  
**Expected Result:** Should redirect to login page.  
**Actual Result:** Page opens partially with empty data.  
**Evidence:** Screenshot – unauthorized_verification_access.png  
**Root Cause:** Backend – Missing auth middleware on verification route.  

---

### Bug ID: BUG_005
**Title:** Logout doesn’t invalidate session token  
**Severity:** Critical  
**Steps to Reproduce:**
1. Login with valid credentials  
2. Click Logout  
3. Use the same token to call /enrichment API  
**Expected Result:** API should reject request (401 Unauthorized).  
**Actual Result:** API still returns data successfully.  
**Evidence:** Screenshot – logout_token_bug.png  
**Root Cause:** Backend – Logout API doesn’t revoke token from server/session.  

---
