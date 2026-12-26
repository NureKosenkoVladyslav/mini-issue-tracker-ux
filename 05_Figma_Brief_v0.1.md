# Mini Issue Tracker — low-fidelity design brief v0.1 (DRAFT)

Decisions D-01–D-08 are not approved yet. Do not generate from this version. After approval, rename the file to `05_Figma_Brief_v1.0.md`, set the version to v1.0 and delete this paragraph.

## 1. Purpose and scope
Internal desktop web issue tracker for one small team. Scope: US-01–US-08 (create, view, assign, prioritize, track status, change status, comment, view important issues). Sample users are fictional: Member A, Member B (Team Members) and Lead (Team Lead). "Assignee" is a relation between a user and one issue, not a role.

## 2. Design constraints
- One working page. Editable native Figma layers, no raster screens.
- Grayscale, low-fidelity, desktop width, readable labels.
- Auto Layout where practical. Local reusable components: Button, Field, Select with Apply, Tab, Issue Row, Status Badge, Comment.
- Frame names start with the screen ID. Notes and source references stay outside product frames, in the section "Review notes".
- No page icons, empty square placeholders, row-selection checkboxes or bulk controls.
- Do not wire prototype interactions. Navigation is described in section 9 only as intent.

## 3. Screens and states
| ID | What to create |
|---|---|
| S-01 | Authentication boundary |
| S-02-A | Issues List, All Issues |
| S-02-B | Issues List, Important Issues |
| S-02-C | Issues List, no issues registered |
| M-01 | Create Issue modal: default, missing Title, missing Description |
| S-03 | Issue Details: canonical example, newly created issue, comment examples |
| REF-01 | State reference outside product frames |

S-02-A, S-02-B and S-02-C are states of one product screen.

## 4. S-01 — Authentication boundary [BR-01; D-02]
Product name and a neutral block "Authentication entry — mechanism TBD". No fields, buttons or login method.

## 5. S-02 — Issues List [US-02; US-05; US-08; D-01]
- Header "Issues List", action "Create Issue", tabs "All Issues" and "Important Issues".
- Columns: ID, Title, Status, Priority, Assignee. A missing priority is shown as "Not Set", a missing assignee as "Unassigned". Title opens S-03.
- Rule: Important = (priority is High or Critical) AND status is not Closed. Resolved issues stay included.
- S-02-C shows "No issues yet" and the Create Issue action.

| ID | Title | Status | Priority | Assignee |
|---|---|---|---|---|
| ISS-001 | Login fails | Open | Critical | Member A |
| ISS-002 | Search returns old results | In Progress | High | Member B |
| ISS-003 | Report export stops at 90% | Resolved | High | Member A |
| ISS-004 | Data loss after restart | Closed | Critical | Member B |
| ISS-005 | Wrong label on the settings page | Open | Normal | Unassigned |
| ISS-006 | Notification email arrives twice | Open | Not Set | Unassigned |
| ISS-007 | Server error on save | Resolved | Critical | Lead |
| ISS-008 | Button misaligned by one pixel | In Progress | Low | Member A |

S-02-A shows all eight rows. S-02-B shows only ISS-001, ISS-002, ISS-003 and ISS-007 with the same values.

## 6. M-01 — Create Issue modal [US-01; D-01; D-04]
- Inputs: Title (required, single line), Description (required, multiline). Actions: Create, Cancel. No other inputs.
- Missing Title: "Title is required" next to the field. Missing Description: "Description is required" next to the field. No issue is created.
- After success the new issue has a generated ID, status Open, priority Not Set, no assignee, the current user as author and a creation time. These values are not inputs.

## 7. S-03 — Issue Details [US-02–US-07]
- Data: ID, Title, Description, Status, Priority, Assignee, Author, Created at. Link "Return to Issues List".
- Assignee, Priority and Status are three select controls, each with its own Apply button [D-06]. After success the user stays on S-03.
- Assignee options: Member A, Member B, Lead. Only Lead can assign or reassign [US-03; D-04].
- Priority options: Low, Normal, High, Critical. "Not Set" is the absence of a value and is not selectable [BR-04; BR-05; D-03]. Only Lead can change priority [BR-06].
- Status: only the current assignee can change it, including when another user is Lead [AC-07.4]. Without an assignee nobody can change it.
- Unavailable controls are visible and disabled [D-05].
- Comments: input, "Add Comment", saved entries with text, author, date and time. Examples: empty text → "Comment text is required", nothing added; saved entry; save failure → "Comment was not saved", no new entry, text stays in the input.
- Canonical example: Lead views ISS-003 (assignee Member A). Assignee and Priority are enabled, Status is disabled.
- New issue example: ISS-009, Open, Not Set, Unassigned, author Member A.

## 8. Permissions and status transitions [BR-06; BR-08; BR-08.1; AC-07.4]
| Action | Member, not assignee | Member, assignee | Lead, not assignee | Lead, assignee |
|---|---|---|---|---|
| View, create, comment | yes | yes | yes | yes |
| Assign | no | no | yes | yes |
| Change priority | no | no | yes | yes |
| Change status | no | yes | no | yes |

Allowed transitions: Open → In Progress; In Progress → Resolved; Resolved → In Progress; Resolved → Closed. Nothing else. Closed has no next status. Offer only valid next statuses, not the current one. Closed does not disable comments or priority.

REF-01 shows compact control examples for all four contexts and all four statuses with valid destinations. Do not create a full page for each combination.

## 9. Navigation intent [D-01; D-02; D-07; D-08]
Demo starts at S-02-A. Tabs switch S-02-A and S-02-B. Create Issue opens M-01 as an overlay. Cancel returns to the previous list state. Successful Create opens S-03 for ISS-009. A Title opens S-03 for that issue. Return restores the previous list state.

## 10. Exclusions
Editing title or description after creation, deletion, attachments, AI features, dashboards, analytics, notifications, search, sorting, pagination, user administration, change history, several assignees, other statuses or priorities, a Reviewer role or Approve action, a login form, branding, decorative images, separate pages for assignment, priority, status, comments or Important Issues.

## 11. Acceptance checklist
- All IDs from section 3 exist and text layers are editable.
- S-02-B has exactly four rows: ISS-001, ISS-002, ISS-003, ISS-007.
- M-01 has only two inputs.
- S-03 canonical example: Status disabled for Lead, Assignee and Priority enabled.
- "Not Set" is not in the list of selectable priorities.
- REF-01 is outside product frames and covers four contexts and four statuses.
- Nothing from section 10 is present.

## 12. Report
In the same response list created frames, reused components, rules not represented and limitations. Do not claim that authentication, server permissions, saved data, response time, HTTPS or backup were tested.
