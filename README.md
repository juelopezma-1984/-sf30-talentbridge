# -sf30-talentbridge
Day 1, Dec 12, 2026
# What I set up: Created two Accounts: Nimbus Software and Orbit Fintech, each with a phone number and a website, 
# Data Storage: Used Data Space	68 KB (1%) 	Used File Space	0 B (0%)
Storage Type	Limit	Used	Percent Used
Data Storage	5.0 MB	68 KB	1%
File Storage	20.0 MB	0 B	0%
Big Object Storage	1,000,000	0	0%
# What I learned: Revisit org name edit and account creation.

## Day 2: Job Openings

**Client need:** TalentBridge's clients send job openings by email, and openings get lost. They need one place for every opening, with its client, required experience and status.

### What I built
- Custom object **Job Opening** (`Job_Opening__c`), record name **Job Title** (Text)
  - Allow Reports, Allow Activities and Allow Search on, with a custom tab
- Fields:
  - **Client** (`Client__c`): Lookup to Account
  - **Status** (`Status__c`): Picklist (Open, On Hold, Closed), default Open
  - **Min Experience** (`Min_Experience__c`): Number(2, 1), in years
- Records:
  - Salesforce Developer: Nimbus Software, Open, 2 years
  - QA Engineer: Orbit Fintech, Open, 1 year
  - Java Lead: Nimbus Software, Closed, 6 years
- List view **Open Jobs**: Status = Open, columns Job Title, Client, Min Experience
- Checked the Job Openings related list on the Nimbus Software account

### Problem and fix
The openings didn't show on the Nimbus Software account at first. Setting the Client lookup on each opening filled in the related list.

### Key learning
Create a custom object when the business needs to track something the standard objects don't cover, like a job opening.

### Bonus
- **Label vs API name:** the label is what users see and can change anytime; the API name (ending in `__c`) is what code, formulas and integrations reference, so it should stay stable.
- **Why Allow Activities?** To be answered on Day 6.

## Day 3: Candidates and Applications

Built a many-to-many model between Candidate and Job Opening using the Application junction object.

- Candidate__c: Email, Phone, Total Experience (Number 2,1)
- Application__c: auto number APP-{0000}, master-detail to Job Opening and Candidate, Stage picklist (default Applied)
- Job Opening: Applicant Count roll-up summary (COUNT of Applications)

Test data: Priya Sharma, Arjun Reddy, and Sneha Rao. QA Engineer shows an Applicant Count of 2.

Key learning: roll-up summaries require master-detail. Job Opening relates to Account by lookup, so Account can't roll up Job Openings.

## Day 4: Rules That Protect the Data

- Experience_Not_Negative (Candidate): Total_Experience__c < 0. Error: "Experience cannot be negative."
- Job_Must_Be_Open (Application): AND(ISNEW(), ISPICKVAL(Job_Opening__r.Status__c, "Closed")). Error: "This job is closed and cannot take new applications."
- Meets Experience (Application, checkbox formula): Candidate__r.Total_Experience__c >= Job_Opening__r.Min_Experience__c

Tests: a negative experience value was blocked, a new application to the closed Java Lead job was blocked, and Priya and Arjun meet the experience minimum while Sneha does not.

## Day 5: Recruiters and Hiring Managers

Client need: hiring managers can view applications for their jobs, but only recruiters can change an application's Stage.

Built:
- Hiring Manager user, Standard User profile
- Stage field on Application__c: visible and read-only for Standard User
- TB Hiring Manager permission set: Read on Job_Opening__c, Candidate__c, Application__c
- TB Recruiter permission set: Read, Create, Edit on all three objects, Edit access on Stage

Tested:
- Logged in as Hiring Manager: Applications open, Stage is read-only
- Assigned TB Recruiter: Stage becomes editable
- Removed TB Recruiter: Stage is read-only again

## Day 6: Interview Reminders with Flow

Client need: when an application reaches Interview, the job's recruiter gets a task to schedule the interview within two days.

Built:
- Record-triggered Flow "Interview Reminder" on Application__c
- Trigger: created or updated, Stage__c equals Interview, only when a record is updated to meet the condition
- Optimized for Actions and Related Records
- Create Records: Task with Subject "Schedule interview", Priority High, Related To {!$Record.Id}
- Assigned To {!$Record.Job_Opening__r.OwnerId}, since Application has no owner of its own
- Due date from a Date formula resource: TODAY() + 2

Tested:
- Moved Priya's application to Interview: High-priority task due in two days appears under Activity (needs Allow Activities from Day 3)
- Saved again without changes: no second task, because the flow only runs when Stage changes into Interview

Bonus:
- Debug on Arjun's application (Stage: Applied): no task, because the record doesn't meet the Stage = Interview condition

## Day 7: Import Day: Your First Apex

Client need: TalentBridge sent three new candidates for the Salesforce Developer job and wants them added today.

Built:
- Anonymous Apex in the Developer Console that builds a list of three Candidate__c records: Rahul (2 years), Anita (4 years), Kiran (-1 years)
- Database.insert(people, false), so valid rows save even when one row fails
- A loop over the Database.SaveResult[] that uses isSuccess() and getErrors() to log each failed row
- A query for the Salesforce Developer Job_Opening__c and an Application__c for every candidate that got an Id

Tested:
- First run with a plain `insert people;` failed with a DmlException on row 2 (Experience cannot be negative, the Day 4 rule) and saved no candidates
- Second run: debug log shows "Kiran Kumar: Experience cannot be negative" and "2 applications created"
- Salesforce Developer Applicant Count reads 3
- Added Kiran by hand with 1 year of experience

Problem and fix: the import stopped on Kiran's -1 experience, and because a plain insert is all or nothing, Rahul and Anita weren't saved either. Switching to Database.insert(people, false) saved the valid rows, reported Kiran's error, and created their applications.

Key learning: a plain insert is all or nothing; Database.insert with allOrNone false gives partial success and says exactly which rows failed and why.

Bonus (incident note for TalentBridge):
- What failed: the candidate import stopped on Kiran's row because his experience was entered as -1.
- Why nothing saved: a plain insert rolls back the whole batch when any row fails.
- What changed: the import now saves valid rows, reports bad ones, and Kiran was added by hand with 1 year.

## Day 8: Duplicate Candidates

**Client need:** Recruiters were adding the same candidate twice, sometimes with the email in capitals, and then calling people twice.

**What I built:**
- Apex class `CandidateDuplicates` (public with sharing)
- `byEmail(List<Candidate__c>)` returns `Map<String, List<Candidate__c>>`, keyed on `Email__c.trim().toLowerCase()`, skipping blank emails
- `duplicateEmails(List<Candidate__c>)` returns a `Set<String>` of emails with more than one candidate

**How I tested it:** Added a "Priya S" candidate using Priya Sharma's email in capitals. Ran `SELECT Id, Name, Email__c FROM Candidate__c` in Execute Anonymous, passed the list to `CandidateDuplicates.duplicateEmails`, and checked that the debug log showed Priya's email once: `{priyasharma@email.com}`. Deleted the test record afterwards, since Day 10 needs unique emails.

**Problem and fix:** No problems this time. The class worked on the first run.

**Key learning:** A Map is the right tool for grouping records by a key. A Set returns each duplicate email once, with no repeats.
