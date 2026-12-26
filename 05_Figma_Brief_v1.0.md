# Mini Issue Tracker — approved low-fidelity design brief v1.0

## 1. Purpose and scope
Internal desktop web issue tracker for one small team. Release MVP scope: US-01–US-08 only (create, view, assign, prioritize, track status, update status, comment, view important non-closed issues). Sample users are fictional: Member A, Member B (Team Members) and Lead (Team Lead). Assignee is an issue-specific relationship, not a separate system role.

## 2. Design constraints
- One working page named `Mini Issue Tracker UX`. Editable native Figma layers only; no rasterized screens.
- Grayscale, low-fidelity, desktop layout (1280px–1440px width), clear visual hierarchy, readable labels.
- Auto Layout where practical. Reusable local components: Button, Field, Select with Apply, Tab, Issue Row, Status Badge, Comment.
- Frame names start with the exact Screen/State ID. Reviewer annotations and source references stay OUTSIDE product frames inside a separate section named `Review notes` (`REF-01`).
- No decorative page icons, empty square placeholders, row-selection checkboxes or bulk controls.
- Do not wire prototype interactions in this generation step. Navigation is described in Section 9 as intent only.

## 3. Canonical screens and states
| ID | What to create |
|---|---|
| `S-01` | Authentication boundary |
| `S-02-A` | Issues List — All Issues (8 rows) |
| `S-02-B` | Issues List — Important Issues (4 rows) |
| `S-02-C` | Issues List — Empty state (0 issues registered) |
| `M-01` | Create Issue modal overlay: (1) default empty, (2) missing Title validation, (3) missing Description validation |
| `S-03` | Issue Details: (1) canonical Lead non-assignee on ISS-003, (2) newly created ISS-009 viewed by Member A, (3) comment states viewed by Member B on ISS-001 |
| `REF-01` | Compact state & permission reference outside product frames (`Review notes`) |

`S-02-A`, `S-02-B`, and `S-02-C` are states of ONE product screen (`S-02`), represented as separate frames for demonstration.

## 4. `S-01` — Authentication boundary (BR-01; NFR-02; D-02)
Product title `Mini Issue Tracker` and one neutral boundary block labeled `Authentication entry — mechanism TBD`. No password inputs, login buttons, or SSO options. Demo starts at `S-02-A` as an already authenticated user.

## 5. `S-02` — Issues List (US-02; US-05; US-08; D-01)
- Header: `Issues List` and primary button `Create Issue`. Tabs: `All Issues` and `Important Issues`.
- Columns: `ID`, `Title`, `Status`, `Priority`, `Assignee`. Missing priority displays as `Not Set`; missing assignee displays as `Unassigned`. Clicking `Title` opens `S-03` (demonstrated on `ISS-003`).
- Important predicate: `(priority is High or Critical) AND (status != Closed)`. Resolved High/Critical issues stay included. Low, Normal, unset (`Not Set`) priority and every Closed issue are excluded.
- `S-02-C` keeps the header/tabs, displays `No issues yet`, and provides `Create Issue`.

| ID | Title | Status | Priority | Assignee |
|---|---|---|---|---|
| `ISS-001` | Login fails | Open | Critical | Member A |
| `ISS-002` | Search returns old results | In Progress | High | Member B |
| `ISS-003` | Report export stops at 90% | Resolved | High | Member A |
| `ISS-004` | Data loss after restart | Closed | Critical | Member B |
| `ISS-005` | Wrong label on the settings page | Open | Normal | Unassigned |
| `ISS-006` | Notification email arrives twice | Open | Not Set | Unassigned |
| `ISS-007` | Server error on save | Resolved | Critical | Lead |
| `ISS-008` | Button misaligned by one pixel | In Progress | Low | Member A |

`S-02-A` shows all 8 rows. `S-02-B` shows ONLY `ISS-001`, `ISS-002`, `ISS-003`, and `ISS-007` with identical field values.

## 6. `M-01` — Create Issue modal overlay (US-01; BR-02; D-01; D-04)
- Editable inputs (ONLY these two): `Title *` (required single-line) and `Description *` (required multiline). Actions: `Create` and `Cancel`.
- System defaults after creation (NOT inputs in `M-01`): generated `ID`, `Status = Open`, absent priority displayed as `Not Set`, `Assignee = Unassigned`, current user as `Author`, generated `Created at`.
- Show three examples:
  1. Default empty form;
  2. Missing Title error: inline message `Title is required` next to Title (exact source Gherkin text), no issue created;
  3. Missing Description error: inline message `Description is required` next to Description (working UX text), no issue created.

## 7. `S-03` — Issue Details (US-02–US-07; D-03–D-07)
- Visible fields: `ID`, `Title`, `Description`, `Status`, `Priority`, `Assignee`, `Author`, `Created at`, plus navigation link `Return to Issues List`.
- Keep `Assignee`, `Priority`, and `Status` controls grouped cleanly without a decorative `Control Actions Area` heading. Each select control has its own adjacent `Apply` button (`D-06`); after success the user stays on `S-03`.
- `Assignee` options: `Member A`, `Member B`, `Lead`. Only `Lead` can assign or reassign (`US-03`; `D-04`).
- `Priority` display values: `Not Set`, `Low`, `Normal`, `High`, `Critical`. Selectable options: ONLY `Low`, `Normal`, `High`, `Critical` — `Not Set` represents absence and is NOT selectable or resettable (`BR-04`; `BR-05`; `D-03`). Only `Lead` can change priority (`BR-06`).
- `Status`: ONLY the current assignee can change status, even when another user is `Lead` (`AC-07.4`). If `Assignee` is `Unassigned`, nobody can change status.
- Forbidden controls stay visible and `disabled` (`D-05`), never hidden.
- Comments section: multiline input, `Add Comment` button, and saved comments showing text, author, and creation timestamp (`YYYY-MM-DD HH:MM`).
- Create three explicit `S-03` demonstration examples (viewer role label placed OUTSIDE the product frame as an annotation):
  1. **Canonical (`S-03` — `ISS-003`, viewed by `Lead`, non-assignee):** `Title`: "Report export stops at 90%"; `Description`: "Exporting the monthly CSV report stalls at 90% and never completes."; `Status`: `Resolved`; `Priority`: `High`; `Assignee`: `Member A`; `Author`: `Member B`; `Created at`: `2026-12-25 10:15`. Controls: `Assignee` enabled, `Priority` enabled, `Status` **disabled**. Includes one saved comment by `Member A` (`2026-12-25 11:02`).
  2. **Newly created issue (`S-03` — `ISS-009`, separate role context viewed by `Member A`):** `Title`: "Filter resets after refresh"; `Description`: "Selecting Important Issues resets back to All Issues on page reload."; `Status`: `Open`; `Priority`: `Not Set`; `Assignee`: `Unassigned`; `Author`: `Member A`; `Created at`: `2026-12-26 09:30`. Controls: `Assignee` **disabled**, `Priority` **disabled**, `Status` **disabled**.
  3. **Comment states (`S-03` — `ISS-001`, viewed by `Member B`, non-assignee):** `Assignee`, `Priority`, and `Status` **disabled**; `Comment` input and `Add Comment` enabled. Show compact examples for: (a) empty comment validation (`Comment text is required`, no entry added), (b) saved comment (`Reproduced on Chrome 131`, `Member B`, `2026-12-26 10:05`), and (c) save failure (`Comment was not saved`, no new saved entry, typed text remains in input).

## 8. Permissions and status transitions (BR-06; BR-08; BR-08.1; AC-07.4)
| Action | Member, non-assignee | Member, assignee | Lead, non-assignee | Lead, assignee |
|---|---|---|---|---|
| View, create, comment | yes | yes | yes | yes |
| Assign / reassign | no (disabled) | no (disabled) | yes | yes |
| Change priority | no (disabled) | no (disabled) | yes | yes |
| Change status | no (disabled) | per BR-08.1 | no (disabled) | per BR-08.1 |

Allowed status transitions (ONLY these 4):
- `Open -> In Progress`
- `In Progress -> Resolved`
- `Resolved -> In Progress`
- `Resolved -> Closed`

`Closed` has NO outgoing status transitions. Show the current status, but do NOT offer it as a selectable next transition. `Closed` does NOT disable assignee, comments, or priority. If an issue is `Unassigned`, `Status` is disabled for every role including `Lead`.

`REF-01` (placed outside product frames in `Review notes`) contains compact control examples covering all 4 role/assignee contexts, the `Unassigned` case, and all 4 statuses (including `In Progress`) with their valid next transitions only. Do NOT build 16 full-page copies.

## 9. Navigation intent (D-01; D-02; D-07; D-08)
Demo starts at `S-02-A`. `All Issues` / `Important Issues` tabs switch between `S-02-A` and `S-02-B` (when 0 issues exist, list stays on `S-02-C`). `Create Issue` from `S-02-A`, `S-02-B`, or `S-02-C` opens `M-01` as an overlay. `Cancel` closes `M-01` and returns to the prior list state without creating an issue. Invalid `Create` remains in `M-01` showing field validation. Valid `Create` navigates to the prepared `S-03` (`ISS-009`) example. Clicking a row `Title` opens `S-03` (demonstrated on `ISS-003`). `Return to Issues List` restores the previous list tab (`Back`). Assignment, priority, status, and comment actions keep the user on `S-03`. These flows are static design intent / prototype simulation, not live persistence.

## 10. Exclusions (strictly forbidden)
Editing `Title` or `Description` after creation, deleting issues (`BR-10`), attachments (`US-09`), AI features (`SR-10`/`SR-11`), dashboards, analytics, notifications, search, sorting, pagination, user administration, user-visible change history (`BR-11`), multiple assignees, extra statuses or priorities, Reviewer role or Approve button, password/SSO login form, branding, decorative imagery/icons, row checkboxes, bulk actions, or separate product pages for Assignment, Priority, Status, Comments, or Important Issues.

## 11. Acceptance checklist
- All screen/state IDs from Section 3 exist on one page with editable native text layers.
- `S-02-B` displays ONLY `ISS-001`, `ISS-002`, `ISS-003`, and `ISS-007`.
- `M-01` has ONLY two inputs (`Title`, `Description`) and exact `"Title is required"` error example.
- `S-03` canonical example (`Lead` on `ISS-003`): `Assignee` and `Priority` enabled, `Status` disabled.
- `S-03` new issue example (`Member A` on `ISS-009`): `Open`, `Not Set`, `Unassigned`, all three controls disabled.
- `Not Set` is NOT in the selectable priority options.
- `REF-01` sits outside product frames and covers 4 role/assignee contexts, `Unassigned`, and all 4 statuses.
- Zero items from Section 10 are present.

## 12. Required completion report
In the same response, report: created frames/states, reused local components, rules not represented, and explicit limitations. Do NOT claim that authentication, server permissions, data persistence, response time, HTTPS, or backups were verified.
