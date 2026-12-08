# Document Similarity Using Cosine Similarity

## 1. Aim
To calculate the similarity between a user search query and a set of sample documents using TF-IDF and Cosine Similarity.

## 2. Technologies Used
- Python
- Google Colab
- Scikit-learn
- NumPy

## 3. Project Files
- `CosineSimilarity.ipynb` – Notebook containing the cosine similarity implementation
- `README.md` – Project documentation

## 4. Experiment Details
In this experiment, five sample documents related to Python, Java, machine learning, deep learning, and artificial intelligence were used.

The program performs the following steps:
1. Creates a collection of sample documents.
2. Accepts a search query from the user.
3. Converts the documents into TF-IDF vectors.
4. Converts the search query into a vector.
5. Calculates cosine similarity between the query and each document.
6. Displays similarity scores.
7. Identifies the document with the highest similarity score.

## 5. Execution Steps
1. Open `CosineSimilarity.ipynb` in Google Colab.
2. Run the notebook.
3. Enter a search query when prompted.
4. Observe the similarity scores for all documents.
5. View the most relevant document selected by the program.

## 6. Observed Results
The query used in the experiment was:

`I love AI`

The similarity scores for all five documents were `0.0000`.

The program selected the first document as the most relevant document because all similarity scores were equal.

This happened because the query words did not match the vocabulary terms in the sample documents after text vectorization.

## 7. What I Understood
- Cosine Similarity measures the similarity between two numerical vectors.
- TF-IDF is used to represent documents and queries as vectors.
- A higher cosine similarity score indicates greater similarity.
- A score of zero indicates no shared weighted terms in this TF-IDF representation.
- When all scores are equal, selecting the first document does not mean it is actually the most relevant.

## 8. Result
Successfully implemented document similarity calculation using TF-IDF and Cosine Similarity.

## 9. Conclusion
This experiment helped me understand how search queries can be compared with documents using numerical vectors. It also showed the importance of matching vocabulary when using TF-IDF-based search.
