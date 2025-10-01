<p>This file contains User Acceptance Test (UAT) cases mapped to business requirements and user stories.</p>
<p>Use it as a living document during testing cycles.</p>
<hr>
<p><strong>✅ How to Use</strong></p>
<ul>
<li>Each story maps to one or more test cases.</li>
<li>Mark <strong>Status</strong>: ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li>Add bug/issue references in <strong>Comments</strong>.</li>
</ul>
<h1>✍️ <strong>Epic 1: User Registration &amp; Profile Creation</strong></h1>
<hr>
<h2><strong>Story 1.1: Student Registration via Email</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As a student, I want to register for a new account using my email, so that I can access the platform as a registered student.</p>
<h3><strong>GTM-1.1.1 - Successful Registration</strong></h3>
<ul>
<li><strong>Precondition</strong>: Student is on registration form.</li>
<li><strong>Steps</strong>:
<ol>
<li>Enter valid email, password, and details.</li>
<li>Submit the form.</li>
</ol>
</li>
<li><strong>Expected Result</strong>: Student redirected to dashboard + notification email received.</li>
<li><strong>Status</strong>: ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
<li>After account creation, registration page refresh with empty fields and users are not redirected to dashboard. Neither was there any indication account was created.</li>
</ul>
<h3>✅ <strong>GTM-1.1.2 - Failed Registration</strong></h3>
<ul>
<li><strong>Precondition</strong>: Student is on registration form.</li>
<li><strong>Steps</strong>:
<ol>
<li>Leave mandatory field blank OR disconnect mid-form.</li>
<li>Submit form.</li>
</ol>
</li>
<li><strong>Expected Result</strong>: Button remain disabled to prevent form submission</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<hr>
<h2><strong>Story 1.2: Employer Registration via Email Only</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As an employer, I want to register for a new account using my work email, so that I can create an employer account securely.</p>
<h3>✅ <strong>GTM-1.2.1 - Access Employer Registration Page</strong></h3>
<ul>
<li><strong>Steps</strong>:
<ol>
<li>Navigate to For Companies Page.</li>
<li>Click “Post a Job For Free”</li>
</ol>
</li>
<li><strong>Expected Result</strong>: Employer registration page is displayed.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3><strong>GTM-1.2.2 - Register via Work Email</strong></h3>
<ul>
<li><strong>Steps</strong>:
<ol>
<li>Enter valid work email and details.</li>
<li>Submit form.</li>
</ol>
</li>
<li><strong>Expected Result</strong>: Employer redirected to dashboard + notification email sent.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ✅ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Accept non-applicable characters (numbers, symbols) on name field</li>
<li>Accept non-applicable characters (numbers, symbols) on organisation field (this could be acceptable)</li>
</ul>
</li>
</ul>
<h3>✅ <strong>GTM-1.2.3 - Confirmation Email Received</strong></h3>
<ul>
<li><strong>Steps</strong>:
<ol>
<li>Notification email received.</li>
<li>Click confirm email from Notification email</li>
<li>Redirect to My profile</li>
</ol>
</li>
<li><strong>Expected Result</strong>: Employer/Student redirected to my profile</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3><strong>GTM-1.2.4 - Reject Non-Work Email</strong></h3>
<ul>
<li><strong>Steps</strong>: Enter non-work email (e.g., <a href="http://gmail.com/">Gmail.com</a>) → Submit.</li>
<li><strong>Expected Result</strong>: System rejects with error message.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest  ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<hr>
<h1><strong>🧑‍🎓 Epic 2: Student Flow</strong></h1>
<hr>
<h2><strong>Story 2.1: Skill Assessment Questionnaire</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As a student, I want to complete the skill assessment questionnaire, so that my skills are recorded for matching internships.</p>
<h3>✅ <strong>GTM-2.1.1 - Access Questionnaire</strong></h3>
<ul>
<li><strong>Precondition</strong>: Student logged in.</li>
<li><strong>Steps</strong>: Go to <strong>Account &gt; Profile &gt; Questionnaire</strong>.</li>
<li><strong>Expected Result</strong>: Questionnaire displayed.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>✅ <strong>GTM-2.1.2 - Complete Questionnaire</strong></h3>
<ul>
<li><strong>Steps</strong>: Fill all fields correctly → Submit.</li>
<li><strong>Expected Result</strong>: Data saved, student profile updated.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3><strong>GTM-2.1.3 - Drop-Off Handling</strong></h3>
<ul>
<li><strong>Steps</strong>: Close questionnaire or navigate away with unsaved changes.</li>
<li><strong>Expected Result</strong>: Warning dialog prompts: “Unsaved changes, do you want to leave?”</li>
<li><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>This should be a feature for new sprint</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Story 2.2: Questionnaire Validation &amp; Edge Cases</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As a student, I want validation on mandatory fields and edge scenarios, so I can complete my profile correctly.</p>
<h3><strong>GTM-2.2.1 - Mandatory Fields Validation</strong></h3>
<ul>
<li>
<p><strong>Steps</strong>: Leave required fields blank → Submit.</p>
</li>
<li>
<p><strong>Expected Result</strong>: Error messages displayed; submission blocked.</p>
</li>
<li>
<p><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</p>
</li>
<li>
<p><strong>Comments</strong>:
Able to successfully submit even though the mandatory fields are not completed:</p>
<ul>
<li>years of experience</li>
<li>resume</li>
</ul>
<p>Able to submit with error even though the mandatory fields are not completed:</p>
<ul>
<li>when submitting with Education → Start/End Year fields empty, platform return red error message</li>
</ul>
</li>
<li>
<p><a href="https://github.com/Voilaah/skillup-jobportal-hub/issues/25">https://github.com/Voilaah/skillup-jobportal-hub/issues/25</a></p>
</li>
</ul>
<h3><strong>GTM-2.2.2 - Field Type Validation</strong></h3>
<ul>
<li><strong>Steps</strong>: Enter invalid data type (letters in number/date field) → Submit.</li>
<li><strong>Expected Result</strong>: Field-specific error messages displayed.</li>
<li><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Repeater Questions missing red validator message</li>
<li>Year of Experience red missing validator message</li>
<li>The Learning Goal field is required for submission even though it’s marked as non-mandatory</li>
<li><a href="https://github.com/Voilaah/skillup-jobportal-hub/issues/26">https://github.com/Voilaah/skillup-jobportal-hub/issues/26</a></li>
</ul>
</li>
</ul>
<h3><strong>GTM-2.2.3 - Edge Case Length / Format</strong></h3>
<ul>
<li><strong>Steps</strong>: Enter extremely long text or invalid characters.</li>
<li><strong>Expected Result</strong>: System enforces length and format rules; errors displayed if invalid.</li>
<li><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Need to check with client what constitute as extremely long text for questionnaire</li>
<li>Most text fields except Numbers and Symbols even though they are not related to the field</li>
</ul>
</li>
</ul>
<h3><strong>GTM-2.2.4 - Invalid Date Range</strong></h3>
<ul>
<li><strong>Steps</strong>: Enter date outside allowed range → Submit.</li>
<li><strong>Expected Result</strong>: Error message shown; submission blocked.</li>
<li><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>For education → start/end year could be 100 years apart</li>
<li>For Experience→ end date could be future date.</li>
<li><a href="https://github.com/Voilaah/skillup-jobportal-hub/issues/27">https://github.com/Voilaah/skillup-jobportal-hub/issues/27</a></li>
</ul>
</li>
</ul>
<h3><strong>GTM-2.2.5 - Invalid File Upload</strong></h3>
<ul>
<li><strong>Steps</strong>: Upload unsupported file type / oversize file.</li>
<li><strong>Expected Result</strong>: Upload rejected; user informed of allowed types/sizes.</li>
<li><strong>Status:</strong> ☐ Pass  ❌  Fail  ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Unable to delete uploaded resume</li>
<li>When uploading replacement resume, user is brought to step 1 without indication if reupload is successfully</li>
<li><a href="https://github.com/Voilaah/skillup-jobportal-hub/issues/28">https://github.com/Voilaah/skillup-jobportal-hub/issues/28</a></li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Story 2.3: Job Application Status Updates</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As a student, I want to see the status of my job applications.</p>
<h3>✅ <strong>GTM-2.3.1 - Application Received</strong></h3>
<ul>
<li><strong>Steps</strong>: Apply to a job.</li>
<li><strong>Expected Result</strong>: Job detail reflect job applied</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3><strong>GTM-2.3.2 - Application Rejected</strong></h3>
<ul>
<li><strong>Steps</strong>: Employer updates application status.</li>
<li><strong>Expected Result</strong>: Student sees “Rejected” notification via push/email.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅  Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>We don’t have the ability to reject candidate yet.</li>
<li>Something to consider next sprint</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>Story 2.4: Job Matching (Paid Student)</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As a paid student, I want to see matched jobs, view job details, and apply.</p>
<h3><strong>GTM-2.4.1 - Show Job Matches</strong></h3>
<ul>
<li><strong>Steps</strong>: Login as paid student → Navigate to job matches.</li>
<li><strong>Expected Result</strong>: List of matched jobs displayed.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3><strong>GTM-2.4.2 - View Job Detail</strong></h3>
<ul>
<li><strong>Steps</strong>: Click on a matched job.</li>
<li><strong>Expected Result</strong>: Job detail page shown; includes applied/default state.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3><strong>GTM-2.4.3 - Apply for Job</strong></h3>
<ul>
<li><strong>Steps</strong>: Click “Apply” on job detail page.</li>
<li><strong>Expected Result</strong>: Application submitted; status updated to job apply</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<hr>
<h2><strong>Story 2.5: Job Post State Changes for Paid Student</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As a paid student, I want to receive notifications and see accurate job matching when a job post is being updated, so I can act accordingly.</p>
<h3><strong>GTM-2.5.1 - Submitted → Approved / Published</strong></h3>
<ul>
<li><strong>Precondition</strong>: Job in Submitted state; student matched.</li>
<li><strong>Steps</strong>: Admin approves job / job becomes Published.</li>
<li><strong>Expected Result</strong>: LLM recalculate job matches, refresh job matches</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
<li>Jax: validation is required on this test case. My understanding is that match scores and job matches will be recalculated whenever new job is published. If so, Alec should be the one validating this test case. Similar to GTM-2.5.2  is it okay for student to no longer able to view jobs that they previously applied to?</li>
</ul>
<h3>✅  <strong>GTM-2.5.2 - Published → Draft</strong></h3>
<ul>
<li><strong>Precondition</strong>: Job is Published; student matched.</li>
<li><strong>Steps</strong>: Employer unpublishes job.</li>
<li><strong>Expected Result</strong>: Student no longer sees job; even if previously applied</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>is it okay for student to no longer able to view jobs that they previously applied to, after the job goes unpublish/draft?</li>
<li>After i moved the job from Publish → Draft → (Back to) Publish, as a student,
<ul>
<li>i was able to view the job again</li>
<li>Previous application status was reflected. i.e. Applied was shown when student previously applied for the job</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3></h3>
<hr>
<h1><strong>💼 Epic 3: Employer Flow</strong></h1>
<hr>
<h2><strong>Story 3.1: Job Management</strong></h2>
<p><strong>User Story</strong>:</p>
<p>As an employer, I want to manage my job postings so that I can keep them up to date.</p>
<h3>✅ <strong>GTM-3.1.1 - Draft Jobs</strong></h3>
<ul>
<li><strong>Steps</strong>: View draft → Edit / Delete.</li>
<li><strong>Expected Result</strong>: Edits saved; deletion removes job.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>✅ <strong>GTM-3.1.2 - Submitted Jobs</strong></h3>
<ul>
<li><strong>Steps</strong>: View submitted → Preview job post.</li>
<li><strong>Expected Result</strong>: Job preview matches candidate-facing view.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>✅ <strong>GTM-3.1.3 - Rejected Jobs</strong></h3>
<ul>
<li><strong>Steps</strong>: View rejected → Edit / Delete.</li>
<li><strong>Expected Result</strong>:
<ul>
<li>Edit job post → ability to submit submit for approval</li>
<li>Edit job post → ability to save as draft</li>
<li>deletion removes job.</li>
</ul>
</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>It’s seems strange to allow user to save as draft as that updates the job status from reject to draft</li>
</ul>
</li>
</ul>
<h3>✅ <strong>GTM-3.1.4 - Published Jobs</strong></h3>
<ul>
<li><strong>Steps</strong>: View published → Unpublish / Preview.</li>
<li><strong>Expected Result</strong>: Unpublish moves job to Draft with credit refunded;</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Tested: When unpublished, credits is refunded.</li>
</ul>
</li>
</ul>
<h3><strong>GTM-3.1.5 - Create Job Post with No Credits</strong></h3>
<ul>
<li><strong>Precondition</strong>: Employer logged in; account has zero job post credits; attempting to create a new job.</li>
<li><strong>Steps</strong>:
<ol>
<li>Navigate to “Create Job” form from dashboard.</li>
<li>Fill in job details.</li>
<li>Attempt to submit the job post.</li>
</ol>
</li>
<li><strong>Expected Result</strong>:
<ul>
<li>Submission blocked.</li>
<li>System displays a message: “Insufficient job credits. Please upgrade your plan or purchase additional credits.”</li>
<li>Employer is redirected to upgrade/credit purchase page (optional).</li>
</ul>
</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Need dev team help to recreate a scenario with 25 jobs created if possible</li>
</ul>
</li>
</ul>
<h2>Story 3.2: View Job Detail Page</h2>
<p><strong>User Story</strong>:</p>
<p>Action buttons should correspond to job state (Draft / Submitted / Rejected / Published / Unpublished).</p>
<h3><strong>GTM-3.2 -</strong> View Job Detail Page</h3>
<ul>
<li><strong>Steps</strong>: Open job detail → Check available actions based on job state.</li>
<li><strong>Expected Result</strong>: Only relevant actions displayed per state.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<hr>
<h2>Story 3.3: Candidate Communication</h2>
<p><strong>User Story</strong>:</p>
<p>As an employer, I want to send emails to shortlisted candidates.</p>
<h3>✅ GTM-3.3.1 - Send Email from Candidate Table</h3>
<ul>
<li><strong>Steps</strong>: Select candidate(s) → Click “Send Email.”</li>
<li><strong>Expected Result</strong>: Email sent; confirmation shown.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>✅ GTM-3.3.2 - Send Email from Candidate Detail Page</h3>
<ul>
<li><strong>Steps</strong>: Open candidate detail → Click “Send Email.”</li>
<li><strong>Expected Result</strong>: Email sent; confirmation shown.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<hr>
<h2>Story 3.4: Stripe / Billing</h2>
<p><strong>User Story</strong>:</p>
<p>Refunds and failed payments should be handled correctly.</p>
<h3>GTM-3.4.1 - Refund Scenario</h3>
<ul>
<li><strong>Steps</strong>: Admin cancel subscription → Trigger refund via Stripe.</li>
<li><strong>Expected Result</strong>: Refund processed; account updated; confirmation sent.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Jax: Can we test this on our own? Or do we get client to test?</li>
</ul>
</li>
</ul>
<h3>GTM-3.4.2 - PromptPay Non-Recurring Payment</h3>
<ul>
<li><strong>Steps</strong>: Pay via PromptPay (one-time).</li>
<li><strong>Expected Result</strong>: Payment successful; account updated; receipt sent.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-3.4.2 - PromptPay Recurring Payment</h3>
<ul>
<li><strong>Steps</strong>: Attempt payment to next billing cycle invoice</li>
<li><strong>Expected Result</strong>: Scan QR Code on email; successful → subscription status updated.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-3.4.4 - Credit Card Payment</h3>
<ul>
<li><strong>Steps</strong>: Pay via Credit Card.</li>
<li><strong>Expected Result</strong>: Payment successful; account updated; receipt sent.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-3.4.5 - Subscription Upgrade / Downgrade</h3>
<ul>
<li><strong>Steps</strong>: Upgrade Free → Pro / Downgrade Pro → Free.</li>
<li><strong>Expected Result</strong>: Account features adjusted; notifications sent.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-3.4.6 - Subscription Cancellation Mid-Cycle</h3>
<ul>
<li><strong>Steps</strong>: Cancel subscription mid-cycle.</li>
<li><strong>Expected Result</strong>: Access removed at correct date; notifications sent; billing updated.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<hr>
<h2>Story 3.5: Security / Permissions</h2>
<p><strong>User Story</strong>:</p>
<p>Free vs Pro access control should be enforced.</p>
<h3>GTM-3.5.1 - Free User Access to Pro Feature</h3>
<ul>
<li><strong>Steps</strong>: Free user attempts Pro-only feature.</li>
<li><strong>Expected Result</strong>: Access blocked; paywall displayed.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-3.5.2 - Pro User Access</h3>
<ul>
<li><strong>Steps</strong>: Pro user accesses Pro-only feature.</li>
<li><strong>Expected Result</strong>: Feature accessible; account recognized as Pro.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Pro/subscribed badges are not implemented yet</li>
</ul>
</li>
</ul>
<hr>
<h2>Story 3.6: Create Job Form Validation</h2>
<p><strong>User Story</strong>:</p>
<p>As an employer, I want the job creation form to enforce validation rules so that job posts are complete and correct.</p>
<h3>GTM-3.6.1 - Mandatory Fields Validation</h3>
<ul>
<li><strong>Precondition</strong>: Employer on “Create Job” form.</li>
<li><strong>Steps</strong>: Leave required fields blank → Submit form.</li>
<li><strong>Expected Result</strong>: Submission blocked; error messages displayed for all mandatory fields.</li>
<li><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Ability to submit when not all the mandatory fields are populated</li>
<li>There’s no validation fields that inform user submission is blocked because of missing mandatory field</li>
<li><a href="https://github.com/Voilaah/skillup-jobportal-hub/issues/29">https://github.com/Voilaah/skillup-jobportal-hub/issues/29</a></li>
</ul>
</li>
</ul>
<h3>GTM-3.6.2 - Field Type Validation</h3>
<ul>
<li><strong>Precondition</strong>: Employer on “Create Job” form.</li>
<li><strong>Steps</strong>: Enter invalid data types (e.g., letters in salary or number fields, invalid email in contact).</li>
<li><strong>Expected Result</strong>: Field-specific error messages displayed; submission blocked.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ✅ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>To check with client, most open text field accept numbers and symbol</li>
</ul>
</li>
</ul>
<h3>GTM-3.6.3 - Edge Case Length / Format</h3>
<ul>
<li><strong>Precondition</strong>: Employer on “Create Job” form.</li>
<li><strong>Steps</strong>: Enter unusually long text, special characters, or invalid formats in fields.</li>
<li><strong>Expected Result</strong>: System enforces max length / allowed characters; errors displayed if invalid.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ✅ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>To check with client, most open text field accept numbers and symbol</li>
</ul>
</li>
</ul>
<h3>GTM-3.6.4 - Invalid Date Range</h3>
<ul>
<li><strong>Precondition</strong>: Employer on “Create Job” form.</li>
<li><strong>Steps</strong>: Enter start date after end date or invalid dates.</li>
<li><strong>Expected Result</strong>: Error message displayed; submission blocked until corrected.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h1>🔔 Epic 4: Notifications</h1>
<hr>
<h2>Story 4.1: Student Flow Notifications</h2>
<h3>GTM-4.1.1 - Registration Confirmation</h3>
<ul>
<li><strong>Steps</strong>: Complete student registration via email.</li>
<li><strong>Expected Result</strong>: Student receives confirmation email; optional push notification.</li>
<li><strong>Status:</strong> ✅ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-4.1.2 - Job Matching Alert</h3>
<ul>
<li><strong>Steps</strong>: System generates new job match for student.</li>
<li><strong>Expected Result</strong>: Push notification + optional email sent about new matched job(s).</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>: Platform currently cannot process notifications for all 100,000 users when a single new job is posted.</li>
</ul>
<h3>GTM-4.1.3 - Application Received</h3>
<ul>
<li><strong>Steps</strong>: Student applies to a job.</li>
<li><strong>Expected Result</strong>: Email and push notification confirming application received.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-4.1.4 - Employer Updates Job</h3>
<ul>
<li><strong>Steps</strong>: Employer updates or closes job student applied to.</li>
<li><strong>Expected Result</strong>: Student receives push + email notification.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Clarification needed on intended behavior for notifications when an employer updates or closes a job.</li>
</ul>
</li>
</ul>
<hr>
<h2>Story 4.2: Employer Flow Notifications</h2>
<h3>GTM-4.2.1 - New Job Post Created</h3>
<ul>
<li><strong>Precondition</strong>: Employer logged in with sufficient job credits.</li>
<li><strong>Steps</strong>:
<ol>
<li>Navigate to “Create Job” form.</li>
<li>Fill in all required fields.</li>
<li>Submit the job posting.</li>
</ol>
</li>
<li><strong>Expected Result</strong>:
<ul>
<li>Job is saved with status “Submitted.”</li>
<li>Admin receives email notification with job details.</li>
<li>Employer sees confirmation message.</li>
</ul>
</li>
<li><strong>Status:</strong> ☐ Pass ❌ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>No employer notification email received</li>
</ul>
</li>
</ul>
<h3>GTM-4.2.2 - New Candidate Application</h3>
<ul>
<li><strong>Steps</strong>: Candidate applies to employer’s job posting.</li>
<li><strong>Expected Result</strong>: Employer receives email + push notification about new application.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>This appears to be similar to GTM-4.1.3; verify if duplication is intended.</li>
</ul>
</li>
</ul>
<h3>GTM-4.2.3 - Candidate Shortlist / Communication</h3>
<ul>
<li><strong>Steps</strong>: Employer shortlists candidate and sends email from candidate table/detail.</li>
<li><strong>Expected Result</strong>: Candidate receives email; employer sees confirmation.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Currently, there is no defined workflow for candidate notifications. At this stage, employers can only send direct emails.</li>
</ul>
</li>
</ul>
<h3>GTM-4.2.3 - Job Status Changes</h3>
<ul>
<li><strong>Steps</strong>: Admin approves/rejects employer job posting.</li>
<li><strong>Expected Result</strong>: Employer receives email + optional push notification about job status update.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Pending implementation; quick TODO.</li>
</ul>
</li>
</ul>
<hr>
<h2>Story 4.3: Payment / Subscription Notifications</h2>
<h3>GTM-4.3.1 - Successful Payment</h3>
<ul>
<li><strong>Steps</strong>: Complete Stripe / PromptPay payment.</li>
<li><strong>Expected Result</strong>: User receives email + optional push confirming successful payment.</li>
<li><strong>Status:</strong> ☐ Pass  ❌ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Platform does not currently send notifications. Confirm if Stripe handles this automatically.</li>
<li>Tested, no email is received from Striped.</li>
</ul>
</li>
</ul>
<h3>GTM-4.3.2 - Failed Payment</h3>
<ul>
<li><strong>Steps</strong>: Payment fails during next billing cycle (e.g., card declined, Stripe error).</li>
<li><strong>Expected Result</strong>: User receives email + optional push indicating failure; instructions for retry.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Platform does not currently send failure notifications. Confirm if Stripe handles this automatically.</li>
</ul>
</li>
</ul>
<h3>GTM-4.3.3 - Subscription Renewal / Expiry</h3>
<ul>
<li><strong>Steps</strong>: Subscription renewal occurs or is about to expire.</li>
<li><strong>Expected Result</strong>: User receives email + push notification about upcoming renewal or expiry.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ☐ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>: Renewal process in progress:
<ul>
<li>Creates renewal intents 7 days prior to expiry for PromptPay subscriptions</li>
<li>Sends reminder emails at 7, 5, 3, and 1 day(s) before expiry</li>
<li>Manages 7-day grace period with reminders every 2 days</li>
</ul>
</li>
</ul>
<h3>GTM-4.3.4 - Refund Processed</h3>
<ul>
<li><strong>Steps</strong>: Cancel subscription → refund issued.</li>
<li><strong>Expected Result</strong>: User + admin receives email + push confirming refund processed.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ✅ Retest  ✅ Not implemented</li>
<li><strong>Comments</strong>: Refund notifications may be handled at the Stripe level.</li>
</ul>
<hr>
<h2>Story 4.4: Admin Notifications</h2>
<h3>GTM-4.4.1 - New Employer Sign-Up</h3>
<ul>
<li><strong>Steps</strong>: Employer completes registration.</li>
<li><strong>Expected Result</strong>: Admin receives email notification with employer details.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail  ✅ Retest  ✅ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Implementation underway</li>
</ul>
</li>
</ul>
<h3>GTM-4.4.2 - New Job Post Submitted</h3>
<ul>
<li><strong>Steps</strong>: Employer submits a new job posting for approval.</li>
<li><strong>Expected Result</strong>: Admin receives email notification with job details. Admin recipients list to be defined in Job Portal settings</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ✅ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:</li>
</ul>
<h3>GTM-4.4.3 - Refund Notification</h3>
<ul>
<li><strong>Steps</strong>: Refund processed via Stripe.</li>
<li><strong>Expected Result</strong>: Admin receives notification with details.</li>
<li><strong>Status:</strong> ☐ Pass ☐ Fail ✅ Retest ☐ Not implemented</li>
<li><strong>Comments</strong>:
<ul>
<li>Possibly already handled by Stripe; confirmation required.</li>
</ul>
</li>
</ul>
<hr>
<h2>Test Case Summary</h2>

Test Case | Use Case Name | Status | Comments / Issues
-- | -- | -- | --
GTM-1.1.1 | Successful Registration | ❌ Fail | After account creation, registration page refresh with empty fields and users are not redirected to dashboard. Neither was there any indication account was created.
GTM-1.1.2 | Failed Registration | ✅ Pass |  
GTM-1.2.1 | Access Employer Registration Page | ✅ Pass |  
GTM-1.2.2 | Register via Work Email | ✅ Retest | - Accept non-applicable characters (numbers, symbols) on name field- Accept non-applicable characters (numbers, symbols) on organisation field (this could be acceptable)
GTM-1.2.3 | Confirmation Email Received | ✅ Pass |  
GTM-1.2.4 | Reject Non-Work Email | 📝 Not implemented |  
GTM-2.1.1 | Access Questionnaire | ✅ Pass |  
GTM-2.1.2 | Complete Questionnaire | ✅ Pass |  
GTM-2.1.3 | Drop-Off Handling | ❌ Fail | This should be a feature for new sprint
GTM-2.2.1 | Mandatory Fields Validation | ❌ Fail | Able to successfully submit even though the mandatory fields are not completed:- years of experience- resumeAble to submit with error even though the mandatory fields are not completed:- when submitting with Education → Start/End Year fields empty, platform return red error message
GTM-2.2.2 | Field Type Validation | ❌ Fail | - Repeater Questions missing red validator message- Year of Experience red missing validator message- The Learning Goal field is required for submission even though it’s marked as non-mandatory
GTM-2.2.3 | Edge Case Length / Format | ❌ Fail | - Need to check with client what constitute as extremely long text for questionnaire- Most text fields except Numbers and Symbols even though they are not related to the field
GTM-2.2.4 | Invalid Date Range | ❌ Fail | - For education → start/end year could be 100 years apart- For Experience→ end date could be future date.
GTM-2.2.5 | Invalid File Upload | ❌ Fail | - Unable to delete uploaded resume- When uploading replacement resume, user is brought to step 1 without indication if reupload is successfully
GTM-2.3.1 | Application Received | ✅ Pass |  
GTM-2.3.2 | Application Rejected | 📝 Not implemented | - We don’t have the ability to reject candidate yet.- Something to consider next sprint
GTM-2.4.1 | Show Job Matches | ✅ Pass |  
GTM-2.4.2 | View Job Detail | ✅ Pass |  
GTM-2.4.3 | Apply for Job | ✅ Pass |  
GTM-2.5.1 | Submitted → Approved / Published |   | Jax: validation is required on this test case. My understanding is that match scores and job matches will be recalculated whenever new job is published. If so, Alec should be the one validating this test case. Similar to GTM-2.5.2  is it okay for student to no longer able to view jobs that they previously applied to?
GTM-2.5.2 | Published → Draft | ✅ Pass | - is it okay for student to no longer able to view jobs that they previously applied to, after the job goes unpublish/draft?- After i moved the job from Publish → Draft → (Back to) Publish, as a student:— i was able to view the job again— Previous application status was reflected. i.e. Applied was shown when student previously applied for the job
GTM-3.1.1 | Draft Jobs | ✅ Pass |  
GTM-3.1.2 | Submitted Jobs | ✅ Pass |  
GTM-3.1.3 | Rejected Jobs | ✅ Pass | It’s seems strange to allow user to save as draft as that updates the job status from reject to draft
GTM-3.1.4 | Published Jobs | ✅ Pass | Tested: When unpublished, credits is refunded.
GTM-3.1.5 | Create Job Post with No Credits |   | Need dev team help to recreate a scenario with 25 jobs created if possible
GTM-3.2 | View Job Detail Page | ✅ Pass |  
GTM-3.3.1 | Send Email from Candidate Table | ✅ Pass |  
GTM-3.3.2 | Send Email from Candidate Detail Page | ✅ Pass |  
GTM-3.4.1 | Refund Scenario |   |  
GTM-3.4.2 | Failed Payment Retry |   |  
GTM-3.4.3 | PromptPay Non-Recurring Payment |   |  
GTM-3.4.4 | Subscription Upgrade / Downgrade |   |  
GTM-3.4.5 | Subscription Cancellation Mid-Cycle |   |  
GTM-3.5.1 | Free User Access to Pro Feature | ✅ Pass |  
GTM-3.5.2 | Pro User Access | 📝 Not implemented | - Pro/subscribed badges are not implemented yet
GTM-3.6.1 | Mandatory Fields Validation | ❌ Fail | - Ability to submit when not all the mandatory fields are populated- There’s no validation fields that inform user submission is blocked because of missing mandatory field
GTM-3.6.2 | Field Type Validation | 🔁 Retest | - To check with client, most open text field accept numbers and symbol
GTM-3.6.3 | Edge Case Length / Format | 🔁 Retest | - To check with client, most open text field accept numbers and symbol
GTM-3.6.4 | Invalid Date Range | ✅ Pass |  
GTM-4.1.1 | Registration Confirmation | ✅ Pass |  
GTM-4.1.2 | Job Matching Alert | 📝 Not implemented | Platform currently cannot process notifications for all 100,000 users when a single new job is posted.
GTM-4.1.3 | Application Received | 📝 Not implemented |  
GTM-4.1.4 | Employer Updates Job | 📝 Not implemented | - Clarification needed on intended behavior for notifications when an employer updates or closes a job.
GTM-4.2.1 | New Job Post Created | ❌ Fail | No employer notification email received
GTM-4.2.2 | New Candidate Application | 📝 Not implemented | - This appears to be similar to GTM-4.1.3; verify if duplication is intended.
GTM-4.2.3 | Candidate Shortlist / Communication | 📝 Not implemented | - Currently, there is no defined workflow for candidate notifications. At this stage, employers can only send direct emails.
GTM-4.2.3 | Job Status Changes | 📝 Not implemented | - Pending implementation; quick TODO.
GTM-4.3.1 | Successful Payment | 📝 Not implemented | - Platform does not currently send notifications. Confirm if Stripe handles this automatically.
GTM-4.3.2 | Failed Payment | 📝 Not implemented | - Platform does not currently send failure notifications. Confirm if Stripe handles this automatically.
GTM-4.3.3 | Subscription Renewal / Expiry |   | Renewal process in progress:- Creates renewal intents 7 days prior to expiry for PromptPay subscriptions- Sends reminder emails at 7, 5, 3, and 1 day(s) before expiry- Manages 7-day grace period with reminders every 2 days
GTM-4.3.4 | Refund Processed | 🔁 Retest | Refund notifications may be handled at the Stripe level.
GTM-4.4.1 | New Employer Sign-Up | 🔁 Retest | - Implementation underway
GTM-4.4.2 | New Job Post Submitted | 🔁 Retest |  
GTM-4.4.3 | Refund Notification | 🔁 Retest | - Possibly already handled by Stripe; confirmation required.