# Form Builder Product Brief

## Purpose

Build a survey-focused form builder for a client who manages many forms. A creator builds and publishes a form, shares its public link, and anonymous respondents complete it. The public form renderer must later be reusable inside another application through embedding.

The first release is a focused product, not a general workflow, payment, or enterprise compliance platform.

## Users

### Creator

An authenticated creator works inside a workspace. In the first release, all creators may have the same effective permissions even though ownership is modeled through workspace membership.

A creator can:

- Create and manage multiple forms.
- Organize questions into named sections.
- preview a draft before publication.
- Publish, close, and archive forms.
- Create a new version when changing a published form.
- Share a stable public link.
- View submissions in a table and inspect one submission in detail.
- Export submissions as CSV.

### Respondent

A respondent does not need an account. They can open a published form, answer its questions, submit it, and see a configurable thank-you message.

## Core Workflow

1. A creator signs in and enters a workspace.
2. The creator creates a form with a title, description, questions, sections, public slug, and thank-you message.
3. The creator previews and publishes the draft.
4. Publication creates an immutable form version and makes the stable public link accept submissions.
5. A respondent opens the link, completes the form, and submits answers against the published version.
6. The creator views, inspects, or exports collected submissions.
7. Editing a published form produces a new draft. Publishing that draft creates a new version without changing the meaning of earlier submissions.
8. The creator can close the form to stop collection or archive it to remove it from normal workflows while retaining history.

## MVP Scope

### Form Builder

- Form title and description.
- Stable, creator-selected or generated public slug.
- Ordered, named sections.
- Ordered questions.
- Required and optional questions.
- Question-specific validation.
- Draft preview.
- Configurable thank-you message.

### Question Types

- Short text.
- Long text.
- Number.
- Date.
- Single choice.
- Multiple choice.
- Yes/no.

Email addresses, phone numbers, and URLs can initially use short-text questions with validation rules rather than separate domain-level question types.

### Lifecycle

- Draft: editable and not publicly collecting submissions.
- Published: has a current immutable version and accepts submissions.
- Closed: retains history but rejects new submissions.
- Archived: retained but omitted from normal creator workflows.

### Submission Management

- Anonymous submission without respondent authentication.
- Submission timestamp and form-version association.
- Tabular submission list.
- Individual submission detail.
- CSV export.
- Configurable thank-you message after successful submission.

### Access

- Creator authentication begins with email and password.
- The creator identity must not depend on one authentication mechanism so an external identity provider can be introduced later.
- Public forms require no respondent account.
- Workspace membership is represented from the start, but the MVP does not require a custom permission matrix.

## Data Policy

The form model should technically support customer-defined questions and answer values. The product will not intentionally block particular subject matter in the initial build.

This flexibility is not a compliance guarantee. Support for regulated health data, payment-card data, government identifiers, passwords, or other highly sensitive information requires explicit security, legal, retention, audit, residency, and operational decisions before production use. The product must not claim such compliance merely because it can store the values.

## Architecture Direction

The preferred backend is ASP.NET Core using Clean Architecture principles. The preferred frontend is React with Feature-Sliced Design, Tailwind CSS, TanStack Router, and TanStack Query. These are preferences rather than immovable constraints; concrete project boundaries should follow the domain and keep the implementation proportionate to the product.

The initial system should be a modular monolith with a stateless HTTP API and a relational database. It should be suitable for hundreds of creators and tens of thousands of submissions without introducing distributed-system infrastructure prematurely.

The public form renderer should be isolated from the authenticated creator interface at the application boundary. The first release ships public-link access. An iframe embed follows by reusing the same renderer; a JavaScript embed SDK is deferred until host-page integration requirements are known.

## Suggested Backend Boundaries

- Domain: workspaces, forms, questions, versions, lifecycle rules, and submissions.
- Application: use cases such as creating forms, publishing drafts, accepting submissions, querying results, and exporting CSV.
- Infrastructure: persistence, authentication adapters, file generation, and external services.
- API: authenticated creator endpoints and rate-limited public form/submission endpoints.

Clean Architecture here means dependencies point toward domain rules. It does not require a separate project or abstraction for every class.

## Suggested Frontend Boundaries

- App: providers, routing, global configuration, and application bootstrap.
- Pages: form list, builder, preview, submissions, and public form routes.
- Widgets: builder canvas, question palette, form settings, submission table, and public renderer.
- Features: create question, reorder question, publish form, close form, submit answers, and export submissions.
- Entities: workspace, form, question, form version, and submission.
- Shared: API client, UI primitives, validation utilities, and cross-cutting configuration.

FSD layers should be introduced only when they hold real code. Empty placeholder folders and pass-through modules are outside the architecture goal.

## Deferred Work

- JavaScript embed SDK and cross-origin host communication.
- Conditional show/hide logic and branching.
- Multi-page forms and partial progress persistence.
- File uploads, signatures, matrices, and specialized address controls.
- Redirect after submission.
- Duplicate-submission prevention.
- Response limits and publication scheduling.
- Branding and advanced themes.
- Notifications and external integrations.
- Invitations, multiple permission levels, and custom roles.
- External identity providers and host-application single sign-on.
- Billing, plans, quotas, and monetization.
- Formal compliance certification or regulated-data guarantees.

## Quality Requirements

- Earlier submissions must remain interpretable after a form is changed.
- Closed or archived forms must not accept submissions.
- Public submission endpoints require validation, request-size limits, rate limiting, and abuse protection.
- Creator-only form definitions and submissions must be isolated by workspace.
- The public renderer must work on mobile and desktop and remain usable when embedded.
- Accessibility must cover keyboard navigation, labels, focus management, validation feedback, and semantic controls.
- CSV export must preserve stable question identifiers and clearly identify the form version represented by each submission.

## Open Decisions

These details were not fixed by the product discussion and should be decided before implementation reaches the affected area:

- Database and ORM choice.
- Authentication implementation or identity provider.
- Whether one form can have multiple simultaneously active published versions.
- Exact rules for changing public slugs after publication.
- Submission retention and deletion policy.
- Whether request metadata such as IP address or user agent may be retained.
- Anonymous duplicate-submission behavior.
- Deployment environment and operational ownership.
- Embed authentication and respondent identity supplied by a future host application.
