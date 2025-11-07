# Emotion-Detection-from-Text
A fine-tuned DistilRoBERTa model detects emotional tone (sadness, joy, anger, fear, etc.) in any user-provided text input. It’s dynamic, dataset-ready, and visually interpretable.

Emotion Detection from Text is a Natural Language Processing (NLP) project that predicts human emotions — such as **joy**, **sadness**, **anger**, and **fear** — from sentences, tweets, or messages using a fine-tuned Transformer model.  

---

##  Why I Designed This

I’ve always been fascinated by how AI can interpret human language, not just by what we say but by *how* we feel.  
Seeing AI systems capable of detecting emotions from text truly inspired me to explore the space hands-on.  
So, I designed this project to **understand the intuition behind emotion detection models**, gain **practical experience with Hugging Face Transformers**, and create something that connects **AI with emotional intelligence** — one of the most human aspects of communication.

This project reflects my enthusiasm for bridging the gap between **technical learning** and **human-centered AI design**.

---

##  Project Overview

This Colab-based project uses the **DistilRoBERTa emotion classification model** (`j-hartmann/emotion-english-distilroberta-base`) to detect emotions dynamically.  
It allows users to:
- Type any custom sentence directly for instant emotion detection  
- Upload text files for batch analysis  
- Explore sample datasets to visualize emotion trends  
- (Optionally) use a **Gradio web app interface** for real-time, interactive demos  
- View emotion probabilities with clean visualizations  

---

##  How to Run

1. Open the Colab notebook:  
   ```bash
   Emotion_Detection_from_Text.ipynb
   ## How to Run and Test

Run all cells in the Colab notebook sequentially.  
Once the environment is ready, choose one of the following modes to test the model:

1. **Type your own text** — for example, “I feel so lonely today.”
2. **Upload a `.txt` file** — to perform batch analysis on multiple sentences.
3. **Run the sample dataset demo** — to view predefined examples.

After execution, the model will display the detected emotions with corresponding confidence scores, along with visual charts for better interpretability.

---

## Example Output

**Input Text:**  
I don’t want to talk to anyone. I feel so lonely.

**Predicted Emotion:**  
sadness (0.98)

| Emotion | Confidence |
|----------|-------------|
| sadness  | 0.98 |
| neutral  | 0.004 |
| fear     | 0.002 |
| others   | ... |

---

## Screenshot

![Emotion Detection Demo](./emotion_demo.png)  
*(Replace the filename with your actual screenshot image.)*

---

## Technology Stack

- Python 3.12  
- Hugging Face Transformers  
- PyTorch  
- Matplotlib  
- Gradio (optional)

---

## Key Highlights

- Built using Transformer architecture for accurate multi-emotion classification.  
- Compact and efficient model suitable for CPU-based execution on Colab.  
- Accepts dynamic, free-form text inputs and returns detailed probability scores.  
- Provides clear visual feedback through emotion distribution plots.  
- Demonstrates the connection between artificial intelligence and human emotion understanding.

---

## Author

**Sree Tejomayi Yasaswini Tatikonda**  
Graduate Student, Department of Computer Science  
Iowa State University  

