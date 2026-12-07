# Natural Language Processing Labs

## Business Informatics

Welcome! In these eight labs, we explore how businesses use language data. We start with customer reviews and support messages. You will run short Python examples in Google Colab, change the text and discuss what the results tell a business. Basic Python is enough to get started.

## Session 01 | What is natural language processing?

Start with the slides, then open the practice notebook. The refund case gives you a second example to explore in class.

| Material | What you will do | Open |
|---|---|---|
| Lab slides | Follow the examples of how a computer represents and analyses customer messages. | [Download PowerPoint](https://raw.githubusercontent.com/KLiszczyk/nlp-business-informatics/main/sessions/01-introduction/slides/Introduction_to_NLP.pptx) |
| Independent practice | Label a review, count its words and test when a keyword rule can misread a complaint. | [Open in Colab](https://colab.research.google.com/github/KLiszczyk/nlp-business-informatics/blob/main/sessions/01-introduction/exercises/Independent_Practice_Exercise.ipynb) |
| Same words, different refund | Swap the customer and the seller in a message. Check whether word counts reveal who owes whom. | [Open in Colab](https://colab.research.google.com/github/KLiszczyk/nlp-business-informatics/blob/main/sessions/01-introduction/exercises/Same_Words_Different_Refund.ipynb) |

## Session 02 | Sentiment analysis and Text-to-Data

Our example company is StepUp, an online shoe shop. First we prepare the text, then we answer two questions: how do customers feel, and what exactly happened? Each notebook has Part A (run the examples from the slides) and Part B (your own tasks with check cells).

| Material | What you will do | Open |
|---|---|---|
| Lab slides | Clean and count reviews, find the sentiment in three ways and turn e-mails into table rows. | [Download PowerPoint](https://raw.githubusercontent.com/KLiszczyk/nlp-business-informatics/main/sessions/02-sentiment-and-text-to-data/slides/Sentiment_and_Text_to_Data.pptx) |
| Sentiment analysis | Score 40 StepUp reviews with word lists, a machine learning model and an LLM. Find the product that makes customers unhappy. | [Open in Colab](https://colab.research.google.com/github/KLiszczyk/nlp-business-informatics/blob/main/sessions/02-sentiment-and-text-to-data/exercises/sentiment_analysis.ipynb) |
| Text-to-Data | Turn 15 customer e-mails into a table: order number, product, size, problem and amount. Hide personal data before you use an LLM. | [Open in Colab](https://colab.research.google.com/github/KLiszczyk/nlp-business-informatics/blob/main/sessions/02-sentiment-and-text-to-data/exercises/text_to_data.ipynb) |

### Working in Colab

1. Select **Open in Colab** next to an exercise. Sign in to your Google account and choose **File > Save a copy in Drive** to keep your answers.
2. Read the instructions above each code cell. Run one cell at a time with the play button or **Shift + Enter**.
3. When you reach **Your turn**, edit the text or complete the missing code, then run that cell again. Compare your result with the check below it.

To download a notebook, open it in its session's `exercises/` folder and select **Download raw file**. In Colab, choose **File > Upload notebook** to open your downloaded copy.

## Individual exercises

You must hand in every individual exercise to pass the course. Each exercise is announced on Teams and in class. You save it in your own public GitHub repository `nlp-course` and paste the link to that repository in the exercise's assignment on Teams. Every file name must contain your surname.

Read the step-by-step guide: [How to hand in individual exercises](exercises/README.md)

## Final team project

Your team of 2 or 3 people works like a small data consulting company and answers one business question with NLP. The project gives your grade for the whole course. You hand it in through the `final-project` folder in your team's public repository, and the file names must contain the surnames of all team members.

Read the project brief and how to hand it in: [Final team project](final-project/README.md)

**Deadline for all work: 14 February 2027, 23:59.**

## Repository structure

```
nlp-business-informatics/
├── README.md                  this page
├── sessions/                  slides and Colab notebooks, one folder per session
│   ├── 01-introduction/
│   └── 02-sentiment-and-text-to-data/
├── exercises/                 how to hand in individual exercises
└── final-project/             project brief, assessment rules, how to hand in
```

Inside each session folder, look for presentation files in `slides/` and notebooks in `exercises/`.

## Questions

Write to Konrad Liszczyk on Microsoft Teams or at konrad.liszczyk@ue.wroc.pl. We can also meet in room 712 at an agreed time.
