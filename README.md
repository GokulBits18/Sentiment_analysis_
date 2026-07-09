#  Sentiment Analysis using VADER and RoBERTa

A Natural Language Processing (NLP) project that performs sentiment analysis on Amazon customer reviews using two different approaches: **VADER**, a lexicon-based sentiment analyzer, and **RoBERTa**, a transformer-based deep learning model. The project compares the performance of both methods through sentiment scores and visualizations.

---

#  Project Overview

This project analyzes customer reviews from the Amazon Fine Food Reviews dataset. It applies both traditional and deep learning-based sentiment analysis techniques to understand customer opinions.

The project first uses the VADER sentiment analyzer from NLTK to calculate positive, neutral, negative, and compound sentiment scores. It then applies the pre-trained RoBERTa sentiment model from Hugging Face to generate transformer-based sentiment predictions. Finally, the results from both models are compared using visualizations and statistical analysis.

---

#  Features

- Analyze Amazon customer reviews
- Sentiment analysis using VADER
- Sentiment prediction using RoBERTa
- Compare lexicon-based and transformer-based models
- Data visualization with Matplotlib and Seaborn
- Generate positive, neutral, and negative sentiment scores
- Performance comparison of both models

---

# Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Transformers
- Hugging Face
- RoBERTa
- VADER
- Matplotlib
- Seaborn
- SciPy
- tqdm

---

#  Dataset

Dataset:

**Amazon Fine Food Reviews**

The dataset contains customer reviews along with ratings and review text. For demonstration purposes, the first **500 reviews** are used for analysis.

---

#  Project Workflow

The project follows these steps:

1. Load the Amazon reviews dataset.
2. Perform data preprocessing.
3. Analyze review distribution.
4. Apply VADER sentiment analysis.
5. Apply the RoBERTa transformer model.
6. Compare sentiment scores.
7. Merge results.
8. Visualize model outputs.
9. Analyze differences between both approaches.

---

#  Models Used

## VADER

- Rule-based sentiment analyzer
- Part of the NLTK library
- Produces:
  - Positive score
  - Neutral score
  - Negative score
  - Compound score

---

## RoBERTa

Model:

```
cardiffnlp/twitter-roberta-base-sentiment-latest
```

Produces probabilities for:

- Positive
- Neutral
- Negative

using a transformer-based deep learning model.

---

#  Installation

## Clone Repository

```bash
git clone https://github.com/your-username/sentiment-analysis-vader-roberta.git

cd sentiment-analysis-vader-roberta
```

---

## Create Virtual Environment (Optional)

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux/macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn nltk transformers scipy tqdm
```

---

#  Run the Project

Launch the Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and execute each cell sequentially.

---

#  Output

The project generates:

- Review distribution charts
- VADER sentiment scores
- RoBERTa sentiment probabilities
- Comparison plots
- Pair plots
- Positive vs Negative review analysis

---

#  Example Results

For each review, the project produces:

### VADER

- Positive Score
- Neutral Score
- Negative Score
- Compound Score

### RoBERTa

- Positive Probability
- Neutral Probability
- Negative Probability

These results are merged into a single DataFrame for comparison and visualization.

---

#  Applications

- Customer Feedback Analysis
- Product Review Analysis
- Brand Monitoring
- Opinion Mining
- Social Media Analytics
- Market Research
- Business Intelligence
- NLP Learning Projects

---

# Future Improvements

- Analyze the complete dataset
- Fine-tune RoBERTa on domain-specific reviews
- Build a Streamlit dashboard
- Compare additional transformer models
- Add aspect-based sentiment analysis
- Generate interactive dashboards
- Deploy as a web application

---

#  Learning Outcomes

This project demonstrates:

- Natural Language Processing (NLP)
- Text preprocessing
- Lexicon-based sentiment analysis
- Transformer-based sentiment analysis
- Hugging Face Transformers
- Data visualization
- Model comparison
- Exploratory Data Analysis (EDA)

---


#  Author

Developed using Python, NLTK, Hugging Face Transformers, and data visualization libraries to compare traditional and deep learning approaches for sentiment analysis on Amazon customer reviews.
