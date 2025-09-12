
** LogSentinel - A Hybrid Log Classification System **

This project introduces a hybrid framework for log classification, designed to tackle diverse log data scenarios ranging from highly structured to ambiguous. By combining multiple classification strategies, the framework ensures adaptability, accuracy, and robustness when working with both labeled and unlabeled log messages.

** Core Classification Strategies **

1. Regex-Based Matching

Best suited for repetitive, predictable, and structured log patterns.
Relies on pre-defined rules to quickly identify categories without requiring model training.

2. Sentence Transformer + Logistic Regression

Applied when logs are more complex but sufficient training data is available.
Sentence Transformers generate embeddings from text, and Logistic Regression acts as the classifier to map embeddings to labels.

3. Large Language Models (LLMs)

Effective for irregular or ambiguous logs where annotated data is limited.
Serves as a complementary fallback for cases beyond regex or machine-learning capabilities.

![architecture](resources/Archi.jpg)

---

** Folder Structure **

1.training/

Houses scripts for preparing data, training Sentence Transformer embeddings, and fitting the Logistic Regression classifier.
Also contains the implementation for regex-based rule classification.

2.models/

Stores all saved artifacts such as transformer embeddings, the Logistic Regression model, and regex rule files.

3.resources/

Contains supporting resources like sample input CSVs, generated output files, and reference images.

4.Root Directory/

Holds the FastAPI backend (server.py) which exposes the classification service through REST API endpoints.



** Setup **

1.Install Dependencies
Ensure Python is available on your system, then install all required libraries:

pip install -r requirements.txt


2.Launch FastAPI Server
Start the service with:

uvicorn server:app --reload


Once running, the API will be available at:

Main endpoint: http://127.0.0.1:8000/

Swagger UI (interactive docs): http://127.0.0.1:8000/docs

ReDoc alternative: http://127.0.0.1:8000/redoc


** Usage **

Upload a CSV file containing logs to the API.

The file must include these columns:

source
log_message

The API will return a processed CSV that contains an extra column:
target_label → the predicted class for each log entry.
