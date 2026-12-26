# Study Ledger

A homework list and study week planner for students. No account, no sign-in, and your work stays in your own browser.

| Home | Week plan |
| --- | --- |
| <img src="screenshots/home.jpg" alt="Home screen with a progress ring and homework sorted by priority and date" width="300"> | <img src="screenshots/week-plan.jpg" alt="A week of study blocks fitted around school times" width="300"> |

| Adding homework | Dark mode |
| --- | --- |
| <img src="screenshots/add-homework.jpg" alt="Form for a new assignment with subject suggestions" width="300"> | <img src="screenshots/dark-mode.jpg" alt="Home screen in dark mode" width="300"> |

| Flashcards |
| --- |
| <img src="screenshots/flashcards.jpg" alt="A flashcard with a question, and Again and Got it buttons" width="300"> |

The homework in the screenshots is made up.

## What it does

- Keep a list of homework with a subject, due date, estimated hours and importance. Edit or delete it, with Undo.
- See what to do next, ordered by priority and date, and watch the progress ring fill.
- **Plan my week:** tap when school ends and it fits study blocks into your free time. Activities and days off are optional.
- **Study tools:** paste your notes, or add a PDF or Word file, and get flashcards, practice questions and a practice test. You can fix any card or write your own.
- **Math:** pick your topics (or paste your test outline) to get concept cards and practice problems with worked solutions. Set the assignment's subject to Math. Topics: integers and order of operations, fractions, percents, ratios and rates, exponent laws, linear equations, slope, systems, expanding, factoring, quadratics, Pythagorean theorem, trigonometry, area and volume, mean, median and mode.
- **Chat:** ask about something in your notes, or say "quiz me".
- Rename and recolour subjects.
- Save a backup file, restore it, or reset everything.
- Three colour themes, light and dark mode, and it works on a phone.

**How the study tools work:** they use built-in math problems and simple rules, not AI. Outside math, lines like `Mitochondria: makes energy`, sentences like "Osmosis is ...", lists under a heading, questions followed by answers, and sentences with a year work best. Plain paragraphs give fewer cards, and photos cannot be read.

**The chat is not AI.** It quotes the matching lines from your notes and checks quiz answers. If your notes do not cover something, it says so.

## Your data and privacy

- Homework, notes, flashcards, questions, chats, subjects, school times and your study plan are saved **only in this browser** (its local storage).
- They are not sent to a server or to any AI.
- They are kept until you reset the app or clear your browser data. Anyone who uses the same browser can see them.
- Because it is saved only here, **make a backup** (Settings, then "Save a backup") if losing it would matter. A backup file contains everything you typed, so keep it somewhere private.
- PDF and Word files are read inside your browser and are not uploaded. Only their text is saved. To read them, the page downloads a file reader from cdnjs, which can see your internet address.
- The page loads its fonts from Google Fonts, so Google receives your internet address when it loads. The site that hosts the page can see it too, like any website.

## How to run it

The whole app is one file, `index.html`.

- **On your computer:** download the file and open it in a browser. It needs no installing.
- **On the web with GitHub Pages:** in the repository, go to Settings, then Pages, choose "Deploy from a branch", pick `main` and the root folder, and save. GitHub shows the address a few minutes later.
