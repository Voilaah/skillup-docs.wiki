This file contains User Acceptance Test (UAT) cases mapped to business requirements and user stories.

Use it as a living document during testing cycles.

---

## **✅ How to Use**

- Each story maps to one or more test cases.
- Mark **Status**: ☐ Pass ☐ Fail ☐ Retest.
- Add bug/issue references in **Comments**.

---

# ✍️  **Epic 1: User Registration & Profile Creation**

---

## **Story 1.1: Student Registration via Email**

**User Story**:

As a student, I want to register for a new account using my email, so that I can access the platform as a registered student.

### **GTM-1.1.1 - Successful Registration**

- **Precondition**: Student is on registration form.
- **Steps**:
    1. Enter valid email, password, and details.
    2. Submit the form.
- **Expected Result**: Student redirected to dashboard + notification email received.
- **Status**: ☐ Pass  ❌  Fail ☐ Retest
- **Comments**:
 - After account creation, registration page refresh with empty fields and users are not redirected to dashboard. Neither was there any indication account was created.

### **GTM-1.1.2 - Failed Registration**

- **Precondition**: Student is on registration form.
- **Steps**:
    1. Leave mandatory field blank OR disconnect mid-form.
    2. Submit form.
- **Expected Result**: Button remain disabled to prevent form submission
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

---

## **Story 1.2: Employer Registration via Email Only**

**User Story**:

As an employer, I want to register for a new account using my work email, so that I can create an employer account securely.

### **GTM-1.2.1 - Access Employer Registration Page**

- **Steps**:
    1. Navigate to For Companies Page.
    2. Click “Post a Job For Free”
- **Expected Result**: Employer registration page is displayed.
- **Status:**  ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-1.2.2 - Register via Work Email**

- **Steps**:
    1. Enter valid work email and details.
    2. Submit form. 
- **Expected Result**: Employer redirected to dashboard + notification email sent.
- **Status:** ☐ Pass ☐ Fail  🔁 Retest
- **Comments**:
    - Accept non-applicable characters (numbers, symbols) on name field
    - Accept non-applicable characters (numbers, symbols) on organisation field (this could be acceptable)

### **GTM-1.2.2 - Confirmation Email Received**

- **Steps**:
    1. Notification email received. 
    2. Click confirm email from Notification email 
    3. Redirect to My profile
- **Expected Result**: Employer/Student redirected to my profile
- **Status:** ✅ Pass ☐ Fail  ☐ Retest
- **Comments**:

### **GTM-1.2.3 - Reject Non-Work Email**

- **Steps**: Enter non-work email (e.g., [Gmail.com](http://gmail.com/)) → Submit.
- **Expected Result**: System rejects with error message.
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:

---

# **🧑‍🎓 Epic 2: Student Flow**

---

## **Story 2.1: Skill Assessment Questionnaire**

**User Story**:

As a student, I want to complete the skill assessment questionnaire, so that my skills are recorded for matching internships.

### **GTM-2.1.1 - Access Questionnaire**

- **Precondition**: Student logged in.
- **Steps**: Go to **Account > Profile > Questionnaire**.
- **Expected Result**: Questionnaire displayed.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.1.2 - Complete Questionnaire**

- **Steps**: Fill all fields correctly → Submit.
- **Expected Result**: Data saved, student profile updated.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.1.3 - Drop-Off Handling**

- **Steps**: Close questionnaire or navigate away with unsaved changes.
- **Expected Result**: Warning dialog prompts: “Unsaved changes, do you want to leave?”
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:
    - This should be a feature for new sprint

---

## **Story 2.2: Questionnaire Validation & Edge Cases**

**User Story**:

As a student, I want validation on mandatory fields and edge scenarios, so I can complete my profile correctly.

### **GTM-2.2.1 - Mandatory Fields Validation**

- **Steps**: Leave required fields blank → Submit.
- **Expected Result**: Error messages displayed; submission blocked.
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:
Able to successfully submit even though the mandatory fields are not completed:
    - years of experience
    - resume
    
    Able to submit with error even though the mandatory fields are not completed:
    
    - when submitting with Education → Start/End Year fields empty, platform return red error message
    
    ![8940.png](attachment:74ed96f9-b5d5-4c58-884e-850744a74fe5:8940.png)
    

### **GTM-2.2.2 - Field Type Validation**

- **Steps**: Enter invalid data type (letters in number/date field) → Submit.
- **Expected Result**: Field-specific error messages displayed.
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:
    - Repeater Questions missing red validator message
    - Year of Experience red missing validator message
    - The Learning Goal field is required for submission even though it’s marked as non-mandatory
    - 

### **GTM-2.2.3 - Edge Case Length / Format**

- **Steps**: Enter extremely long text or invalid characters.
- **Expected Result**: System enforces length and format rules; errors displayed if invalid.
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:
    - Need to check with client what constitute as extremely long text for questionnaire
    - Most text fields except Numbers and Symbols even though they are not related to the field

### **GTM-2.2.4 - Invalid Date Range**

- **Steps**: Enter date outside allowed range → Submit.
- **Expected Result**: Error message shown; submission blocked.
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:
    - For education → start/end year could be 100 years apart
    - For Experience→ end date could be future date.

### **GTM-2.2.5 - Invalid File Upload**

- **Steps**: Upload unsupported file type / oversize file.
- **Expected Result**: Upload rejected; user informed of allowed types/sizes.
- **Status:** ☐ Pass ☐ Fail  🔁 Retest
- **Comments**:
    - Unable to delete uploaded resume
    - When uploading replacement resume, user is brought to step 1 without indication if reupload is successfully

---

## **Story 2.3: Job Application Status Updates**

**User Story**:

As a student, I want to see the status of my job applications.

### **GTM-2.3.1 - Application Received**

- **Steps**: Apply to a job.
- **Expected Result**: Job detail reflect job applied
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.3.2 - Application Rejected**

- **Steps**: Employer updates application status.
- **Expected Result**: Student sees “Rejected” notification via push/email.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

---

## **Story 2.4: Job Matching (Paid Student)**

**User Story**:

As a paid student, I want to see matched jobs, view job details, and apply.

### **GTM-2.4.1 - Show Job Matches**

- **Steps**: Login as paid student → Navigate to job matches.
- **Expected Result**: List of matched jobs displayed.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.4.2 - View Job Detail**

- **Steps**: Click on a matched job.
- **Expected Result**: Job detail page shown; includes applied/default state.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.4.3 - Apply for Job**

- **Steps**: Click “Apply” on job detail page.
- **Expected Result**: Application submitted; status updated to job apply
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

## **Story 2.5: Job Post State Changes for Paid Student**

**User Story**:

As a paid student, I want to receive notifications and see accurate job matching when a job post is being updated, so I can act accordingly.

### **GTM-2.5.1 - Submitted → Approved / Published**

- **Precondition**: Job in Submitted state; student matched.
- **Steps**: Admin approves job / job becomes Published.
- **Expected Result**: LLM recalculate job matches, refresh job matches
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.5.2 - Published → Draft**

- **Precondition**: Job is Published; student matched.
- **Steps**: Employer unpublishes job.
- **Expected Result**: Student no longer sees job; even if previously applied
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-2.5.5 - Rejected / Deleted Job**

- **Precondition**: Job is Rejected or Deleted; student matched.
- **Steps**: Employer deletes the job.
- **Expected Result**: Student no longer sees job; even if previously applied
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

---

# **💼 Epic 3: Employer Flow**

---

## **Story 3.1: Job Management (Draft / Submitted / Rejected / Published / Unpublished)**

**User Story**:

As an employer, I want to manage my job postings so that I can keep them up to date.

### **GTM-3.1.1 - Draft Jobs**

- **Steps**: View draft → Edit / Delete.
- **Expected Result**: Edits saved; deletion removes job.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.1.2 - Submitted Jobs**

- **Steps**: View submitted → Preview job post.
- **Expected Result**: Job preview matches candidate-facing view.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.1.3 - Rejected Jobs**

- **Steps**: View rejected → Edit / Delete.
- **Expected Result**:
    - Edit job post → ability to submit submit for approval
    - Edit job post → ability to save as draft ??
    - deletion removes job.
- **Status:** ☐ Pass ☐ Fail  🔁 Retest
- **Comments**:
    - It’s very strange user can save as draft which update the job status from reject to draft

### **GTM-3.1.4 - Published Jobs**

- **Steps**: View published → Unpublish / Preview.
- **Expected Result**: Unpublish moves job to Draft with credit refunded; preview matches candidate view.
- **Status:** ☐ Pass ☐ Fail  🔁 Retest
- **Comments**:
    - Retest required to ensure review what happened when unpublishing a job offer with candidates applied

## **Story 3.2: View Job Detail Page**

**User Story**:

Action buttons should correspond to job state (Draft / Submitted / Rejected / Published / Unpublished).

- **Steps**: Open job detail → Check available actions based on job state.
- **Expected Result**: Only relevant actions displayed per state.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

---

## **Story 3.3: Candidate Communication**

**User Story**:

As an employer, I want to send emails to shortlisted candidates.

### **GTM-3.3.1 - Send Email from Candidate Table**

- **Steps**: Select candidate(s) → Click “Send Email.”
- **Expected Result**: Email sent; confirmation shown.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.3.2 - Send Email from Candidate Detail Page**

- **Steps**: Open candidate detail → Click “Send Email.”
- **Expected Result**: Email sent; confirmation shown.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

---

## **Story 3.4: Stripe / Billing**

**User Story**:

Refunds and failed payments should be handled correctly.

### **GTM-3.4.1 - Refund Scenario**

- **Steps**: Cancel subscription → Trigger refund via Stripe.
- **Expected Result**: Refund processed; account updated; confirmation sent.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.4.2 - Failed Payment Retry**

- **Steps**: Attempt payment with invalid card → Retry with valid card.
- **Expected Result**: Failed payment logged; retry successful → account updated.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.4.3 - PromptPay Non-Recurring Payment**

- **Steps**: Pay via PromptPay (one-time).
- **Expected Result**: Payment successful; account updated; receipt sent.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.4.4 - Subscription Upgrade / Downgrade**

- **Steps**: Upgrade Free → Pro / Downgrade Pro → Free.
- **Expected Result**: Account features adjusted; notifications sent.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.4.5 - Subscription Cancellation Mid-Cycle**

- **Steps**: Cancel subscription mid-cycle.
- **Expected Result**: Access removed at correct date; notifications sent; billing updated.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

---

## **Story 3.5: Security / Permissions**

**User Story**:

Free vs Pro access control should be enforced.

### **GTM-3.5.1 - Free User Access to Pro Feature**

- **Steps**: Free user attempts Pro-only feature.
- **Expected Result**: Access blocked; paywall displayed.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

### **GTM-3.5.2 - Pro User Access**

- **Steps**: Pro user accesses Pro-only feature.
- **Expected Result**: Feature accessible; account recognized as Pro.
- **Status:** ☐ Pass ☐ Fail ☐ Retest
- **Comments**:

## **Story 3.6: Create Job Form Validation**

**User Story**:

As an employer, I want the job creation form to enforce validation rules so that job posts are complete and correct.

### **GTM-3.6.1 - Mandatory Fields Validation**

- **Precondition**: Employer on “Create Job” form.
- **Steps**: Leave required fields blank → Submit form.
- **Expected Result**: Submission blocked; error messages displayed for all mandatory fields.
- **Status:** ☐ Pass ❌ Fail ☐ Retest
- **Comments**:
    - Ability to submit when not all the mandatory fields are populated
    - There’s no validation fields that inform user submission is blocked because of missing mandatory field

### **GTM-3.6.2 - Field Type Validation**

- **Precondition**: Employer on “Create Job” form.
- **Steps**: Enter invalid data types (e.g., letters in salary or number fields, invalid email in contact).
- **Expected Result**: Field-specific error messages displayed; submission blocked.
- **Status:** ☐ Pass ☐ Fail  🔁 Retest
- **Comments**:
    - To check with client, most open text field accept numbers and symbol

### **GTM-3.6.3 - Edge Case Length / Format**

- **Precondition**: Employer on “Create Job” form.
- **Steps**: Enter unusually long text, special characters, or invalid formats in fields.
- **Expected Result**: System enforces max length / allowed characters; errors displayed if invalid.
- **Status:** ☐ Pass ☐ Fail 🔁 Retest
- **Comments**:
    - To check with client, most open text field accept numbers and symbol

### **GTM-3.6.4 - Invalid Date Range**

- **Precondition**: Employer on “Create Job” form.
- **Steps**: Enter start date after end date or invalid dates.
- **Expected Result**: Error message displayed; submission blocked until corrected.
- **Status:** ✅ Pass ☐ Fail ☐ Retest
- **Comments**:

---

# **🔔 Epic 4: Notifications**

---

## **Story 4.1: Student Flow Notifications**

### **GTM-4.1.1 - Registration Confirmation**

- **Steps**: Complete student registration via email.
- **Expected Result**: Student receives confirmation email; optional push notification.
- **Status:** ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented
- **Comments**:

### **GTM-4.1.2 - Job Matching Alert**

- **Steps**: System generates new job match for student.
- **Expected Result**: Push notification + optional email sent about new matched job(s).
- **Status:** ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented (cause we are not in a position to skim the whole 100000 users when a new single job post is published.)
- **Comments**:

### **GTM-4.1.3 - Application Received**

- **Steps**: Student applies to a job.
- **Expected Result**: Email and push notification confirming application received.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented
- **Comments**:

### **GTM-4.1.4 - Employer Updates Job**

- **Steps**: Employer updates or closes job student applied to.
- **Expected Result**: Student receives push + email notification.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented (what would be the intent here?)
- **Comments**:

---

## **Story 4.2: Employer Flow Notifications**

### **GTM-4.2.1 - New Candidate Application**

- **Steps**: Candidate applies to employer’s job posting.
- **Expected Result**: Employer receives email + push notification about new application.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented (isnt it the same as 4.1.3?)
- **Comments**:

### **GTM-4.2.2 - Candidate Shortlist / Communication**

- **Steps**: Employer shortlists candidate and sends email from candidate table/detail.
- **Expected Result**: Candidate receives email; employer sees confirmation.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented 9there i sno such defined flow yet, as this stage, the meployer can only send direct email)
- **Comments**:

### **GTM-4.2.3 - Job Status Changes**

- **Steps**: Employer submit job posting for approval.
- **Expected Result**: Admins recipients list (defined in settings) receives email + optional push notification about job status update.
- **Status:** ☐ Pass ☐ Fail ✅ Retest ☐ Not implemented
- **Comments**:

- **Steps**: Admin approves/rejects employer job posting.
- **Expected Result**: Employer receives email + optional push notification about job status update.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented (TODO quick)
- **Comments**:

---

## **Story 4.3: Payment / Subscription Notifications**

### **GTM-4.3.1 - Successful Payment**

- **Steps**: Complete Stripe / PromptPay payment.
- **Expected Result**: User receives email + optional push confirming successful payment.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented in the platform, does Stripe send one?
- **Comments**:

### **GTM-4.3.2 - Failed Payment**

- **Steps**: Payment fails (e.g., card declined, Stripe error).
- **Expected Result**: User receives email + optional push indicating failure; instructions for retry.
- **Status:** ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented in the platform, does Stripe send one?
- **Comments**:

### **GTM-4.3.3 - Subscription Renewal / Expiry**

- **Steps**: Subscription renewal occurs or is about to expire.
- **Expected Result**: User receives email + push notification about upcoming renewal or expiry.
- **Status:** ☐ Pass ☐ Fail ☐ Retest ✅ Dev in progress
- **Comments**: process: 
    - Creates renewal intents 7 days before expiry for PromptPay subscriptions
    - Sends reminder emails at 7, 5, 3, and 1 day intervals
    - Manages grace period (7 days after expiry) with reminders every 2 days

### **GTM-4.3.4 - Refund Processed**

- **Steps**: Cancel subscription → refund issued.
- **Expected Result**: User + admin receives email + push confirming refund processed.
- **Status:** ☐ Pass ☐ Fail ✅ Retest  ✅ Not implemented, at Stripe level maybe ?
- **Comments**:

---

## **Story 4.4: Admin Notifications**

**User Story**:

As an admin, I want to receive notifications for key platform events.

### **GTM-4.4.1 - New Employer Sign-Up**

- **Steps**: Employer completes registration.
- **Expected Result**: Admin receives email notification with employer details.
- **Status:** ☐ Pass ☐ Fail ☐ Retest  ✅ Not implemented (TODO quick)
- **Comments**:

### **GTM-4.4.2 - New Job Post Submitted**

- **Steps**: Employer submits a new job posting for approval.
- **Expected Result**: Admin receives email notification with job details. Admin recipients list to be defined in Job Portal settings
- **Status:** ☐ Pass ☐ Fail  ✅ Retest
- **Comments**:

### **GTM-4.4.3 - Refund Notification**

- **Steps**: Refund processed via Stripe.
- **Expected Result**: Admin receives notification with details.
- **Status:** ☐ Pass ☐ Fail ✅ Retest  ✅ Not implemented ? maybe already done with Sripe
- **Comments**: