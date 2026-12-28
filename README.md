# Exam Grades to Canvas

Browser tools that combine a Canvas gradebook export (with written exam scores entered by hand) and a WeBWorK totals file (with the exam's practice problem set), then fill Canvas columns ready to import.

The landing page (`index.html`) is organized by course. MAT 1093 uses Unit Exam with Corrections, MAT 1213 and MAT 1223 use Unit Exam, and all three use Final Exam. MAT 1053 uses Module Exam, with one button for Exams 1, 2 and 3 and one for the Final Exam (the same file, opened with `?exam=final`). The pages are:

* **Unit Exam** (`unit-exam.html`) fills:
  1. **Practice Problems**, on a 10 point scale (20 out of 20 in WeBWorK becomes 10).
  2. **Etotal** = Written + Practice Problems + Extra Credit (90 + 10 + 3 = 103).
* **Unit Exam with Corrections** (`unit-exam-corrections.html`), for courses with exam corrections such as MAT 1093, fills:
  1. **Practice Problems**, on a 10 point scale.
  2. **Exam Total** = Written + Corrections, stopping at 100, then + Practice Problems, up to 110 (95 + 10 corrections = 100, then + 10 = 110).
* **Final Exam** (`final-exam.html`) fills:
  1. **Practice Problems**, on a 10 point scale.
  2. **Final Exam Total** = Final Exam Written + Practice Problems + Evaluations (85 + 10 + 7 = 102).
  3. **Test Replacement** = Final Exam Written + Practice Problems, without extra credit (85 + 10 = 95).

* **Module Exam** (`module-exam.html`), for MAT 1053, fills:
  1. **Review Scaled Score**, extra credit on a 5 point scale from the WeBWorK review set (18 of 20 in WeBWorK becomes 4.5). A review set missing from the totals file uses the Scaled Score already in Canvas. An option uses the Review Written Work score in Canvas instead.
  2. **Exam 1, 2 and 3 Total** = module question points earned ÷ points possible × 100, then + Scaled Score (24 of 30 = 80, then + 4.5 = 84.5).
  3. **Final Exam Total** = the five final exam questions, calculated the same way (40 of 50 = 80), + Scaled Score.
  4. **Replacement** (Final Exam button only): the lowest midterm score becomes the final exam score when the final is higher, comparing both before extra credit. Extra credit already earned on that midterm is kept (70 + 3 becomes 88 + 3 = 91). A checkbox adds the final's own extra credit. Do not add a drop lowest rule in Canvas.

## Privacy

All files are read and processed entirely in the browser. No gradebook or WeBWorK data is uploaded, stored on a server, or committed to this repository. The `.gitignore` blocks CSV and Excel files as an extra safeguard.

## What you need

1. **Canvas gradebook export** (Grades, Export, Export Entire Gradebook), exported after the written exam scores and extra credit are entered. The columns to fill must already exist in Canvas.
2. **WeBWorK totals file** (Scoring Tools, Pad fields unchecked, the file ending in `totals.csv`) including the practice problem set.

## How scores are calculated

* **Practice Problems:** WeBWorK set total ÷ set value × 10, rounded to two decimals. The scale can be changed.
* **Totals:** written score + practice problem points + every checked extra credit column. Blank or EX extra credit counts as 0. On the final exam page, a column named Evaluations is checked automatically; any other column can be chosen instead.
* **Corrections:** up to 10 points are added to the written score, stopping at 100. Blank or EX corrections count as 0. Both limits can be changed on the page. The Corrections column in Canvas is read but never changed.
* **Test Replacement:** written final score + practice problem points, with no extra credit. A warning appears when its points possible differ from the written final plus practice problems.

Totals and Test Replacement are left untouched when the written score is blank or EX, or when the student has no practice problem score. Any filled column cell already marked EX stays EX. A report lists every cell not entered and why.

## Canvas setup

Put the Written, Corrections, Practice Problems and extra credit columns in an assignment group worth 0%, so nothing is counted twice.

## Updating the tool

Replace the changed `.html` file through the GitHub website. GitHub Pages republishes automatically within a few minutes.
