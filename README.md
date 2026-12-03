# Student Dropout Risk Predictor

An educational Streamlit application that estimates student dropout, enrollment or graduation outcomes using a saved classifier and preprocessing scaler.

[Try the Streamlit application](https://student-dropout-predictor-zrxsfxmbifcja6thbbf5dg.streamlit.app) · [Developer portfolio](https://rupalagudihaneef.github.io/haneefrupalagudi.github.io/)

## Project overview

| Item | Details |
| --- | --- |
| Reported dataset | 4,424 student records |
| Reported feature count | 35 |
| Reported model | XGBoost classifier |
| Reported accuracy | 77.4% (not independently reproduced) |
| Interface | Streamlit |

## Actual repository structure

```text
student-dropout-predictor/
├── .devcontainer/
├── app.py
├── columns.json
├── dropout_model.pkl
├── scaler.pkl
├── requirements.txt
└── README.md
```

The original training dataset, training script and evaluation notebook are not currently included. The repository contains the inference application and saved artifacts; the training results cannot be reproduced from these files alone.

## Run locally

```bash
git clone https://github.com/RupalagudiHaneef/student-dropout-predictor.git
cd student-dropout-predictor
python -m venv .venv
```

Activate with `.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on macOS/Linux.

```bash
pip install -r requirements.txt
streamlit run app.py
```

Only load trusted serialized model artifacts: untrusted pickle/joblib files can execute code. Saved models may require the same dependency versions used during training.

## Inference workflow

1. Collect selected student inputs in the Streamlit interface.
2. Convert grades from a 100-point to a 20-point scale.
3. Construct the feature vector from columns.json; unprovided features are filled with zero.
4. Apply the saved scaler and classifier.
5. Display the predicted category and model probability estimates.

## Limitations and responsible use

- Use fictional student names and identifiers when exploring the demo; do not enter real student records.
- Zero-filled missing features may differ from the training distribution.
- Model scores are not necessarily calibrated probabilities. Fairness, generalization and probability calibration have not been established here.
- The reported accuracy cannot be verified from the current repository alone.
- Academic benchmark labels are demonstration heuristics, not validated thresholds for intervention.
- Do not use predictions as the basis for admissions, grading or other consequential decisions.

## Future improvements

Restore the original training notebook, document data provenance and preprocessing, pin compatible package versions, and evaluate class-wise metrics, calibration and fairness.

## Author

Haneef Rupalagudi · [GitHub](https://github.com/RupalagudiHaneef) · [LinkedIn](https://www.linkedin.com/in/haneef-rupalagudi-573b2b262/)
