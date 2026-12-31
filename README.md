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

## Day 9: Questions the Client Asks

**Client need:** TalentBridge wants a Monday report that answers three questions: which open jobs have no applicants, how many applications sit at each stage, and who is interviewing, for which client.

**What I built:**
- Filter query: open Job_Opening__c records where Applicant_Count__c = 0, with Client__r.Name
- Child-to-parent query: Application__c in the Interview stage with Candidate__r.Name, Job_Opening__r.Name and Job_Opening__r.Client__r.Name
- Parent-to-child subquery: each Job_Opening__c with its Applications__r (Name, Stage__c, Candidate__r.Name)
- Apex AggregateResult loop: COUNT(Id) grouped by Stage__c, printed to the debug log
- Bonus: candidates with Total_Experience__c >= :minYears using a bind variable

**How I tested it:**
- Open jobs with no applicants: 0 rows, because every open job has applicants (Salesforce Developer and QA Engineer)
- Interview stage: 1 row, APP-0001, Priya Sharma, Salesforce Developer
- Jobs with applications: 3 rows; Java Lead has none, since it's closed
- Ran the count-by-stage loop in Execute Anonymous and read the counts in the debug log

**Problem and fix:** Two hiccups. My count-by-stage loop failed in the Query Editor with "The query has to start with 'FIND' or 'SELECT'", because Apex code has to run in Execute Anonymous, so I moved it there. And the Query Editor showed the client name two levels up as [object Object]; printing Job_Opening__r.Client__r.Name with System.debug showed the real name.

**Key learning:** Relationships go both ways in SOQL. Use dot notation with __r to reach a parent, and a subquery on the child relationship name to pull children. Bind variables keep user input out of the query string, which makes them safer than building the query by hand.

## Day 10: The Client Sends the Sheet Again

**Client need:** TalentBridge gets candidate lists from job fairs. Some people are new and some already exist with old details. Insert alone creates duplicates, and update alone skips new people.

**What I built:**
- Candidate Email set as an External ID (one record per email)
- Apex upsert of the sheet with `Database.upsert(sheet, Candidate__c.Email__c, false)`, reading each `Database.UpsertResult` to log "created" or "updated"
- Bulk update: all Applied applications for QA Engineer moved to Screening (one query, one loop, one update)
- Delete and undelete: removed Meena, checked the Recycle Bin, then restored her in Apex with a query ending in `ALL ROWS`

**How I tested it:**
- Debug log: "Rahul Verma -> updated" (experience now 2.5) and "Meena Iyer -> created"
- Debug log: "2 applications moved to Screening"
- Meena Iyer showed in My Recycle Bin after the delete, and the debug log showed "Meena Iyer restored" after the undelete

**Problem and fix:** In the bonus I recreated Priya S with Priya Sharma's email and upserted Priya. It failed with "Email: more than one record found for external id field", because an upsert needs each external ID to match at most one record. Deleting Priya S fixed it, so every email points to one candidate again.

**Key learning:** Upsert matches on an external ID and inserts or updates in one call, which keeps repeat imports free of duplicates. A normal query skips deleted records, so undelete needs ALL ROWS.

## Day 11: Hitting the Limits

**Client need:** TalentBridge is growing and 150 candidates can arrive at once. The code has to handle bulk loads without breaking Salesforce governor limits.

**What I built:**
- A load script that creates a "Bulk Test Job" for Orbit Fintech, 150 "Load Test" candidates and 150 applications, with one insert per object
- A deliberately bad report that queries Candidate__c inside the Application__c loop
- A bulk-safe version using one query with Candidate__r.Total_Experience__c
- A debug line comparing Limits.getQueries() with Limits.getLimitQueries()
- Bonus: a Set of candidate Ids, one query into a Map<Id, Candidate__c>, and a lookup per application

**How I tested it:**
- Load script: 1 SOQL query, 3 DML statements, 301 DML rows
- Bad version: "System.LimitException: Too many SOQL queries: 101"
- Relationship-query fix: "Queries used: 1 of 100"
- Set and Map bonus: "Queries used: 2 of 100" (one for applications, one for candidates, however many rows)

**Problem and fix:** The previous developer's report ran a Candidate query inside the Application loop, so 150 applications meant one query each, and it stopped with "System.LimitException: Too many SOQL queries: 101". I replaced the loop query with one relationship query on Candidate__r.Total_Experience__c, which brought it down to 1 query.

**Key learning:** Code that works for 3 records can fail for 150. Keep queries and DML out of loops and use relationship queries or a Set plus Map to fetch related data once. The Map version fits when the related records are needed in several places or don't come through the records being looped over.

## Day 12: Your First Trigger

**Client need:** A candidate must not apply twice for the same job, and a job should close automatically once someone is hired. Validation rules can't check other records, so this needs an Apex trigger.

**What I built:**
- `ApplicationTrigger` on `Application__c` (before insert, after update). It holds no logic and only calls the handler.
- `ApplicationTriggerHandler.blockDuplicates`: collects candidate IDs, queries their existing applications, builds `Candidate__c|Job_Opening__c` keys, and calls `addError` on any match. New keys are added as they're checked, so duplicates inside the same batch are caught too.
- `ApplicationTriggerHandler.closeFilledJobs`: finds applications whose `Stage__c` changed to Hired (compared with `Trigger.oldMap`), sets `Status__c = 'Closed'` on those job openings, and runs one update.

**How I tested it:**
- Created a second QA Engineer application for Arjun: blocked with "This candidate has already applied for this job."
- Moved Priya's Salesforce Developer application to Hired: a query on Job_Opening__c showed Salesforce Developer with Status__c = Closed.

**Problem and fix:** No problems this time. The trigger and handler worked on the first run.

**Bonus answers:**
- Why does the trigger hold no logic? It only routes events to the handler, which keeps it thin, organized and reusable.
- Why compare with oldMap? So the job closes only when the stage changes to Hired, not on every later save of a Hired record.

**Key learning:** One trigger per object, logic in a handler, bulk-safe. Use Trigger.oldMap to detect real field changes.

## Day 13: Prove It Works: Test Classes

**Client need:** Salesforce won't deploy Apex to production without tests and at least 75% code coverage, and the client wants proof that the Day 12 trigger rules hold.

**What I built:**
- `ApplicationTriggerTest` (`@IsTest`, private) with a `@TestSetup` method `makeData()` that creates a test client, an open job (Min_Experience__c = 1), a candidate and one application
- `blocksASecondApplicationForTheSameJob()`: inserts a second application with `Database.insert(again, false)` and asserts it fails with "already applied"
- `hiringClosesTheJob()`: queries the setup application, updates a new `Application__c` with only its Id and `Stage__c = 'Hired'` inside `Test.startTest()`/`Test.stopTest()`, and asserts the job's `Status__c` is Closed
- `handles200ApplicationsAtOnce()`: inserts 200 candidates and 200 applications and asserts 201 applications exist

**How I tested it:** Test > New Run > ApplicationTriggerTest. All three methods passed (0 failures out of 3). Code coverage: ApplicationTrigger 100% (4/4), ApplicationTriggerHandler 95% (23/24).

**Problem and fix:** Three hiccups. My first save of the test class failed with "Missing '<EOF>' at '@'", because a misplaced brace closed the class before the test methods; fixing the braces solved it. Then hiringClosesTheJob hit the expected "fields being inaccessible on Application__c" error. My first fix queried an application by Priya's name, which my @TestSetup data never creates, so it failed with "List has no rows for assignment to SObject". Querying the setup's application with LIMIT 1 and updating a new Application__c with only its Id and Stage__c made the test pass.

**Key learning:** Write one test per rule plus a 200-record bulk test, and use Assert for results. Test data exists only during the test and is rolled back afterward.

## Day 14: Break-Fix Lab: The Bulk Hire

**Client need:** A teammate simplified closeFilledJobs. It worked for one hire, but marking all 150 load-test applications as Hired at once failed. Reproduce it, find the cause, fix it and add a test so it can't come back.

**What I did:**
- Replaced closeFilledJobs with the teammate's version (a SOQL query and `update job` inside the loop)
- Ran the bulk update on the 150 `Load Test` applications in Anonymous Apex: `System.LimitException: Too many SOQL queries: 101`
- Ran the Day 13 tests against the buggy code: 3 of 3 passed, because each one hires a single application
- Found the two problems: a SOQL query inside the loop and a DML update inside the loop
- Restored the Day 12 bulkified version (job Ids in a Set, one update)
- Added `hiring150AtOnceClosesTheJob()`: 150 applications on one job, all set to Hired in one update between `Test.startTest()` and `Test.stopTest()` using fresh `new Application__c(Id, Stage__c = 'Hired')` records, then asserts the job's `Status__c` is Closed

**How I tested it:** Test > New Run > ApplicationTriggerTest: all 4 tests pass, 95% coverage on ApplicationTriggerHandler. Reran the 150-record bulk update with the fix: it succeeded with 1 of 100 SOQL queries, 2 of 150 DML statements and 151 DML rows.

**Problem and fix:** Three hiccups. Hiring all 150 load-test applications with the teammate's code failed with "System.LimitException: Too many SOQL queries: 101", because closeFilledJobs ran a query and an update for every hired application. Restoring the bulkified version first failed to save with "Missing '<EOF>' at '}'", because a spare closing brace was left behind; removing it fixed the save. Then my new 150-record test failed because it updated the applications it had just inserted; updating fresh `new Application__c(Id, Stage__c = 'Hired')` records made it pass.

**Incident note (bonus):**
- What failed: hiring 150 applications at once stopped with "Too many SOQL queries: 101".
- Root cause: closeFilledJobs ran a SOQL query and an update inside the loop, one per hired application.
- Prevention: hiring150AtOnceClosesTheJob hires 150 applications in one update, so any query or DML back in the loop fails the test before deploy.

**Key learning:** A test suite that only hires one record can't catch a bulk bug. Keep SOQL and DML out of loops and test with 150+ records.

## Day 15: Each Client Sees Only Its Own Jobs

**Client need:** Nimbus Software and Orbit Fintech compete for the same candidates, so each client's hiring manager must see only their own company's jobs.

**What I built:**
- Job Opening org-wide default set to Private (Applications inherit access from their job)
- Apex sharing reason "Hiring Manager" (`Hiring_Manager`) on Job Opening
- Hiring Manager (`Hiring_Manager__c`) lookup to User on Account; Nimbus set to the Day 5 user, Orbit left empty
- `JobSharing` class (`with sharing`): collects client Ids, looks up each client's hiring manager, builds Read shares with the Hiring Manager row cause, and inserts them with `Database.insert(shares, false)`

**How I tested it:** Ran `JobSharing.shareWithHiringManagers` over all Job Openings in Execute Anonymous (2 SOQL queries, 1 DML, 2 share rows), then logged in as the Nimbus hiring manager and saw only Nimbus jobs (Java Lead, Salesforce Developer).

**Problem and fix:** Apex Sharing Reasons didn't appear in Lightning's Object Manager, even with Job Opening set to Private. I switched to Salesforce Classic, created the Hiring_Manager reason under the object's Apex Sharing Reasons list, and switched back.

**Bonus:** Reran the class "without sharing": as an admin nothing changed, because an admin already sees every record. "with sharing" limits code to what the running user can see, so it fits anything a user triggers; "without sharing" fits system jobs that must reach all data. Put "with sharing" back afterwards.

**Key learning:** Shares made with an Apex sharing reason survive owner changes; manual shares don't. The share object only exists once the object is Private.

## Day 16: When Things Go Wrong

**Client need:** When something failed, users saw a red technical error and called the team. The client wants a clear message for users and a record of what happened for developers.

**What I built:**
- Error Log object (`Error_Log__c`), auto number LOG-{00000}, with Source, Severity (ERROR, WARN, INFO) and Message
- `ApplicationException`, a custom exception for invalid input
- `Logger` (`without sharing`), which saves the exception type, message and stack trace
- `StageService` (`with sharing`): `moveAll(applicationIds, stage)` checks the stage against an allowed set, updates Applications, and on `DmlException` logs the error and returns 0

**How I tested it:**
- Called `moveAll` with "Interviewing": `ApplicationException` caught, message printed, nothing saved
- Deleted a Load Test application and called `moveAll` with its Id: returned 0 and LOG-00001 appeared with Source StageService.moveAll, Severity ERROR and the stack trace

**Problem and fix:** Updating an application I had just deleted threw a DmlException (ENTITY_IS_DELETED). StageService caught it, saved it to Error Log through Logger, and returned 0, so no red error reached the user and LOG-00001 kept the full stack trace.

**Bonus:**
- Logger is without sharing so a log always saves, whatever the running user can see.
- The log survives because the exception is caught and the transaction ends normally; rethrowing it would roll back everything, the log included.

**Key learning:** Catch only what you can handle, log details for developers, show users a clear message, and never swallow errors silently.

## Day 17: Settings the Client Can Change

**Client need:** The client wants to cap how many active applications one candidate can have, but isn't sure if the limit should be 1, 2 or 3, and expects to change it. Keeping it in code would need a developer for every change, so it lives in Custom Metadata.

**What I built:**
- Recruiting Setting custom metadata type (`Recruiting_Setting__mdt`) with Max Active Applications and Stale After Days, and a Default record (1 and 14)
- `RecruitingSettings` class: reads the Default record once, caches it, and falls back to safe defaults (3 and 14) if the record is missing
- `limitActiveApplications` in `ApplicationTriggerHandler`: counts each candidate's applications not in Hired or Rejected and blocks new ones over the limit, called in the trigger's before-insert block after `blockDuplicates`

**How I tested it:**
- Arjun Reddy, already active on QA Engineer, was blocked from a new application with "This candidate already has 2 active applications (limit 1)."
- Raised the Default record's limit and applied again: allowed, with no code change
- All 4 ApplicationTriggerTest tests pass; trigger 100%, handler 92%

**Problem and fix:**
- An application I created before saving the trigger change slipped past the limit; I retested with a new application, which was blocked as expected.
- The new limit of 1 broke my Day 14 duplicate test, because its second application now hit the limit too. I fixed it by setting `RecruitingSettings.cached` to a high limit inside that test, which is what `@TestVisible` is for.

**Bonus:** A constant needs a developer and a deployment for every change. Custom Setting values are data, so they don't travel with a deployment. Custom metadata records are metadata, so the Default record deploys from a test org to production with the code, and admins can still change it there without touching Apex.

**Key learning:** Put numbers the business may change in custom metadata, and give the code a safe fallback.

## Day 18: Work in the Background

**Client need:** Recruiters want to call the most complete candidate profiles first. Scoring can take time, so it should run in the background instead of while the recruiter waits.

**What I built:**
- `Profile_Score__c` number field on `Candidate__c`
- `CandidateScoringJob`, a Queueable class that scores email, phone, total experience and at least one application at 25 points each
- After-insert logic in `CandidateTrigger` that enqueues the job with the new record Ids
- `CandidateScoringJobTest` (passes; CandidateScoringJob and CandidateTrigger at 100% coverage)

**How I tested it:** Enqueued the job from Execute Anonymous, watched it move from Queued to Completed in Setup > Apex Jobs, checked the scores, then created a candidate and saw the score appear a few seconds later. The test runs the job between `Test.startTest()` and `Test.stopTest()` so it finishes before the assert.

**Problem and fix:** I expected my new candidate to score 50 for email and phone, but he scored 75. Instead of assuming a bug, I traced it: I had also filled in Total Experience, which adds 25 points. The job was doing exactly what I wrote, and my expectation was what needed fixing.

**Key learning:** Queueable jobs keep slow work off the user's save. The trigger stays after insert only, because the job's own update would otherwise queue the job again in a loop.

## Day 19: Batch and Scheduled Apex

**Client need:** Recruiters want applications that have gone quiet flagged automatically every night, without anyone running a report.

**What I built:**
- `Is_Stale__c` checkbox on `Application__c`
- `StaleApplicationBatch`, a class that implements both `Database.Batchable` and `Schedulable`. `start()` reads Stale After Days from the Day 17 Recruiting Setting and queries active applications (not Hired or Rejected) not modified since the cutoff; `execute()` flags them in chunks of 200; `finish()` logs completion
- A nightly schedule, "Nightly stale application check", with cron `0 0 2 * * ?`

**How I tested it:** Set Stale After Days to 0, ran `Database.executeBatch(new StaleApplicationBatch(), 200)` from Execute Anonymous, confirmed the batch completed in Apex Jobs and active applications were flagged, then set Stale After Days back to 14 and scheduled the job with `System.schedule`. Scheduled Jobs shows the next run at 2:00 AM.

**Problem and fix:** Scheduled Jobs showed the first run on Dec 31 at 2:00 AM while it was still Dec 29 evening for me. A cron expression runs in the time zone of the user who schedules it, and my Salesforce user is set to India time, as the challenge asked, so the job runs at 2 AM India time. In a real org, set the scheduling user's time zone to the client's before calling `System.schedule`, then check Next Scheduled Run.

**Bonus:** `0 0 2 * * ?` = second 0, minute 0, hour 2, every day of the month, every month, no specific weekday. Every weekday at 7 AM is `0 0 7 ? * MON-FRI`.

**Key learning:** Batch Apex processes large data in chunks, and a scheduled job always runs on someone's clock, so check whose.

## Day 20: Talking to Other Systems

**Client need:** Candidates give an Indian PIN code but often mistype their city. The client wants city and state looked up from the public India Post PIN code service instead.

**What I built:**
- `PIN_Code__c`, `City__c` and `State__c` fields on `Candidate__c`
- Remote Site Setting `PostalPinCode` for https://api.postalpincode.in
- `PinCodeService`: an HTTP GET to the PIN code service, parsed with `JSON.deserializeUntyped`, returning District as the city and State; throws `PinCodeException` for a non-200 reply or no PostOffice
- `PinCodeServiceTest` with an `HttpCalloutMock` that takes its reply body as a parameter, with tests `returnsCityAndState` and `unknownPinThrows` (bonus)

**How I tested it:**
- Looked up 500081 in Execute Anonymous: Hyderabad, Telangana
- Saved it on candidate Arjun Reddy with PIN 500081, making the callout before the update, since Salesforce refuses a callout after unsaved changes
- Both tests pass; PinCodeService coverage 94% (17/18)

**Problem and fix:** The first test passed, but PinCodeService was only at 88% coverage; the missing lines were the unknown-PIN error path. I made the mock take its reply as a parameter, added a test where the service returns no post office and asserted `PinCodeException`, and coverage went to 94%.

**Bonus:** Named Credentials keep the password or API key in Setup instead of in code, so admins can change it without a deploy; Remote Site Settings only allow the address.

**Key learning:** Test the failure paths, not only the happy one; a mock makes both easy.
