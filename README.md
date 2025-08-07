
# Project Title

This project is to analyze the interactions that users have with articles on the IBM Watson Studio platform, and make recommendations to them about new articles you think they will like. Below is an example what the IBM Watson Studio platform looks like, and how the interactions are collected.

## Getting Started

Instructions for how to get a copy of the project running on your local machine.

### Dependencies

```
pandas
numpy
matplotlib
seaborn
scikit-learn
nltk
jupyter

Install using pip: pip install pandas numpy matplotlib seaborn scikit-learn nltk notebook
```

### Installation

```
1. Clone repository: 
git clone https://github.com/Nataskie/dsnd-recommendation-systems-project.git
cd dsnd-recommendation-systems-project

2. Launch Jupyter Notebook:
jupyter notebook Recommendations_with_IBM.ipynb

3. Run all cells from top to bottom in order to reproduce the analysis and results.
```

## Testing

### Break Down Tests

```
assert get_article_names([...]) == [...]  # Validates article name mapping
assert get_user_articles(user_id)[0] == [...]  # Confirms correct article retrieval
assert get_top_sorted_users(user_id).iloc[0]['neighbor_id'] == expected_id  # Similarity ranking
assert user_user_recs(user_id, m) == [...]  # Checks recommendations
```

## Project Instructions

Implement and compare different recommendation approaches, including:
 * Exploratory Data Analysis
 * Rank Based Recommendations
 * User-User Based Collaborative Filtering
 * Content Based Recommendations
 * Matrix Factorization

## Built With

* Pandas – For data manipulation
* NumPy – For numerical operations
* Matplotlib & Seaborn – For visualizations
* Scikit-learn – For machine learning and clustering
* NLTK – For natural language processing
* Jupyter Notebook – Interactive development

## License

[License](LICENSE.txt)
