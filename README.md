Cosmetic Packaging Feedback Analysis

This project is a **text mining and NLP pipeline** for analyzing open-ended survey responses, interviews, and customer feedback.
It combines **unsupervised clustering**, **frequency analysis**, and **thematic keyword detection** to extract insights about **cosmetic packaging, sustainability, and user experience**.

---

##  Features

*  **Preprocessing**:

  * Text cleaning (non-ASCII removal, punctuation removal)
  * Stopword removal (customizable)
  * Word stemming

*  **Clustering & Topic Discovery**:

  * K-Means clustering with **Elbow Method (KneeLocator)** to find the optimal number of clusters
  * TF-IDF and Bag-of-Words vectorization

*  **Visualization**:

  * Word Clouds for top cluster keywords
  * Frequency plots of most common words

*  **Keyword-Based Context Detection**:

  * Suggestions for Improvement
  * Circular Economy & Recyclability
  * Evaluation Factors for Cosmetic Packaging
  * Return Conditions
  * User Experience

*  **Structured Thematic Analysis**:

  * Automatically classifies text into themes & sub-themes
  * Reports counts + example sentences



##  Use Cases

* Market research on **cosmetic packaging**
* Analyzing **survey responses** and customer reviews
* **Sustainability studies** (reusability, recyclability, circular economy)
* Academic **qualitative research**
* Product **design improvement insights**



##  Tech Stack

* **Python 3.x**
* [scikit-learn](https://scikit-learn.org/) – clustering, vectorization
* [NLTK](https://www.nltk.org/) – stopwords, stemming
* [spaCy](https://spacy.io/) – NLP and sentence parsing
* [matplotlib](https://matplotlib.org/) – visualization
* [WordCloud](https://github.com/amueller/word_cloud) – word cloud generation

---

##  Installation

Clone this repository:

```bash
git clone https://github.com/yourusername/cosmetic-packaging-feedback-analysis.git
cd cosmetic-packaging-feedback-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download NLTK stopwords (first run only):

```python
import nltk
nltk.download('stopwords')
```

---

##  Usage

1. Place your text file in the project folder (e.g., `TEST.txt`).
2. Update the `file_path` in the scripts with your file location.
3. Run the main script:

   ```bash
   python analysis.py
   ```

### Example Outputs:

* **Elbow Method Plot** → shows optimal number of clusters.
* **Word Clouds** → visualize top words for each cluster.
* **Frequency Bar Chart** → top 20 most frequent words.
* **Keyword Analysis** → sentences containing relevant keywords.
* **Thematic Report** → categorized results with counts and sample sentences.


