# From Sentiment to Operational Insight: McDonald's Customer Reviews

A hybrid machine learning and generative AI analysis of 24,800+ McDonald's customer reviews across 40 US stores.

**[View the notebook →](sentiment_analysis_ai.ipynb)**

## The problem

Star ratings show that customers are unhappy, but not why. Reviews with the same rating can describe very different problems: long waits, rude staff, wrong orders, cold food or dirty restaurants. Management needs a scalable way to classify sentiment from review text and identify the operational issues behind negative feedback.

## Approach

1. **Data quality and preparation:** removed 8,562 duplicate records (33,396 → 24,834 reviews), cleaned review text, standardised ratings and flagged generic one-word reviews.
2. **Sentiment modelling:** compared Naive Bayes, Logistic Regression and Linear SVM on TF-IDF features, using 5-fold stratified cross-validation and GridSearchCV tuning. Models were compared on macro F1 so the smaller neutral class counted equally.
3. **Model interpretation and error analysis:** reviewed misclassifications and the words most associated with each sentiment.
4. **Gemini issue detection (pilot):** sent high-confidence negative reviews (model confidence ≥ 70%) to Gemini with a fixed Pydantic output schema. Gemini assigned one or more operational themes and quoted the supporting evidence from each review.
5. **Manual validation:** checked every successful AI classification by hand as Correct, Partially Correct or Incorrect.

## Key results

| | |
|---|---|
| Final model | Tuned Logistic Regression |
| Test accuracy | 75.7% |
| Macro F1 | 68.5% |
| Negative recall | 82.7% |
| AI classifications fully correct | 88% (22 of 25) |
| AI classifications at least partially correct | 96% |

- **Service speed** was the most common operational issue in negative reviews (52% of the pilot), followed by **staff behaviour** (32%) and **order accuracy** (24%).
- Some of the model's most confident "errors" were actually label noise: reviews saying "Great" or "Lovely" with 1–2 star ratings.
- Neutral reviews were the hardest to classify because they often mix praise and criticism.

## Limitations

- The Gemini analysis is a **proof-of-concept pilot on 25 reviews**, limited by free-tier API quotas. The theme percentages should not be generalised to the full dataset.
- Sentiment labels come from star ratings, which don't always match the review text.
- Themes reflect what customers reported, not verified operational causes.

## Tools

Python · Pandas · Scikit-learn · Matplotlib · Seaborn · Google Gemini API · Pydantic

## Data

[McDonald's Store Reviews dataset](https://www.kaggle.com/datasets/nelgiriyewithana/mcdonalds-store-reviews) on Kaggle. The dataset isn't included in this repository.

## Running the notebook

The Gemini section needs an API key from [Google AI Studio](https://aistudio.google.com). Create a `.env` file containing `GEMINI_API_KEY=your_key_here`. Never commit this file.
