# Virtualbadge.io for ILIAS: Guide for tutors

Issue certificates and badges from Virtualbadge.io in an ILIAS course. Installation and configuration: [Administration](Administration).

## Overview

```mermaid
flowchart LR
    A[Template in<br/>Virtualbadge.io] --> B[Object in the course<br/>map fields]
    B --> C{Condition<br/>met?}
    C -- yes --> D[Certificate<br/>issued]
    D --> E[Link in ILIAS<br/>and by email]
    D --> F[Status list<br/>for tutors]
```

The template with layout and fields is designed in Virtualbadge.io. In ILIAS you decide when a certificate is issued and where the values for the fields come from.

## Adding the object

1. In the course: **Add New Item** > **Virtualbadge.io**.
2. Enter a title, for example "Certificate Quality Management", and create the object.
3. In **Settings** under **Certificate or badge**:
   - **Template**: the list shows the active templates of the organisation. If a template was just created or changed in Virtualbadge.io, click **Reload templates**.
   - **Issue on**: see [When a certificate is issued](#when-a-certificate-is-issued).
   - **Email from Virtualbadge.io** (default: on): Virtualbadge.io sends learners an email with the link. When it is off, learners see the link only in ILIAS. Text and sender of the email are set by the organisation in Virtualbadge.io.
   - **Learning progress: completed when issued**: the object counts as completed once the certificate is issued.
4. Save. The template fields appear below; map them (next section) and save again.

Only course members receive certificates, not tutors or administrators of the course.

## Mapping fields

For each text field of the template, **Value from** shows where the value comes from. The plugin preselects a source from the field name, for example "City" or "Course".

| Group | Sources | Value |
|---|---|---|
| Same for all | Fixed text | the same for everyone; placeholders such as `{firstname}`, `{course}`, `{completiondate}` or `{coursefield:ID}` are possible (list below the text field) |
| Participant | First name, last name, full name (with academic title), academic title, email, login, matriculation number, institution, department, city, country, custom user fields allowed for certificates | per person from the profile |
| Course | Course title, course description, category, course start, course end | from the course settings |
| Course metadata | every custom metadata field of the course, shown as "record – field" | from the course's *Metadata* tab |
| Completion | Completion date, test result (%), test result (points), maximum points of the test | from the learning progress or the test |

The plugin always sends the full name and email of the person as recipient, they need no mapping. Values are read when the certificate is sent, so **Issue again** uses the current values.

**Important:** if a mapped value is empty, for example a learner has no city or the course has no end date, nothing is issued. The status list shows "Error" with the template field and the source. Fill in the value, then **Retry issuing**. Only map sources that every learner and the course have. Fixed text is not checked.

### Course metadata

To print course data on the certificate, for example continuing education points, a course number or the venue:

1. An administrator creates a custom metadata record for courses (see [Administration](Administration#fields-for-templates)).
2. In the course, fill in the fields on the *Metadata* tab.
3. In the object settings, choose the field under "Course metadata", or use the placeholder `{coursefield:ID}` in fixed text; the placeholders of the course are listed above the field mapping.

If a mapped metadata field is no longer available in the course, for example after the record was deactivated or the course was copied, a warning names the affected template fields. Choose another source.

## When a certificate is issued

| Issue on | Behaviour |
|---|---|
| Course completion | as soon as the learning progress of the course is "completed" |
| Course completion, after release by a tutor | the status list shows "Condition met on …"; the certificate is only issued after **Release** or **Release all …**. The certificate carries the completion date |
| Completion of an object | as soon as a chosen object of the course is completed, for example the final test. For tests optionally **Minimum result (%)**: issued as soon as the test result reaches it, even if the test is not passed. This allows one badge per test |
| Manual release by a tutor | only when you click **Release** in the status list, without condition, for example for classroom events. The date of the release is used |

If the object is part of the course's learning progress (mode "collection") with "completed when issued" and the trigger is course completion, the certificate is issued as soon as all other objects are completed.

If the object is added to a running course, the status list shows how many participants already meet the condition. **Issue to … participants** gives them their certificate afterwards.

## What learners see

After the issue the object shows:

- **Open certificate** (or **Open badge**): page of the certificate in Virtualbadge.io with download and sharing
- **Validation page**: public page where others can check that the certificate is genuine

Before that it shows which condition is missing, or that the certificate is being created.

## Status list

The object shows tutors all participants with their status:

| Status | Meaning |
|---|---|
| Not issued | condition not met yet |
| Queued | will be sent within a minute |
| Being created | created in Virtualbadge.io, the document is being generated. Usually changes to "Issued" within a minute |
| Issued | done |
| Retrying | Virtualbadge.io was briefly not reachable or the hourly limit is reached; ILIAS tries again automatically |
| Error | not issued, the reason is in "Latest error" |
| Revoked | revoked or replaced in Virtualbadge.io |
| Deleted in Virtualbadge.io | deleted in the Virtualbadge.io admin panel, the link no longer works |

ILIAS checks issued certificates against Virtualbadge.io once a day. If a certificate is replaced in the admin panel, ILIAS takes over the new one automatically.

### Actions

| Action | When | Effect |
|---|---|---|
| Release | manual release, or condition met with "after release" | issues the certificate; also for several selected participants |
| Release all … | "after release", several participants have completed | issues to everyone who has completed the course |
| Retry issuing | Error, Deleted in Virtualbadge.io | new attempt, for example after a missing value has been filled in. Uses one credit if a new certificate is created |
| Send email again | Issued | Virtualbadge.io sends the email once more to the original address. No new certificate, no credit, at most 10 times |
| Issue again | Issued | corrects the certificate with the current data from ILIAS: a new version replaces it, the old link becomes invalid. No credit |

```mermaid
flowchart LR
    A[Certificate A<br/>valid] -- Issue again --> B[Certificate B<br/>valid, replaces A]
    A -. becomes .-> C[Certificate A<br/>invalid]
```

Typical cases:

- **Email not received**: Send email again. Ask the person to check the spam folder first.
- **Name or course data wrong**: correct it in ILIAS (profile, course settings, mapping in the object), then Issue again.
- **New email address**: change the address in the profile, then Issue again. Send email again always uses the old address.

Issue again needs changed data. If name, email and all field values are unchanged, Virtualbadge.io refuses to replace the certificate. The current certificate stays valid and the status list shows "Not issued again: the data has not changed …"; no credit is used.

### Why was no certificate issued?

| What you see | What to do |
|---|---|
| Learner not in the list, or no "Condition met" | only course members are listed; check the learning progress of the course or of the chosen object |
| Error "Field "…": … is empty for this user" | fill in the profile field, or map another source; then Retry issuing |
| Error "… is empty in this course" | fill in the course setting or metadata; then Retry issuing |
| Error "The template … has fields that are not mapped" | map the new fields in the settings (see below); then Retry issuing |
| Error "Virtualbadge.io could not create the certificate" | ask the Virtualbadge.io administrator to check the template and the credits; then Retry issuing |
| Retrying "Hourly limit … reached" | nothing; the certificate is sent automatically within the next hour |
| Test result below the minimum | issued automatically after a better attempt |

Learners without an email address or without read permission on the object receive nothing; the ILIAS administrator finds them in the ILIAS log.

## Example: mandatory training with badge and certificate

Course "Data protection training 2026" with a content page and a test (passed from 80 %). Learning progress of the course: content page and test completed.

| | Badge | Certificate |
|---|---|---|
| Template in Virtualbadge.io | fields `Course`, `Result` | fields `Staff number`, `Date`, `Course`, `Teaching units`, `Trainer` |
| Sources in ILIAS | course title, test result (%) | custom user field, completion date, course title, two course metadata fields |
| Issue on | completion of the object "test", minimum result 80 % | course completion, after release by a tutor |
| Result | right after the test, for example "Result: 90 %" | after **Release**, with the date of course completion |

## Warning "The template has fields that are not mapped"

If fields were added to the template in Virtualbadge.io, the object stops issuing until the new fields are mapped. Open **Settings**, click **Reload templates**, map the fields and save. Then send the affected certificates again with **Retry issuing**.
