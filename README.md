## Fatima Kashif

I'm a final-year Computer Science student at FAST-NUCES (graduating 2027), focused on NLP, LLM agents and retrieval-augmented generation.

Most of my work sits between building models and checking that they actually work: fine-tuning and serving transformer models, writing evaluations that hold up to scrutiny, and making results reproducible in CI. I'm looking for roles in applied ML and NLP engineering.

### Selected projects

**[ClinicalNER](https://github.com/quicklearner404/ClinicalNER)**

Extracts drugs and diseases from clinical text on ordinary CPUs. I fine-tuned DistilRoBERTa on BC5CDR (F1 0.857) and exported it to INT8 ONNX, making it 3.8× faster per sentence and 4× smaller with no loss in accuracy. It's served with FastAPI and Docker, and CI tests the published model end to end.

**[GitShield](https://github.com/Aneezakiran07/GITSHEILD)** · [live demo](https://gitsheild.streamlit.app/)

Tells real leaked credentials apart from the false alarms secret scanners raise, using the context around each flagged line. Built with Aneeza Kiran on Samsung's CredData (66,291 labelled lines from 335 repositories). I built the features, the exploratory analysis, the baseline comparison and the pre-commit hook. On 67 repositories held out from training, the XGBoost model finds 92.9% of real secrets at 85.7% precision (F1 0.891, against 0.369 for a regex scanner); through the hook, which has to find the value itself, F1 is 0.704.

**[ResuMate](https://github.com/quicklearner404/ResuMate-nlp)** · [live demo](https://resumate-nlp-xog54tmzkmdswhloiun2bn.streamlit.app/)

A resume parser and job matcher combining a DistilBERT NER model with rule-based extraction. While cleaning up this team project, I found that its original evaluation reported 100% precision by construction. I rebuilt the scoring and fixed two post-processing bugs it uncovered, raising exact-match F1 from 58.8% to 67.1%. CI recomputes the results on every change.

**[Research Compass AI](https://github.com/quicklearner404/research-compassAI)**

A research assistant built on a tool-calling agent that searches arXiv, GitHub and the web. It checks that every cited link came from a tool result, and includes an offline benchmark that shows where its query routing fails. Built with FastAPI and React, with 67 tests.

### Open source

[Tuttle](https://github.com/tuttle-dev/tuttle), an open-source time and money management app for freelancers: added tooltips explaining the dashboard's KPI metrics ([#384](https://github.com/tuttle-dev/tuttle/pull/384), merged).

### Tools

Python, PyTorch, Hugging Face Transformers, ONNX Runtime, spaCy, scikit-learn, XGBoost, SHAP, FastAPI, Streamlit, Docker, GitHub Actions, SQL, Java, TypeScript

### Links

[Hugging Face](https://huggingface.co/quicklearner404)

[LinkedIn](https://www.linkedin.com/in/fatima-kashif-391410296/)

