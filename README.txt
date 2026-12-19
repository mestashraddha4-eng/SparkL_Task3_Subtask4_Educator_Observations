SHISUI | PROJECT SPARKL
TASK 3 – SUBTASK 4: ADD STRUCTURED EDUCATOR OBSERVATIONS

Contents
- SparkL_Task3_Subtask4_Educator_Observations.html: standalone working prototype (HTML/CSS/JavaScript embedded)..
- data/students.json: same four simulated students, UIDs, centres and academic-year structure carried forward from the earlier Task 3 package.

Requirements implemented
- Form to add an observation with a required date, required category and required plain-language text.
- Six categories exactly as named in the brief: General development, Behaviour, Memory, Language proficiency, Comprehension and Conceptual understanding.
- Student and academic-year selection; entries are stored against that student's UID and selected academic-year record.
- Saved observation list shows date, category, observation text, UID and academic year.
- Empty state when no observations exist.
- Local browser persistence using localStorage.

Data integrity
The source dataset has no supplied educator observation entries. The prototype therefore starts empty and does not fabricate child details or observations. All sample student details remain fictional. Avoid entering real identifying or sensitive information.

Run
Open the HTML file in a browser. No installation or server is required.

Limitations
- localStorage is local to the same browser/device; it is not a shared database.
- Full live browser testing remains to be completed.
