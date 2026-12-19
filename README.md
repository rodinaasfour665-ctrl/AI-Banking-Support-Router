# Floosak 3andena — AI Banking Support Router

**Understand the question. Identify the intent. Route to the right team.**

Floosak 3andena is an NLP-powered banking support web app that classifies English customer inquiries into banking intents and suggests the appropriate support department. It combines a pretrained **MiniLM sentence encoder** with a **Logistic Regression** classifier, presented through a custom **Streamlit** interface.

![Floosak 3andena interface](assets/bank.webp)

## Features

- **Intent Studio:** classify customer messages and view the predicted intent, estimated probability, and department.
- **Routing Map:** explore intent-to-department assignments.
- **Model Insights:** see the selected model, comparison information, and routing threshold.
- **History:** review session predictions and export the history as CSV.
- **Safer routing:** requests below the confidence threshold go to **Manual Review Required**; sensitive-input checks are included.

## How It Works

`Customer query → Text encoding (MiniLM) → Intent classification → Confidence check → Department / Manual review`

The project uses the **BANKING77** dataset (77 banking intents). The Jupyter notebook includes the training and evaluation workflow; the Streamlit app loads the trained model from `banking_intent_router.joblib`.

## Run Locally

**Requirements:** Python 3.11, internet access for the initial pretrained encoder download, and the files in this repository.

```bash
# 1. Clone and open the project
git clone https://github.com/YOUR_USERNAME/Floosak-3andena.git
cd Floosak-3andena

# 2. Create and activate a virtual environment (Windows)
py -3.11 -m venv .venv
.venv\Scripts\activate

# 3. Install dependencies
python -m pip install -r requirements.txt

# 4. Start the application
python -m streamlit run app.py
```

The app opens in your browser, usually at **http://localhost:8501**. On the first prediction, MiniLM may be downloaded automatically; later runs can reuse the cached model.

> If you downloaded the project as a ZIP, extract it, open a terminal in the folder containing `app.py`, and start from step 2. No retraining is required because the repository includes the trained classifier.

## Project Files

```text
Floosak-3andena/
├── app.py                             # Streamlit interface and inference
├── assets/bank.webp                   # UI visual asset
├── banking_data/                      # BANKING77 train/test data and labels
├── banking_intent_router.joblib       # Saved trained classifier and config
├── banking_support_intent_router.ipynb # NLP training and evaluation
├── requirements.txt                   # Project dependencies
└── requirements-ui.txt                # Minimal Streamlit dependencies
```

## Tech Stack

**Python · Streamlit · NLP · Sentence Transformers (MiniLM) · Scikit-learn · NLTK · Pandas**

**Dataset:** [PolyAI BANKING77](https://github.com/PolyAI-LDN/task-specific-datasets) (CC BY 4.0).

**Note:** This is an educational intent-routing prototype, not a banking transaction service. Prediction probabilities are estimates, and uncertain requests require human review. Do not enter passwords, PINs, or personal banking identifiers.
