# ATS Resume Analyzer

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![YOLO11](https://img.shields.io/badge/YOLO11-111F68?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

An applicant tracking system that reads resumes as PDFs or images, finds their sections, extracts the text, predicts the best-fitting job category, and scores the resume against the keywords of a chosen field.

![Project flow](img/NLP%20-%20Task.jpg)

## Features

- **PDF and image resumes:** PDF pages are converted to images, so scanned files work too
- **Section detection:** a fine-tuned YOLO11 model finds the sections of a resume
- **Text extraction:** Florence-2 OCR reads each section
- **Job category prediction:** classifies a resume into one of 25 categories
- **Keyword matching:** lists found and missing keywords for a field, with a match percentage
- **Two interfaces:** a Streamlit app and a FastAPI REST API

## How it works

```mermaid
flowchart LR
    A[PDF or image] --> B[Page images]
    B --> C[YOLO11<br/>section detection]
    C --> D[Florence-2 OCR]
    D --> E[Text cleaning]
    E --> F[TF-IDF + KNN<br/>job category]
    E --> G[Keyword matching<br/>match percentage]
```

## Model performance

| Model | Task | Result |
|---|---|---|
| One-vs-rest KNN on TF-IDF | Job category, 25 classes | 82% test accuracy, 89% on training data |
| YOLO11s, 50 epochs | Section detection | mAP50 0.68, precision 0.72, recall 0.65 |

Figures come from the saved outputs of the notebooks in `models/`.

## Getting started

Requires Python 3.11 or later and an internet connection, because OCR runs through the [VisionAgent](https://github.com/landing-ai/vision-agent) service.

```bash
git clone https://github.com/sherif-mohamed8/ATS--NLP--project.git
cd ATS--NLP--project
pip install -r requirements.txt scikit-learn
```

Set your own VisionAgent API key before starting the app:

```bash
export VISION_AGENT_API_KEY="your_key_here"       # Linux and macOS
$env:VISION_AGENT_API_KEY = "your_key_here"       # Windows PowerShell
```

The section detection notebook also needs `ROBOFLOW_API_KEY` to download its dataset.

**Streamlit app** at `http://localhost:8501`:

```bash
streamlit run gui.py
```

**REST API** at `http://127.0.0.1:8000`, with interactive docs at `/docs`:

```bash
uvicorn main:app --reload
```

> Resume images are sent to an external OCR service. Only process resumes you have permission to use.

## API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/predict` | Predicts the job category of each uploaded resume |
| `POST` | `/match?keyword=<field>` | Scores each resume against a field's keywords |

```bash
curl -X POST "http://127.0.0.1:8000/predict" \
  -F "files_data=@your_resume.pdf;type=application/pdf"

curl -X POST "http://127.0.0.1:8000/match?keyword=Data%20Science" \
  -F "files_data=@your_resume.pdf;type=application/pdf"
```

`keyword` must be one of the categories below, spelled the same way.

<details>
<summary><b>Supported job categories (25)</b></summary>

Advocate, Arts, Automation Testing, Blockchain, Business Analyst, Civil Engineer, Data Science, Database, DevOps Engineer, DotNet Developer, ETL Developer, Electrical Engineering, HR, Hadoop, Health and fitness, Java Developer, Mechanical Engineer, Network Security Engineer, Operations Manager, PMO, Python Developer, SAP Developer, Sales, Testing, Web Designing

</details>

## Project structure

```
├── main.py                     # FastAPI application
├── gui.py                      # Streamlit application
├── src/
│   ├── OCR/ocr_detection.py    # PDF conversion, section detection and OCR
│   ├── ML/detections.py        # Job category prediction
│   ├── Matching/matching.py    # Keyword matching
│   └── utils/                  # Text cleaning, keyword lists and class labels
├── models/
│   ├── ML/                     # Classifier, vectorizer and training notebook
│   └── OD/                     # YOLO11 weights and training notebook
├── img/                        # Project flow diagram
└── requirements.txt
```

## Team

- **Sherif Mohamed**: [GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8)
- **Osama Abo-Bakr**: [GitHub](https://github.com/Osama-Abo-Bakr) · [LinkedIn](https://www.linkedin.com/in/osama-abo-bakr-293614259)
- **Ahmed Noshy**: [GitHub](https://github.com/NASO7Y) · [LinkedIn](https://www.linkedin.com/in/nos7y/)
- **Abdullah Abas**
- **Youssef Hossam**

The project was first published at [Osama-Abo-Bakr/ATS--NLP--project](https://github.com/Osama-Abo-Bakr/ATS--NLP--project).

## Contact

**Sherif Mohamed**, AI Engineer

[GitHub](https://github.com/sherif-mohamed8) · [LinkedIn](https://www.linkedin.com/in/sherif-mohamed8) · [Portfolio](https://sherif-mohamed-ai.vercel.app/) · [sherif.mohamed82004@gmail.com](mailto:sherif.mohamed82004@gmail.com)

## License

MIT, as stated in the original project.
