🏥 AI Medical Prescription Verification System


An intelligent web application built with **Streamlit** and **IBM Granite NLP** that verifies medical prescriptions for drug interactions, dosage accuracy, and contraindications — helping healthcare professionals make safer prescribing decisions.


🚀 Features

- 🧠 NLP-Powered Drug Extraction — Automatically extracts drug names, dosages, and frequencies from unstructured prescription text
- 🔄 Drug Interaction Detection — Identifies potential interactions between multiple medications with severity ratings (Low / Moderate / High / Severe)
- 💊 Age-Specific Dosage Calculator — Recommends adjusted dosages for pediatric (<18) and elderly (65+) patients
- ⚠️ Contraindication Checker — Flags medications that conflict with the patient's existing medical conditions
- 🔁 Alternative Medication Finder — Suggests safer drug alternatives when interactions or contraindications are detected
- 📊 Visual Dashboard — Interactive analysis results with color-coded severity indicators
- 🗂️ Drug Database Browser — Browse built-in drug information including indications, side effects, and max dosages


🛠️ Tech Stack

| Layer               | Technology |

| Frontend & Backend  | Python, Streamlit |

| NLP Processing      | IBM Granite (via HuggingFace Transformers) |

| Data Visualization  | Plotly Express, Plotly Graph Objects |

| Data Handling       | Pandas, NumPy |

| Drug Logic          | Custom DrugDatabase, PrescriptionVerifier classes |


 📁 Project Structure

prescription-verifier/

├── app.py                  # Main Streamlit application

├── requirements.txt        # Python dependencies

└── README.md               # Project documentation


⚙️ Setup & Installation

Prerequisites
- Python 3.8+
- pip

1. Clone the repository
```bash
git clone https://github.com/your-username/prescription-verifier.git
cd prescription-verifier
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the application
```bash
streamlit run app.py
```

Visit `http://localhost:8501` in your browser.


📦 Requirements

Create a `requirements.txt` with the following:

```
streamlit
pandas
numpy
requests
plotly
transformers
torch
```


📖 How to Use

Option 1 — Manual Drug Entry
1. Enter patient details (age, weight, gender)
2. Add medical conditions and known allergies
3. Manually add each drug with dosage and frequency
4. Click **Analyze Prescription**

Option 2 — Text Analysis (NLP)
1. Paste a prescription or clinical note into the text box
2. Click **Extract Drug Information** — the system auto-identifies drugs
3. Review extracted medications
4. Click **Analyze Prescription**


🙋‍♀️ Author

Afrah R

B.Tech Computer Science and Business Systems student
