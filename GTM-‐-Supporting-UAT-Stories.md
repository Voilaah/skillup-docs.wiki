# 🧪 UAT Test Cases

This file contains User Acceptance Test (UAT) cases mapped to business requirements and user stories.  
Use it as a living document during testing cycles.

---

## ✅ How to Use
- Each story maps to one or more test cases.
- Mark **Status**: ☐ Pass ☐ Fail ☐ Retest.
- Add bug/issue references in **Comments**.

---

# 📚 Epic 1: Student & Employer Registration + Assessment

---

## Story 1.1: Student Registration via Email
**User Story**:  
As a student, I want to register for a new account using my email, so that I can access the platform as a registered student.

### TC-1.1.1 - Open Registration Page
- **Precondition**: None
- **Steps**:  
  1. Navigate to homepage.  
  2. Click "Register as Student."  
- **Expected Result**: Student registration page is displayed.  
- **Status**: ☐ Pass ☐ Fail ☐ Retest  
- **Comments**:  

### TC-1.1.2 - Successful Registration
- **Precondition**: Student is on registration form.  
- **Steps**:  
  1. Enter valid email, password, and details.  
  2. Submit the form.  
- **Expected Result**: Student redirected to dashboard + notification email received.  
- **Status**: ☐ Pass ☐ Fail ☐ Retest  
- **Comments**:  

### TC-1.1.3 - Failed Registration
- **Precondition**: Student is on registration form.  
- **Steps**:  
  1. Leave mandatory field blank OR disconnect mid-form.  
  2. Submit form.  
- **Expected Result**: Error message displayed, form not reset.  
- **Status**: ☐ Pass ☐ Fail ☐ Retest  
- **Comments**:  

---

## Story 1.2: Employer Registration via Social Media
**User Story**:  
As an employer, I want to register for a new account using Facebook or Gmail, so that I can create an employer account quickly.

### TC-1.2.1 - Access Employer Registration Page
- **Steps**:  
  1. Navigate to homepage.  
  2. Click "For Companies."  
- **Expected Result**: Employer registration page is displayed.  
- **Status**: ☐ Pass ☐ Fail ☐ Retest  

### TC-1.2.2 - Register via Facebook/Gmail
- **Steps**:  
  1. Select Facebook or Gmail option.  
  2. Authenticate successfully.  
- **Expected Result**: Employer redirected to dashboard + notification email sent.  
- **Status**: ☐ Pass ☐ Fail ☐ Retest  

### TC-1.2.3 - Register via Work Email
- **Steps**:  
  1. Select "Register with Email."  
  2. Enter non-work email (e.g., Gmail.com).  
- **Expected Result**: System rejects non-work email with error message.  
- **Status**: ☐ Pass ☐ Fail ☐ Retest  

---

## Story 1.3: Student Skill Assessment
**User Story**:  
As a student, I want to complete the skill assessment questionnaire, so that my skills are recorded for matching internships.

### TC-1.3.1 - Access Questionnaire
- **Precondition**: Student logged in.  
- **Steps**:  
  1. Go to **Account > Profile > Questionnaire**.  
- **Expected Result**: Questionnaire is displayed.  

### TC-1.3.2 - Complete Questionnaire
- **Steps**:  
  1. Fill in all fields (use correct field types: date picker, dropdowns, etc.).  
  2. Submit responses.  
- **Expected Result**: Data saved, student profile updated.  

---

## Story 1.4: Questionnaire Submission Validation Errors
**User Story**:  
As a student, I want the system to clearly highlight errors in my questionnaire submission, so I can correct them.

### TC-1.4.1 - Missing Required Fields
- **Steps**:  
  1. Leave mandatory field blank.  
  2. Submit form.  
- **Expected Result**: Error message shown, submission blocked.  

### TC-1.4.2 - Invalid Inputs
- **Steps**:  
  1. Enter invalid data (e.g., letters in date field).  
- **Expected Result**: Field-specific error guidance shown.  

### TC-1.4.3 - Correct & Resubmit
- **Steps**:  
  1. Correct errors.  
  2. Resubmit form.  
- **Expected Result**: Submission succeeds, previously entered responses retained.  

---

## Story 1.5: Student Drop-Off Handling
**User Story**:  
As a student, I want progress saved if I leave the skill assessment, so I can resume later.

### TC-1.5.1 - Navigate Away with Unsaved Changes
- **Steps**:  
  1. Enter data in questionnaire.  
  2. Attempt to close or navigate away.  
- **Expected Result**: Warning dialog prompts: “Unsaved changes, do you want to leave?”  

---

# 📚 Epic 2: Employer Dashboard

---

## Story 2.1: Create Job
**User Story**:  
As an employer, I want to create a new job posting, so that I can attract candidates.

### TC-2.1.1 - Access Job Form
- **Steps**: Employer clicks "Create Job" from dashboard.  
- **Expected Result**: Job form displayed.  

### TC-2.1.2 - Save Draft
- **Steps**: Fill partial job details → Save as draft.  
- **Expected Result**: Job saved in "Draft" status.  

### TC-2.1.3 - Submit Job
- **Steps**: Complete job details → Submit.  
- **Expected Result**: Status = "Submitted."  

---

## Story 2.2: Approve Created Job
### TC-2.2.1 - Approve Job
- **Precondition**: Admin logged in. Job status = Submitted.  
- **Steps**: Admin approves job.  
- **Expected Result**: Status = "Published", employer notified.  

---

## Story 2.3: Actions on Draft Jobs
- View, edit, delete draft job → changes persist.  

---

## Story 2.4: Actions on Submitted Jobs
- Employer can **view** and **preview** submitted jobs.  

---

## Story 2.5: Actions on Rejected Jobs
- Employer can **view** rejected job details.  
- Employer can **delete** rejected job.  

---

## Story 2.6: Actions on Published Jobs
- Employer can **view, unpublish, preview** published jobs.  

---

## Story 2.7: Actions on Unpublished Jobs
- Employer can **view, delete, preview** unpublished jobs.  

---

## Story 2.8: View Candidate Detail
- Employer can open candidate profile from job.  
- Candidate detail includes **matching score, name, etc.**  
- Employer can return to list view.  

---

## Story 2.9: View Job Preview
- Employer can preview jobs in **Draft, Submitted, or Unpublished** state.  
- Preview matches candidate-facing view.  

---

## Story 2.10: Upgrade Plan
- Access upgrade options from dashboard.  
- Stripe Checkout flow:  
  - ✅ Success → Account = Paid Plan.  
  - ❌ Fail/Cancel → Account remains Free Plan.  

---

## Story 2.11: View Candidate List
- Employer can see list of candidates per job.  
- List shows **name, status, application date**.  
- Click → opens candidate detail.  

---

## Story 2.12: Organisation Settings
- Employer can open Organisation Settings.  
- Update logo, description, website.  
- Changes saved + reflected across job posts.  

---

# 📌 Notes
- Status fields (☐ Pass / ☐ Fail / ☐ Retest) to be updated during execution.
- Bugs discovered → link to GitHub Issue ID in **Comments**.