# Sentence Embeddings Using Sentence Transformers

## 1. Aim
To generate numerical embeddings for sentences using a pre-trained Sentence Transformer model.

## 2. Technologies Used
- Python
- Google Colab
- Sentence Transformers
- Hugging Face

## 3. Project Files
- `SentenceTransformers.ipynb` – Notebook containing the sentence embedding implementation
- `README.md` – Project documentation

## 4. Experiment Details
In this experiment, the pre-trained `all-MiniLM-L6-v2` model was used to generate embeddings for five sample sentences.

The program performs the following steps:
1. Loads the pre-trained Sentence Transformer model.
2. Creates five sample sentences related to machine learning, artificial intelligence, Python, and computer science.
3. Generates embeddings using the `model.encode()` method.
4. Displays the number of sentences.
5. Displays the embedding dimensions.
6. Prints the generated embeddings.
7. Displays the first five values of each embedding.

## 5. Execution Steps
1. Open `SentenceTransformers.ipynb` in Google Colab.
2. Run the import cell.
3. Load the `all-MiniLM-L6-v2` model.
4. Create the sample sentences.
5. Execute the embedding generation cell.
6. Observe the embedding dimensions and numerical values.

## 6. Observed Results
- Total number of sentences: 5
- Embedding dimensions: `(5, 384)`
- Each sentence was converted into a 384-dimensional numerical vector.
- The first five values of each embedding were displayed.

## 7. What I Understood
- Sentence Transformers convert sentences into numerical embeddings.
- Embeddings represent the semantic information of sentences.
- Similar meanings can be represented by embeddings that are closer in vector space.
- The `all-MiniLM-L6-v2` model generates 384-dimensional sentence embeddings.
- Sentence embeddings are useful for semantic search, document comparison, and natural language processing tasks.

## 8. Result
Successfully generated 384-dimensional sentence embeddings for five sample sentences using the pre-trained Sentence Transformer model.

## 9. Conclusion
This experiment helped me understand how pre-trained Sentence Transformer models convert sentences into numerical representations that can be used for semantic similarity and other NLP applications.
