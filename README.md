# Multimodal emotion classification

An exploratory Gradio application demonstrating two independent emotion classifiers: fine-tuned BERT for text and DeepFace for facial-expression images. The interface displays each prediction separately and visualizes facial-expression scores.

[Demo on Hugging Face Spaces](https://huggingface.co/spaces/sshweta13/Multimodal_Emotion_Classifier) · [BERT training project](https://github.com/sshweta13/Bert-Emotion-Training) · [Portfolio](https://shwetasingh.dev)

## What it demonstrates

- Text tokenization and inference with a fine-tuned BERT checkpoint.
- Facial-expression classification with DeepFace.
- A Gradio interface for text and camera/image inputs with a facial-score chart.

This is an educational prototype, not a clinically validated emotion detector or a fused multimodal model. Scores are model outputs, not evidence of a person's internal emotional state.

## Repository structure

| File | Purpose |
|---|---|
| `app.py` | Model loading, individual inference functions and Gradio interface |
| `requirements.txt` | Original dependency list |
| `assets/demo.png` | Example interface screenshot |

## Local setup

Use an isolated Python environment with versions compatible with the original requirements. Obtain a trusted compatible BERT checkpoint, confirm its class-index mapping matches the app, and place it beside `app.py` as `BERT_ft_epoch1.model`. Do not load untrusted checkpoints.

```bash
python -m venv .venv
# Activate this environment for your operating system.
python -m pip install -r requirements.txt
python app.py
```

Open the local URL Gradio prints. The original dependency versions may require updates for newer environments; the app has not been revalidated against every current library version.

## Example interface

![Example Gradio interface](assets/demo.png)

## Limitations and next steps

- Validate the training checkpoint's label mapping before deployment.
- Evaluate per-class precision, recall and confusion matrices instead of assuming confidence represents accuracy.
- Review face detection, temporary-image cleanup and consenting camera use before any production deployment.
- Keep text and facial predictions distinct unless an explicitly evaluated fusion method is introduced.

See my [professional portfolio](https://shwetasingh.dev) for research and analytics projects.
