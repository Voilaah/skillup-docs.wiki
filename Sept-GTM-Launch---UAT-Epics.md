# Epic 1: User Registration & Profile Creation

**Objective:**

Enable both students and employers to create accounts, authenticate securely, and establish their profiles to access the platform’s features.

**Key User Journeys:**

- **Student Onboarding Journey**  
  As a student, I want to create an account and log in so that I can access the platform and manage my profile.

- **Employer Onboarding Journey**  
  As an employer, I want to view the marketing page, create an account, and log in so that I can access employer-specific features.

**Key Journey Report:**

| Journey | Status | Coverage Summary |
| --- | --- | --- |
| Student Onboarding Journey | ✅ Verified | Registration and login complete |
| Employer Onboarding Journey | 💻 In Progress | Registration complete,<br>❌ marketing page pending |

---

# Epic 2: Student Flow

**Objective:**

Provide students with the ability to complete their skill assessments, view job matches, and apply for opportunities that fit their profiles.

**Key User Journeys:**

- **Assessment & Matching Journey**  
  As a student user, I want to complete my questionnaire so that the system can generate accurate job matches for me.

- **Job Application Journey**  
  As a paid student user, I want to see all my job matches and apply for relevant jobs so that I can pursue opportunities.

**Key Journey Report:**

| Journey | Status | Coverage Summary |
| --- | --- | --- |
| Assessment & Matching Journey | ✅ Verified | Questionnaire and Job Matching AI complete |
| Job Application Journey | 💻 In Progress | Matched job list complete<br>View job detail complete<br>❌ Blank Slate for My Jobs Page |

---

# Epic 3: Student Upgrade Flow

**Objective:**

Allow students to seamlessly upgrade from free to paid accounts, unlocking premium features such as full job matches and application access.

**Key User Journeys:**

- **Upgrade Awareness Journey**  
  As a student user, I want to see prompts to upgrade my account so that I am aware of premium features.

- **Upgrade Transaction Journey**  
  As a student user, I want to make payment and upgrade my account so that I can unlock all available features.

**Key Journey Report:**

| Journey | Status | Coverage Summary |
| --- | --- | --- |
| Subscription Payment | 💻 In Progress | Ability to checkout and pay<br>❌ Subscription page incomplete (missing gradient & FAQ section)<br>❌ Choose payment method page behavior is incorrect<br>👇 After payment, subscribed plan is not updated (still set at free)<br>❗ PromptPay unable to handle subscription type payment |
| Upgrade Prompt | Not started | - |

---

# Epic 4: Employer Flow

**Objective:**

Enable employers to manage job postings, access candidate applications, and upgrade accounts to unlock additional hiring features.

**Key User Journeys:**

- **Job Posting Journey**  
  As an employer, I want to create a job post so that I can attract suitable candidates.

- **Employer Upgrade Journey**  
  As an employer, I want to make payment and upgrade my account so that I can access premium hiring tools.

- **Candidate Management Journey**  
  As an employer, I want to view and manage candidate applications so that I can shortlist and invite candidates effectively.

**Key Journey Report:**

| Journey | Status | Coverage Summary |
| --- | --- | --- |
| Subscription Management | 💻 In Progress | 👇 After payment, subscribed plan is not updated (still set at free)<br>❌ Additional credits not rewarded<br> ❌ Choose payment method page is missing<br>❗ Only Thai currency transactions supported (Stripe business limitation) |
| Candidate Management | Not started | Ability to view candidates on organisation and job detail level complete<br>❗ Matching score will not be displayed on candidate list for launch |
| Post a Job | ✅ Verified | Ability to create a job post completed<br>Credits deducted after a job post is published completed |
| Job Post Management | ✅ Verified | Associated job post status (Draft, Submitted, Published, Rejected) and actions completed |
| Preview Job Detail | ✅ Verified | Ability to view job preview |
| Manage Profile | ✅ Verified | Ability to manage profile settings |