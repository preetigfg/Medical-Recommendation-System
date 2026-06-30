# Personalized Medical Recommendation System with Machine Learning

A cutting-edge, machine learning-powered health platform designed to predict potential diseases based on user-inputted symptoms. Going beyond standard classification, the system acts as a complete healthcare recommendation engine, providing detailed disease descriptions, localized precautions, tailored medications, specific workout plans, and customized dietary advice.

---

## Features
* **Multi-Class Disease Prediction:** Analyzes combinations of up to 132 distinct symptoms to accurately classify 41 different diseases.
* **Comprehensive Recommendation Engine:** Instantly fetches and correlates clinical profiles for predicted conditions, including:
    * Detailed disease descriptions.
    * Step-by-step health precautions.
    * Commonly prescribed medical options.
    * Tailored workout and lifestyle routines.
    * Curated dietary suggestions (e.g., probiotics, specific food inclusions/exclusions).
* **Model Persistence:** Features pre-trained model serialization using `pickle` for efficient, zero-overhead deployment and inference.

---

## Dataset & System Architecture

The core pipeline is trained on structured, multi-class medical datasets containing over 4,900 patient instances.

### Data Dimensions
* **Features (`X`):** 132 binary indicators representing individual symptoms (e.g., `itching`, `continuous_sneezing`, `joint_pain`).
* **Target Labels (`y`):** Categorical text variables mapped to 41 distinct conditions (e.g., `Fungal infection`, `Malaria`, `GERD`).

### Workflow Pipeline
1.  **Data Preprocessing:** Target categorical strings are numericalized using `LabelEncoder`.
2.  **Validation Strategy:** The dataset is split into a 70% Training set and a 30% Test set.
3.  **Model Evaluation:** Five distinct machine learning models were trained and benchmarked:
    * Support Vector Classifier (Linear SVC) — *Selected for Production*
    * Random Forest Classifier
    * Gradient Boosting Classifier
    * K-Neighbors Classifier (KNN)
    * Multinomial Naive Bayes (NB)
4.  **Inference:** User text strings are transformed into a clean 2D binary vector matching the trained feature indices to generate predictions.

---

##  Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/medical-recommendation-system.git](https://github.com/your-username/medical-recommendation-system.git)
   cd medical-recommendation-system
