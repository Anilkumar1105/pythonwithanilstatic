# Python with Anil — 14-week interactive learning website

A responsive static learning platform based on the uploaded **TCS NQT 2026 – 14-Week Technical Python Syllabus**.

## Run locally

1. Extract the ZIP.
2. Open `index.html` in a modern browser, or serve the folder with VS Code Live Server / `python -m http.server`.
3. Internet is needed for Bootstrap CDN and Google Fonts. The core site files are static HTML, CSS and JavaScript.

## Included

- 14 weeks × 4 class lessons (56 lessons) following the syllabus sequence.
- Lesson definitions, explanations, real-world examples and Python/SQL/Git snippets.
- Concept visual-trace interaction, class-wise 5-question quizzes and 20 weekly MCQs.
- 20 coding missions per week with approach, code walkthrough and test ideas.
- Weekly filters, XP, completion tracking, quiz accuracy and local browser persistence.
- Responsive Bootstrap layout, animated mascot, cards and practice arenas.
- Project roadmap including the final Student/Placement Management System capstone.

## Important content note

The syllabus PDF defines topics and expected practice, but it does not provide a ready-made bank of 280 MCQs or 280 coding prompts. The included question and mission banks are trainer-created practice material aligned to the listed topics. They are not official TCS questions. The visual trace is an instructional animation, not a full Python execution engine. Students should run code in a Python interpreter to verify outputs.

## Customisation

- Curriculum, examples, quiz bank and coding missions: `data.js`
- Interactions and progress logic: `app.js`
- Theme and responsive design: `styles.css`
