# Foxcy Packs (Public Data Repo)

Ye repo **Foxcy Study App** ke live Syllabus, Formulas, Quizzes (MCQs), aur **Board Test Papers** ke JSON packs host karne ke liye hai.
Isse tum apna main APK source repo **private** rakh sakte ho aur bina APK rebuild kiye kabhi bhi syllabus/questions update kar sakte ho.

## Files Inside This Repo
- `foxcy_master_pack.json` — Saari classes ka combined syllabus + formulas + MCQs (334 chapters, 33 formulas, 19 MCQs)
- `board_test_bank.json` — Board Test Paper question bank (`mcq` 1m, `short` 2m, `long` 5m) + chapter `weightages`
- `class_6.json` … `class_12.json` — Class-wise alag files (edit karne me easy)

## App Me Link Kaise Karein
Foxcy App → **About** → **Syllabus & Question Bank** → GitHub **Raw URL** paste karo → **Sync Online**:

- **All Classes Syllabus**:
  `https://raw.githubusercontent.com/<username>/<packs-repo>/main/foxcy_master_pack.json`
- **Sirf Class 12**:
  `https://raw.githubusercontent.com/<username>/<packs-repo>/main/class_12.json`
- **Board Test Paper Question Bank**:
  `https://raw.githubusercontent.com/<username>/<packs-repo>/main/board_test_bank.json`

*(Note: Dono links ek-ek karke Sync kar sakte ho — app automatic merge karta hai, purana data overwrite nahi hota!)*

## AI Prompt — 300–400 Board Questions Bulk Banane Ke Liye
ChatGPT / Gemini / Claude me ye prompt paste karo:

```text
Return ONLY valid JSON (no markdown, no explanation) matching Foxcy board_test_bank format.
Generate 25 MCQs (type: "mcq", marks: 1), 15 short (type: "short", marks: 2), and 10 long (type: "long", marks: 5) for:
Class: Class 12
Board: CBSE
Subject: Physics
Chapter: 1. Electric Charges and Fields

Exact format:
{
  "packVersion": "2026.2",
  "boardQuestions": [
    {
      "id": "unique_id",
      "className": "Class 12",
      "board": "CBSE",
      "subject": "Physics",
      "chapter": "1. Electric Charges and Fields",
      "type": "mcq",
      "marks": 1,
      "question": "Question text",
      "options": ["Option A", "Option B", "Option C", "Option D"],
      "correctIndex": 0,
      "answer": "Short reason"
    }
  ]
}
```
