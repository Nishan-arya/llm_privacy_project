# LLM Privacy Leakage Project

## Project Overview
This project studies **LLM privacy leakage and anonymization defenses**. The research focuses on identifying how sensitive information can be extracted from Large Language Models and developing defense mechanisms through dataset sanitization and differential privacy techniques.

## Team Roles
- **Attacker**: Focused on developing and testing attack models to extract private data.
- **Defender**: Focused on developing sanitization tools and anonymization defenses.
- **Researcher/Evaluator**: Focused on training models and evaluating the effectiveness of defenses.

## Repository Structure
```text
llm_privacy_project
│
├── data
│   ├── raw           # Unprocessed datasets (sensitive)
│   └── sanitized     # Cleaned datasets for training
│
├── attacker
│   └── attack_model.py      # Scripts for simulating attacks
│
├── defender
│   └── sanitize_dataset.py  # Scripts for data anonymization
│
├── training
│   └── train_model.ipynb    # Google Colab notebook for experiments
│
├── evaluation
│   └── evaluate_leakage.py  # Scripts for leakage assessment
│
├── docs              # Project documentation
│
└── report            # Academic reports
    └── latex         # LaTeX source files
```

## Environment Setup
1. **GitHub**: Collaborative development is done via this repository.
2. **Google Drive**: Datasets, models, and results are stored in the shared `LLM_PRIVACY_PROJECT` folder.
3. **Google Colab**: Use the `training/train_model.ipynb` notebook for training. It includes cells to:
   - Mount Google Drive
   - Install required dependencies (`transformers`, `datasets`, `presidio`, etc.)
   - Access project files via `PROJECT_ROOT`.

### Quick Start (Colab)
1. Open `training/train_model.ipynb` in Google Colab.
2. Run the first three cells to mount Drive and install requirements.
3. Ensure you have access to the `LLM_PRIVACY_PROJECT` folder in your Drive.
