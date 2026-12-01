# Week 8 – Generative AI Programming Practical

## Title
Implement Scaled Dot-Product Attention and Multi-Head Attention from Scratch Using PyTorch.

## Objective
To implement Scaled Dot-Product Attention and Multi-Head Attention using PyTorch and understand how attention mechanisms work in Generative AI.

## Technologies Used
- Python
- PyTorch
- Math

## Project Structure
```text
week8/
│
├── main.py
├── requirements.txt
└── README.md
```

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Execution

Run the Python program:

```bash
python main.py
```

## Concepts Implemented

1. Scaled Dot-Product Attention
2. Query, Key and Value generation
3. Attention score calculation
4. Softmax attention weights
5. Causal masking
6. Multi-Head Attention
7. Combining attention heads
8. Final output projection

## Expected Output

The program displays:

- Query, Key and Value shapes
- Attention weights
- Attention output
- Multi-Head Attention weights shape
- Final output shape

## Output Shapes

| Component | Shape |
|---|---|
| Query | (1, 3, 4) |
| Key | (1, 3, 4) |
| Value | (1, 3, 4) |
| Scaled Attention Output | (1, 3, 4) |
| Multi-Head Input | (1, 3, 8) |
| Attention Weights | (1, 2, 3, 3) |
| Multi-Head Output | (1, 3, 8) |

## Result

Successfully implemented and executed Scaled Dot-Product Attention and Multi-Head Attention using PyTorch.