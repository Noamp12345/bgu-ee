# BGU EE – Degree Planner

**[▶ Open the live app](https://noamp12345.github.io/bgu-ee/)** · [General edition (any programme)](https://noamp12345.github.io/degree-planner/)

A web app that helps Electrical and Computer Engineering students at Ben-Gurion University plan their degree: what blocks what, which courses to take each semester, and a weekly timetable without clashes.

![Semester board with the prerequisite path of a course, demo data](screenshot.png)

## Features

- **Prerequisite map** – the full chain that leads to each course, with missing or badly ordered requirements highlighted.
- **Semester planner** – drag and drop between semesters, a sandbox for comparing two drafts, and suggestions for what to take next.
- **Grades and credits** – current and expected weighted average, target average, pass/fail courses, import of a grade sheet from text, PDF or screenshot.
- **Timetable builder** – suggests a weekly schedule from the planned courses, with as few clashes as possible. One click approves it; a double click on a course shows its other time slots. The fall and spring 2027 schedules of one department are built in, others can be uploaded.
- **Works everywhere** – Hebrew right-to-left interface, desktop and phone, installable as an app (PWA), dark mode.

## Under the hood

- Plain **JavaScript, HTML and CSS**: no framework and no backend, hosted on GitHub Pages.
- **Client-side document processing**: PDF text is read with pdf.js and parsed by its position on the page; images go through OCR in the browser.
- **Timetable search**: backtracking over lecture and exercise groups, ranking results by clashes, gaps, free days and early mornings.
- **Sync without a server**: Google sign-in, with each user's data kept in a hidden app folder of their own Google Drive.
- **Privacy first**: grades stay in the browser or in the user's own Drive. An optional copy-and-paste step with an AI assistant sends only what the user chooses to share.

> A planning aid, not an official document. Verify every academic decision with the department. Built for the 2026/27 (תשפ״ז) yearbook.

---

<div dir="rtl">

## בעברית

כלי חינמי לסטודנטים להנדסת חשמל ומחשבים בבן-גוריון, לפי **שנתון תשפ״ז בלבד**.

1. פותחים את [האתר](https://noamp12345.github.io/bgu-ee/). התחברות עם Google לא חובה.
2. בוחרים שנת התחלה ושני מסלולים.
3. מייבאים גיליון ציונים או מוסיפים קורסים ידנית.
4. בלשונית "מערכת שעות" מקבלים הצעה לפי התכנון ומאשרים אותה.

**פרטיות:** אין שרת. הנתונים נשמרים בדפדפן שלכם, ואם התחברתם גם ב-Google Drive שלכם. [מדיניות הפרטיות](https://noamp12345.github.io/degree-planner/privacy.html) · יצירת קשר: bgu.degree.planner.help@gmail.com

© NP

</div>
