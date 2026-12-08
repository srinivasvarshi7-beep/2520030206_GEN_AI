# TF-IDF Document Vectorization

## 1. Aim
To understand TF-IDF (Term Frequency-Inverse Document Frequency) and convert text documents into numerical vectors using Python.

## 2. Technologies Used
- Python
- Google Colab
- Scikit-learn
- NumPy

## 3. Project Files
- `TF_IDF.ipynb` – Notebook containing the TF-IDF implementation
- `README.md` – Project documentation

## 4. Experiment Details
In this experiment, five sample documents related to machine learning, artificial intelligence, Python, and neural networks were used.

The `TfidfVectorizer` from Scikit-learn was used to:
1. Create a TF-IDF vectorizer.
2. Convert the documents into numerical vectors.
3. Display the vocabulary.
4. Generate and display the TF-IDF matrix.
5. Display the vector representation of each document.

## 5. Execution Steps
1. Open `TF_IDF.ipynb` in Google Colab.
2. Run the installation cell to install the required libraries.
3. Import `TfidfVectorizer` from Scikit-learn.
4. Create the sample documents.
5. Apply TF-IDF vectorization.
6. Execute the remaining cells to view the vocabulary and vectors.

## 6. Observed Results
- Five sample documents were processed.
- A vocabulary containing 18 unique terms was generated.
- Each document was converted into a numerical vector.
- The TF-IDF matrix was successfully displayed.

## 7. What I Understood
- TF-IDF converts text into numerical representations.
- Term Frequency measures how often a word appears in a document.
- Inverse Document Frequency helps identify words that are more useful for distinguishing documents.
- TF-IDF can be used in information retrieval and text analysis.

## 8. Result
Successfully implemented TF-IDF vectorization and generated numerical representations for the given documents.

## 9. Conclusion
This experiment helped me understand how TF-IDF identifies the importance of words in documents and converts text data into numerical form for machine learning applications.
