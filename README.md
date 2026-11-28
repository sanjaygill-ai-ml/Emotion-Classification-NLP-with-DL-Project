<div align="center">

# 🎭 Emotion Classification with Deep Learning

### Detect human emotions from text using a Bidirectional GRU, served through a FastAPI web app

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open_App-brightgreen?style=for-the-badge)](https://emotion-classification-nlp-with-dl.onrender.com)

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Accuracy](https://img.shields.io/badge/Test_Accuracy-92.1%25-success)

**🔗 Live App: [emotion-classification-nlp-with-dl.onrender.com](https://emotion-classification-nlp-with-dl.onrender.com)**
**📖 API Docs: [/docs](https://emotion-classification-nlp-with-dl.onrender.com/docs)**

</div>

---

## 📌 About the Project

This project classifies a sentence into one of **6 emotions**:

| 😢 Sadness | 😄 Joy | ❤️ Love | 😠 Anger | 😨 Fear | 😲 Surprise |
|:---:|:---:|:---:|:---:|:---:|:---:|

I first compared plain **RNN, LSTM and GRU** models, then built an advanced **stacked Bidirectional GRU** that reached **92.1% test accuracy**. The trained model is deployed as a REST API with a simple web interface where anyone can type a sentence and see the predicted emotion with confidence scores.

> ⚠️ The app is hosted on Render's free plan. If it has been idle, the first load can take 30 to 60 seconds while the server wakes up.

---

## ✨ Features

- 🧠 Deep learning model (Bidirectional GRU) trained on 16,000 labelled sentences
- 📊 Returns the predicted emotion **and** probabilities for all 6 emotions
- 🌐 Clean web UI built with HTML, CSS and JavaScript
- ⚡ Fast REST API built with FastAPI, with auto-generated Swagger docs
- 🩺 Health check endpoint to verify the model is loaded
- ☁️ Deployed on Render with automatic deploys from GitHub

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Data | NumPy, Pandas, Hugging Face Datasets |
| NLP | Keras Tokenizer, Padded Sequences |
| Deep Learning | TensorFlow / Keras (Embedding, Bidirectional GRU) |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render, GitHub |

---

## 📚 Dataset

- **Source:** [`dair-ai/emotion`](https://huggingface.co/datasets/dair-ai/emotion) on Hugging Face
- **Classes:** sadness, joy, love, anger, fear, surprise
- Class imbalance handled using **balanced class weights**

---

## 🧪 Model Comparison

I trained 4 models to find the best architecture:

| Model | Test Accuracy |
|---|:---:|
| Simple RNN | 26.5% |
| LSTM | 34.0% |
| GRU | 28.9% |
| **Bidirectional GRU (final)** | **92.1%** 🏆 |

**Final architecture:**

```
Embedding (10,000 words, 300 dim)
   ↓
Bidirectional GRU (128 units, return sequences)
   ↓
Dropout (0.5)
   ↓
Bidirectional GRU (64 units)
   ↓
Dropout (0.5)
   ↓
Dense (6 units, softmax)
```

**Training setup:** Adam optimizer, sparse categorical crossentropy, batch size 32, early stopping (patience 3), max sequence length 50.

---

## 🔄 Workflow

```
Raw text → Preprocessing → Tokenizer → Padding → BiGRU Model → Emotion + Probabilities
```

1. Convert text to lowercase
2. Remove apostrophes and special characters
3. Tokenize and pad to length 50
4. Predict with the BiGRU model
5. Return the top emotion with all probabilities

---

## 📁 Project Structure

```
Emotion-Classification-NLP-with-DL-Project/
│
├── Artifacts/
│   ├── BiGRU_Model.keras      # Trained model
│   └── tokenizer.pkl          # Fitted tokenizer
│
├── static/
│   ├── index.html             # Web UI
│   ├── style.css              # Styling
│   └── script.js              # Frontend logic
│
├── final_clean (1).ipynb      # Training and evaluation notebook
├── main.py                    # FastAPI application
├── requirements.txt           # Dependencies
└── README.md
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Web interface |
| `GET` | `/health` | Server and model status |
| `POST` | `/predict` | Predict emotion from text |
| `GET` | `/docs` | Interactive Swagger docs |

**Example request**

```bash
curl -X POST "https://emotion-classification-nlp-with-dl.onrender.com/predict" \
     -H "Content-Type: application/json" \
     -d '{"text": "I feel so happy and excited"}'
```

**Example response**

```json
{
  "text": "I feel so happy and excited",
  "predicted_emotion": "joy",
  "confidence": 0.97,
  "all_probabilites": {
    "sadness": 0.00,
    "joy": 0.97,
    "love": 0.01,
    "anger": 0.00,
    "fear": 0.01,
    "surprise": 0.01
  }
}
```

*(Values above are illustrative.)*

---

## 🚀 Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/sanjaygill-ai-ml/Emotion-Classification-NLP-with-DL-Project.git
cd Emotion-Classification-NLP-with-DL-Project

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Mac / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the server
uvicorn main:app --reload
```

Then open **http://127.0.0.1:8000** in your browser.

---

## ⚠️ Limitations

- Trained on short English sentences, so long paragraphs or other languages may give weaker results
- The dataset is imbalanced (joy and sadness have far more samples than surprise), which can affect minority classes
- Sarcasm and mixed emotions are hard for the model to detect

---

## 🔮 Future Improvements

- [ ] Try transformer models such as BERT or DistilBERT
- [ ] Add a confidence bar chart in the UI
- [ ] Support more emotion categories
- [ ] Add Docker support

---

## 👨‍💻 Author

**Sanjay**
BCA Student | Data Science, ML and Deep Learning | AI Project Builder

[![GitHub](https://img.shields.io/badge/GitHub-sanjaygill--ai--ml-181717?logo=github)](https://github.com/sanjaygill-ai-ml)

---

<div align="center">

⭐ If you like this project, please give it a star! ⭐

</div>
