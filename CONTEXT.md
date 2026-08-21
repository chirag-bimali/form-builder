# Form Builder

This context defines the language used to create, publish, complete, and review surveys. It separates people who manage forms from people who respond to them.

## Ownership

**Workspace**:
The ownership boundary containing forms and creator memberships. A single creator may initially be the workspace's only member.
_Avoid_: Account, tenant, organization

**Creator**:
An authenticated workspace member who creates forms and reviews their submissions.
_Avoid_: Admin, user, surveyor, client

## Form Design

**Form**:
A survey definition owned by a workspace and identified by a stable public address. It has a lifecycle independent of any one published version.
_Avoid_: Survey, questionnaire, template

**Question**:
A prompt in a form that defines the expected answer type and validation rules.
_Avoid_: Field, input, control

**Section**:
A named group of related questions within a form.
_Avoid_: Page, step, group

**Form Version**:
An immutable snapshot of a form's questions and configuration used to interpret submissions collected from that version.
_Avoid_: Revision, draft

**Draft**:
The editable working definition of a form that is not yet collecting submissions.
_Avoid_: Form version

## Publication

**Published Form**:
A form with a published version that is available to respondents and accepts submissions.
_Avoid_: Live survey, active draft

**Closed Form**:
A previously published form that no longer accepts submissions but remains available to creators for historical review.
_Avoid_: Paused form, disabled form

**Archived Form**:
A form removed from normal creator workflows while its versions and submissions are retained.
_Avoid_: Deleted form

**Public Link**:
The stable address through which respondents access a published form.
_Avoid_: Share link, form URL

## Responses

**Respondent**:
A person who opens and completes a published form without requiring a creator account.
_Avoid_: Client, user, surveyor, customer

**Answer**:
A respondent-provided value associated with one question in a specific form version.
_Avoid_: Response, field value

**Submission**:
The complete set of answers accepted from one respondent for a specific form version at a recorded time.
_Avoid_: Response, result, entry
