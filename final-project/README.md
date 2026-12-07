# Final team project: business project with NLP

Your team works like a small data consulting company. A business has many texts but no time to read them. You use NLP to find the answer and tell the manager what to do.

The project gives the grade for the whole course (lab and lecture), as long as all your individual exercises are handed in.

**Deadline: 14 February 2027, 23:59.** Late work, or work I cannot open, counts as not handed in.

Full rules: [NLP_Course_Assessment_Rules.pdf](NLP_Course_Assessment_Rules.pdf)

## Your 5 steps

| Step | Task | What it means |
|---|---|---|
| 1 | Form a team | 2 or 3 people. Send me the names on Teams by class 4. |
| 2 | Choose a question | A real company and one business question. See the ideas below. |
| 3 | Collect data | At least 100 public texts such as reviews, posts or job ads. No personal data, so remove names, e-mails and phone numbers. |
| 4 | Analyse | Use several methods from the course, both classic ones (word counts, word lists, an ML model) and AI or LLM based ones. Compare where they agree and where they differ. |
| 5 | Recommend | Write 3 clear recommendations for a manager, each based on your results. |

You may use AI tools to support your work. If I have doubts, I will ask you to explain your work, so make sure you understand everything you hand in.

## Project ideas to start with

| Area | Business question | Data |
|---|---|---|
| E-commerce | Why do customers return products? | Product reviews |
| Hotels | What do guests complain about most? | Hotel reviews |
| HR and jobs | Which skills do employers want in 2026? | Job ads |
| Mobile apps | What problems do users of a bank app report? | App store reviews |
| Brand watch | How do people talk about a brand? | News and social posts |
| Customer service | Which topics come up most in support tickets? | Public support datasets |

You can also bring your own idea. Pick a company or product you really like.

## Your team hands in 2 files

| File | What it contains | File name |
|---|---|---|
| Colab notebook | All your code. It runs from top to bottom, with your data or a link to it. | `project_<surnames>.ipynb` |
| Report | A document for the manager with your question, data, methods, results, 3 recommendations and a short note on how you used AI. | `report_<surnames>.pdf` |

### File names: with the surnames of all team members

| Rule | Example |
|---|---|
| Surnames of all team members, in alphabetical order | `project_kowalska_nowak_wojcik.ipynb` |
| Small letters, underscores instead of spaces | `report_kowalska_nowak_wojcik.pdf` |
| No Polish letters (ą, ć, ę, ł, ń, ó, ś, ź, ż) | Wójcik becomes `wojcik` |

## Where your project goes

One person creates a **public team repository** and adds the other members. Your two files go to the folder `final-project` in that repository.

```
<team-repository>/                   your team's public repository
└── final-project/
    ├── project_kowalska_nowak_wojcik.ipynb
    └── report_kowalska_nowak_wojcik.pdf
```

## How to hand in the project

### Step 1. Create the team repository (one person)

1. Sign in to [github.com](https://github.com).
2. Click **+** in the top right corner.
3. Click **New repository**.
4. In **Repository name**, type a name for your team, for example `nlp-team-project`.
5. Select **Public**.
6. Click **Create repository**.

### Step 2. Add your team members

1. In the repository, click **Settings**.
2. Click **Collaborators**.
3. Click **Add people**.
4. Type the GitHub login of a team member and click **Add to repository**.
5. Each member accepts the invitation from their e-mail or GitHub notifications.

### Step 3. Upload the two files

1. In the repository, click **Add file**.
2. Click **Upload files**.
3. Drag the folder `final-project` with both files into the upload box.
4. Check the list: you should see `final-project/project_….ipynb` and `final-project/report_….pdf`.
5. Click **Commit changes**.

### Step 4. Check and send the link

1. Open the repository in a private browser window. Both files must open without signing in.
2. One person sends the link to the repository in a private message on Teams, with the names of all team members.

## How the project is graded

| Criterion | Points |
|---|---|
| Business question and data, real and clear, at least 100 public texts | 20 |
| Several methods, classic and AI or LLM, working and explained | 30 |
| Honest comparison of the methods | 15 |
| 3 recommendations that follow from the results | 20 |
| Notebook runs and the report is clear | 15 |

| Points | 0 to 50 | 51 to 60 | 61 to 70 | 71 to 80 | 81 to 90 | 91 to 100 |
|---|---|---|---|---|---|---|
| Grade | 2.0 | 3.0 | 3.5 | 4.0 | 4.5 | 5.0 |

Every member of a team gets the same grade.
