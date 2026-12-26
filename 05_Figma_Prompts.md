# Запити й кроки для Figma

Починайте лише після `04_Plan_Review.md` і погодження D-01–D-08.

## 1. Підготовка

1. Увійдіть у Figma, створіть Design-файл зі сторінкою `Mini Issue Tracker UX`.
2. Переконайтеся, що використовуєте затверджений файл `05_Figma_Brief_v1.0.md` (пройшов Контроль C).
3. Додайте `05_Figma_Brief_v1.0.md` у поле Agent через «+ → Add images and files».

## 2. Запит F1

```text
The attached 05_Figma_Brief_v1.0.md is the approved contract and the only source for this task. Read all of it first. If it is missing, unreadable or contradictory, stop and tell me what is wrong.

Create every frame and state from section 3 on one page: S-01, S-02-A, S-02-B, S-02-C, M-01 (3 examples), S-03 (3 examples), REF-01. Use the IDs as frame names. Use the exact fields, labels, permissions, transitions, sample data and Important rule from the brief.

Use editable native layers, grayscale, Auto Layout and local components. Put notes and REF-01 outside product frames.

Do not add anything from section 10, page icons, empty squares, row checkboxes or bulk actions. Do not wire interactions.

Finish with the report from section 12 in the same response.
```

Після відповіді збережіть її текст у `06_AI_Interaction_Log.md`, а файл — через File → Save local copy як `BEFORE_REVIEW.fig`.

## 3. Ручний огляд

Пройдіть розділ 11 brief. Кожну проблему запишіть у `08_Defect_Change_Log.md`. Права й переходи перевіряйте першими.

## 4. Запит F2

Надсилайте один раз, у тому самому чаті, з виділеними робочими frames.

```text
Check the selected frames against the attached brief and fix only real mismatches. Keep IDs, layout and correct content. Do not regenerate the design, add features or touch other pages and backup copies.

Check: two inputs in M-01; new issue is Open, Not Set, Unassigned; only Lead assigns and sets priority; only the current assignee changes status, even when the user is Lead; four allowed transitions; Closed has no next status; S-02-B has exactly ISS-001, ISS-002, ISS-003, ISS-007; Not Set is not selectable; comments show author and time; error and empty examples exist; notes are outside product frames; nothing from section 10 is present.

My findings: <вставте список із журналу>

If the brief is unavailable, stop. In the same response return a table: ID | frame/layer | what changed | why | brief section. Then list what is not fixed. Report only edits you really made.
```

Перевірте кожен рядок звіту очима на макеті.

## 5. Якщо Agent недоступний або вичерпано ліміт

1. Створіть компоненти: Button, Field, Select with Apply, Tab, Issue Row, Status Badge, Comment.
2. Зберіть S-02-A з восьми рядків. Скопіюйте в S-02-B і лишіть чотири.
3. Зберіть M-01, скопіюйте двічі й додайте помилки.
4. Зберіть S-03 для ISS-003. Скопіюйте для ISS-009 і прикладів коментарів.
5. Окремо зробіть S-01, S-02-C і REF-01.

Оцінка від цього не знижується.

## 6. Зв'язки прототипу

Режим Prototype, стартовий frame S-02-A.

| Звідки | Дія | Куди |
|---|---|---|
| Tab Important / All | On click → Navigate to | S-02-B / S-02-A |
| Create Issue | On click → Open overlay | M-01 |
| Cancel | On click → Close overlay | попередній список |
| Create | On click → Navigate to | S-03, ISS-009 |
| Рядок ISS-003 | On click → Navigate to | S-03, ISS-003 |
| Return to Issues List | On click → Back | попередній список |

Потім Present → пройдіть T-01–T-10 і заповніть `07_Test_Record.md`. Посилання: Share → Anyone with the link → can view.
