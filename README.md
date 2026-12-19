# Exercise 14: Capstone Project – Automated Resume Screening & Notification Bot

## Aim
To design and implement an end-to-end RPA Capstone Project that automates resume data extraction, candidate shortlisting, Excel reporting, and email notifications.

## Algorithm
1. Start the workflow.
2. Retrieve all PDF resumes from the `Resumes` folder.
3. Extract text from each resume using `Read PDF Text`.
4. Extract candidate email via Regex and match required skill keywords (`Python`, `UiPath`, `SQL`).
5. Mark candidates as `"Shortlisted"` or `"Not Shortlisted"`.
6. Save all records to `CandidateTracker.xlsx`.
7. Send automated emails via Gmail SMTP to shortlisted candidates.
8. Stop.

## Procedure
1. Create project `Ex14_Capstone_ResumeScreener` and add sample PDFs in a `Resumes` folder.
2. Build DataTable `dtResults` (`FileName`, `Email`, `SkillsFound`, `Status`).
3. Loop through each resume PDF:
   - Extract text with **Read PDF Text**.
   - Extract email with Regex.
   - Check required skills using `.Contains()`.
   - Add row to `dtResults`.
   - Send invite email via **Send SMTP Mail Message** if shortlisted.
4. Write `dtResults` to `"CandidateTracker.xlsx"`.
5. Run and verify results.

## Expressions / Code
```vb
' Email Extraction Regex
candidateEmail = System.Text.RegularExpressions.Regex.Match(resumeText, "[\w\.-]+@[\w\.-]+\.\w+").Value
```

## Output (`CandidateTracker.xlsx`)
| FileName | Email | SkillsFound | Status |
| :--- | :--- | :--- | :--- |
| Arun_CV.pdf | arun@example.com | Python, SQL, UiPath | Shortlisted |
| Divya_CV.pdf | divya@example.com | Java | Not Shortlisted |

## Result
Thus, the end-to-end RPA Capstone Project for automated resume screening, tracking, and notification was designed and executed successfully.
