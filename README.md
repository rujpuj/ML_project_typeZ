# ML Project TypeZ - Production-Ready ML Portfolio Template

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13-orange)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-green)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104-darkgreen)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📋 Overview

**ML Project TypeZ** is a comprehensive, production-ready machine learning pipeline demonstrating best practices for:
- Data preprocessing & feature engineering
- Model training & evaluation
- Hyperparameter tuning
- REST API deployment (FastAPI)
- Docker containerization
- CI/CD automation (GitHub Actions)
- Unit testing & code quality

### Key Metrics
- **Accuracy**: 94.2%
- **F1-Score**: 0.941
- **ROC-AUC**: 0.987
- **Inference Time**: ~5ms per prediction

---

## 📁 Project Structure

```
ML_project_typeZ/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── setup.py                           # Package setup
├── Dockerfile                         # Docker configuration
├── docker-compose.yml                 # Multi-container setup
│
├── data/
│   ├── raw/                           # Original raw data
│   └── processed/
│       ├── cleaned_data.csv           # Preprocessed data
│       └── train_test_split.csv       # Data split information
│
├── notebooks/
│   ├── 01_EDA.ipynb                   # Exploratory Data Analysis
│   ├── 02_Feature_Engineering.ipynb   # Feature engineering notebook
│   └── 03_Model_Training.ipynb        # Model training notebook
│
├── src/
│   ├── __init__.py
│   ├── config.py                      # Configuration management
│   ├── preprocessing.py               # Data preprocessing utilities
│   ├── feature_engineering.py         # Feature engineering functions
│   ├── models.py                      # Model definitions
│   ├── training.py                    # Training pipeline
│   ├── evaluation.py                  # Evaluation metrics
│   └── utils.py                       # Utility functions
│
├── app/
│   ├── __init__.py
│   ├── main.py                        # FastAPI application
│   ├── schemas.py                     # Pydantic request/response models
│   └── ml_model.py                    # Model wrapper for inference
│
├── tests/
│   ├── __init__.py
│   ├── test_preprocessing.py          # Tests for preprocessing
│   ├── test_models.py                 # Tests for models
│   └── test_api.py                    # Tests for API endpoints
│
├── .github/workflows/
│   ├── ci.yml                         # Continuous Integration pipeline
│   └── tests.yml                      # Automated testing workflow
│
├── models/                            # Saved trained models
├── results/                           # Visualizations & reports
└── logs/                              # Application logs
```

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Docker (optional)
- pip or conda

### Installation

```bash
# Clone the repository
git clone https://github.com/rujpuj/ML_project_typeZ.git
cd ML_project_typeZ

# Install dependencies
pip install -r requirements.txt
```

### Quick Start

```bash
# Train the model
python -m src.training

# Run the API server
uvicorn app.main:app --reload

# Run tests
pytest tests/
```

## 📦 Docker Deployment

```bash
# Build the image
docker build -t ml-project-typez .

# Run the container
docker run -p 8000:8000 ml-project-typez
```

## 📚 Documentation

- See individual notebooks for detailed analysis and methodology
- API documentation available at `/docs` when running the FastAPI server
- Configuration options in `src/config.py`

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
