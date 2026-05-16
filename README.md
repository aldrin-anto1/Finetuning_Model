# LLM Fine-Tuning Project: Tesla Q&A

This project demonstrates how to fine-tune a lightweight open-source Large Language Model (LLM) on a custom Tesla question-answer dataset.

The goal is to show that:

1. The base model does not answer Tesla-specific questions accurately.
2. After fine-tuning on a custom dataset, the model provides correct answers.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- PEFT (LoRA / QLoRA)
- TRL
- Datasets
- bitsandbytes
- Google Colab

## Project Structure

```text
llm-finetuning-project/
│
├── data/
│   └── tesla_qa.json
│
├── notebooks/
│   └── llm_finetuning_project.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore