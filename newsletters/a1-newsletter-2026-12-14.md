Subject: Test an AI-written spreadsheet formula with three rows

Preview text: A 10-minute exercise for catching formulas that mistake missing information for zero.

# A1 AI Skills Newsletter

Hello,

When a stock count is blank, does that mean you're out of stock or that nobody counted it yet? A formula can quietly treat those cases alike. Today, ask AI to draft a formula and give it three rows with answers you already know.

## Try it in 10 minutes

1. In a blank spreadsheet, put **Item** in A1 and **Count** in B1. Enter Tape with a count of 8, Labels with a count of 0, and Boxes with B4 left blank.
2. Paste the prompt below into an approved AI chat using only this fictional data. Try the resulting formula in C2 and fill it down through C4. You don't need built-in spreadsheet AI.
3. Check the results: **Tape: IN STOCK. Labels: OUT OF STOCK. Boxes: NOT COUNTED.** If Boxes says OUT OF STOCK, the formula failed the blank test.
4. Change the Tape count from 8 to 0. Check that its status updates and that the other rows stay the same. Keep these examples to retest any later change.

**Copy this prompt:** “Write a Google Sheets formula for C2 that reads the count in B2. Return NOT COUNTED if the cell is empty, OUT OF STOCK if the count is numeric zero, and IN STOCK if it is a positive number. Flag other inputs as CHECK COUNT. The formula should reference each row's own count when copied down. Explain the checks in order.”

## Read and watch

- [Google Workspace's 2026 article on building spreadsheets with Gemini](https://workspaceupdates.googleblog.com/2026/04/build-and-edit-complex-spreadsheets-with-Gemini-in-Google-Sheets.html) explains how AI can help create formulas and tables.
- [Watch: Google Workspace builds structured spreadsheets from Drive](https://www.youtube.com/watch?v=HnQy12Cty3I). The September 2026 demo shows a larger workflow; apply the same known-answer test before relying on its output.

**Skill ladder:** Test one formula today. After a few practice sessions, build a small tracker with examples and a handoff note. For recurring reports, budget weeks to learn validation, permissions, and how to catch broken formulas when source data changes.

Before filling a formula down 500 rows, give it three rows it could get wrong.

**Learn AI Time Save**
