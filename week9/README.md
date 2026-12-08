
# Week 9 – BERT vs GPT-2 Real Attention Visualization

## 1. Aim

To extract and visualize the actual attention weights of BERT and GPT-2 models using heatmaps and understand the difference between bidirectional and causal attention mechanisms.

## 2. Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- BERT
- GPT-2
- Matplotlib
- Seaborn
- Google Colab

## 3. Project Files

The Week 9 folder contains the following files:

```text
week9/
│
├── week9.ipynb
└── README.md
```

### File Description

- `week9.ipynb` – Contains the Python code for loading models, extracting attention weights, and visualizing attention heatmaps.
- `README.md` – Contains the practical aim, technologies, execution steps, observations, and conclusion.

## 4. Model Details

Two Transformer models are used:

1. **BERT (bert-base-uncased)** – Uses bidirectional attention.
2. **GPT-2 (gpt2)** – Uses causal attention.

The experiment extracts attention weights from the last Transformer layer and visualizes attention head 0.

## 5. Execution Steps

1. Open the notebook in Google Colab.
2. Install the required libraries using pip.
3. Import PyTorch, Matplotlib, Seaborn, and Transformers.
4. Load the BERT and GPT-2 tokenizers and models.
5. Enter a sentence for analysis.
6. Extract the attention weights using `output_attentions=True`.
7. Display the attention tensor shapes.
8. Generate separate heatmaps for BERT and GPT-2.

## 6. Experiment Details

The program performs the following operations:

- Loads the pretrained BERT and GPT-2 models.
- Converts the input sentence into tokens.
- Extracts attention weights from the last Transformer layer.
- Selects attention head 0.
- Displays the attention weights using Seaborn heatmaps.
- Prints classroom observations about the attention mechanisms.

## 7. Observed Results

The experiment successfully loads both models and extracts their attention weights.

For the input sentence:

`AI is changing the world`

BERT tokens:

`[CLS], ai, is, changing, the, world, [SEP]`

GPT-2 tokens:

`AI, Ġis, Ġchanging, Ġthe, Ġworld`

Two heatmaps are generated:

- BERT attention heatmap.
- GPT-2 attention heatmap.

The heatmaps show the attention weights between query tokens and key tokens.

## 8. What I Understood

- Attention helps Transformer models identify relationships between tokens.
- BERT uses bidirectional attention.
- GPT-2 uses causal attention.
- Each attention row contains weights that sum to approximately 1.
- Different attention heads can learn different attention patterns.

## 9. Result

The attention weights of BERT and GPT-2 were successfully extracted and visualized using heatmaps.

## 10. Conclusion

This practical helped me understand the attention mechanism in Transformer models. By comparing BERT and GPT-2, I learned how bidirectional and causal attention differ in processing input tokens.
