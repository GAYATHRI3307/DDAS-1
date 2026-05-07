# DDAS Testing Checklist

## Test Environment
- Browser: Open http://localhost:3000
- Backend: http://localhost:5000/api (running)
- Database: MongoDB Atlas (connected)
- Test Files: 
  - test_file_1.txt (exact duplicate test)
  - test_file_2.txt (semantic similarity test)

---

## Phase 1: User Authentication

### Step 1.1 - Register New Account
**Location:** http://localhost:3000/register

1. Click "Don't have an account? Register"
2. Fill in the registration form:
   - **Full Name:** Gayathri Sowmya
   - **Email:** gayathri@ddas.test
   - **Password:** Ddas@12345
   - **Confirm Password:** Ddas@12345
3. Click "Register"
4. **Expected Result:** 
   - Account created successfully
   - Redirected to Dashboard
   - Token stored in localStorage
   - Status: ✓ PASS / ✗ FAIL

### Step 1.2 - Login
**Location:** http://localhost:3000/login

1. Log out if already logged in (Profile > Logout)
2. Enter email: gayathri@ddas.test
3. Enter password: Ddas@12345
4. Click "Login"
5. **Expected Result:**
   - Login successful
   - Redirected to Dashboard
   - Status: ✓ PASS / ✗ FAIL

---

## Phase 2: File Upload & Duplicate Detection

### Step 2.1 - Upload First File (New Upload)
**Location:** http://localhost:3000/upload

1. Click "Upload" tab
2. Drag and drop `test_file_1.txt` into the upload area
   (Or click the area and select the file)
3. **Expected Result:**
   - Upload progress bar appears
   - File uploads successfully
   - Response shows: "New File Uploaded"
   - File appears in upload history
   - Status: ✓ PASS / ✗ FAIL

### Step 2.2 - Upload Exact Duplicate
**Location:** http://localhost:3000/upload

1. Upload the SAME file again (`test_file_1.txt`)
2. **Expected Result:**
   - Alert appears: "Exact Duplicate Detected"
   - Message shows the original file name
   - Duplicate type: "exact"
   - Status: ✓ PASS / ✗ FAIL

### Step 2.3 - Upload Semantically Similar File
**Location:** http://localhost:3000/upload

1. Upload `test_file_2.txt` (similar content)
2. **Expected Result:**
   - Upload successful
   - AI detects semantic similarity
   - Alert shows: "Semantic Duplicate Detected"
   - Similarity score displayed (should be between 0.75-0.99)
   - Duplicate type: "semantic"
   - Status: ✓ PASS / ✗ FAIL

---

## Phase 3: File Management

### Step 3.1 - View All Files
**Location:** http://localhost:3000/files

1. Click "My Files" tab
2. **Expected Result:**
   - All uploaded files displayed in table
   - Columns: Filename, Type, Size, Upload Date, Actions
   - Should show 2-3 files depending on uploads
   - Status: ✓ PASS / ✗ FAIL

### Step 3.2 - Search Files
**Location:** http://localhost:3000/files

1. In the search box, type "test"
2. **Expected Result:**
   - File list filtered to show only matching files
   - Status: ✓ PASS / ✗ FAIL

### Step 3.3 - Download File
**Location:** http://localhost:3000/files

1. Click the download icon next to any file
2. **Expected Result:**
   - File downloads to your computer
   - Filename is preserved
   - Status: ✓ PASS / ✗ FAIL

### Step 3.4 - Delete File
**Location:** http://localhost:3000/files

1. Click the delete icon (trash icon) next to a file
2. Confirm deletion in popup
3. **Expected Result:**
   - File removed from table
   - File still exists in database (soft delete)
   - Status: ✓ PASS / ✗ FAIL

---

## Phase 4: Analytics & Reporting

### Step 4.1 - View Dashboard Analytics
**Location:** http://localhost:3000/dashboard

1. Click "Dashboard" tab
2. **Expected Result:**
   - Statistics cards displayed:
     * Total Files: 2-3
     * Exact Duplicates: 1
     * Semantic Duplicates: 1
     * Total Storage: > 0 KB
   - Recent activity list shown
   - Status: ✓ PASS / ✗ FAIL

### Step 4.2 - View Detailed Reports
**Location:** http://localhost:3000/reports

1. Click "Reports & Analytics" tab
2. **Expected Result:**
   - Pie chart: File type distribution
   - Bar chart: Duplicate types count
   - Line chart: Upload timeline
   - Summary statistics displayed
   - Status: ✓ PASS / ✗ FAIL

---

## Phase 5: Alerts System

### Step 5.1 - View Duplicate Alerts
**Location:** http://localhost:3000/alerts

1. Click "Alerts" tab
2. **Expected Result:**
   - Duplicate alerts displayed in list
   - Shows: Filename, Duplicate Type, Timestamp
   - Should show 1 exact + 1 semantic duplicate alert
   - Mark as read option available
   - Status: ✓ PASS / ✗ FAIL

### Step 5.2 - Mark Alert as Read
**Location:** http://localhost:3000/alerts

1. Click on an alert to mark as read
2. **Expected Result:**
   - Alert visually changes (color/style change)
   - Status: ✓ PASS / ✗ FAIL

---

## Phase 6: User Profile

### Step 6.1 - View Profile
**Location:** http://localhost:3000/profile

1. Click "Profile" tab
2. **Expected Result:**
   - User info displayed:
     * Name: Gayathri Sowmya
     * Email: gayathri@ddas.test
     * Join Date
     * Total Uploads: 2-3
   - Status: ✓ PASS / ✗ FAIL

### Step 6.2 - Logout
**Location:** http://localhost:3000/profile

1. Click "Logout" button
2. **Expected Result:**
   - Logged out successfully
   - Redirected to Login page
   - Token removed from localStorage
   - Status: ✓ PASS / ✗ FAIL

---

## Summary

Total Test Cases: 15
- Phase 1 (Auth): 2 tests
- Phase 2 (Upload): 3 tests
- Phase 3 (Files): 4 tests
- Phase 4 (Analytics): 2 tests
- Phase 5 (Alerts): 2 tests
- Phase 6 (Profile): 2 tests

**PASS Rate:** _____ / 15 (___%)

---

## Notes & Issues Found

[Write any errors or issues encountered here]

