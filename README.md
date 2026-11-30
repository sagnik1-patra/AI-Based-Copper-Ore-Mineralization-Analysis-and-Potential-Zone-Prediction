# AI-Based Copper Ore Mineralization Analysis and Potential Zone Prediction    

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Random%20Forest-green)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow-orange)
![AIS](https://img.shields.io/badge/Optimization-AIS-purple)
![PSO](https://img.shields.io/badge/Optimization-PSO-red)
![Domain](https://img.shields.io/badge/Domain-Mineral%20Exploration-brown)

## Project Overview

The AI-Based Copper Ore Mineralization Analysis and Potential Zone Prediction project is a machine learning and deep learning framework designed to analyze geological characteristics associated with known copper mineralization occurrences.

The system utilizes geological formations, geographical coordinates, regional information and host-rock characteristics to identify patterns associated with copper ore deposits.

The project integrates traditional machine learning, artificial neural networks and nature-inspired optimization algorithms to investigate improvements in classification performance, feature selection and computational efficiency.

Three computational approaches are implemented:

- Baseline Machine Learning and Deep Learning
- Artificial Immune System (AIS)
- Particle Swarm Optimization (PSO)

The framework provides automated geological data preprocessing, model training, feature optimization, performance evaluation, prediction generation and graphical visualization.

---

## Objectives

- Analyze geological characteristics associated with copper mineralization.
- Identify important geological and geographical features.
- Classify host-rock categories associated with known copper deposits.
- Develop Random Forest and Artificial Neural Network models.
- Implement Artificial Immune System optimization.
- Implement Particle Swarm Optimization.
- Reduce unnecessary geological input features.
- Compare baseline and optimized model performance.
- Generate geographical mineral distribution visualizations.
- Support exploratory mineral resource analysis.
- Export trained models in multiple reusable formats.

---

## Dataset Description

The project uses the following geological dataset:

`Copper_Ore.xls`

The dataset contains information related to known copper mineralization occurrences and their geological characteristics.

### Geological Attributes

| Attribute | Description |
|-----------|-------------|
| Locality | Location of the recorded copper occurrence |
| State | Geographical state |
| Latitude | Latitude of the mineral occurrence |
| Longitude | Longitude of the mineral occurrence |
| Host Rock | Rock associated with copper mineralization |
| Formation | Geological formation |
| Mineralization Type | Geological mineralization characteristics |
| Latitude Decimal | Processed decimal latitude |
| Longitude Decimal | Processed decimal longitude |

The availability of individual attributes depends on the original dataset structure.

### Target Variable

The primary classification target is:

`HOSTROCK_CATEGORY`

Detailed host-rock descriptions are grouped into broader geological categories using keyword-based classification rules.

### Classification Categories

- Carbonate Rock
- Metamorphic Rock
- Igneous Rock
- Sedimentary Rock
- Quartz Vein
- Other Rock

Categories with insufficient samples are excluded during model preparation.

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Primary programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning and evaluation |
| TensorFlow | Deep learning |
| Keras | Neural network development |
| Matplotlib | Graphical visualization |
| Seaborn | Statistical visualization |
| Joblib | Model serialization |
| PyYAML | Configuration management |
| H5Py | HDF5 model storage |
| XLRD | Legacy Excel dataset processing |
| Jupyter Notebook | Development environment |

---

## System Architecture

```mermaid
flowchart TD
    A[Copper Ore Dataset] --> B[Data Preprocessing]
    B --> C[Geological Feature Engineering]
    C --> D[Host Rock Classification]
    D --> E[Training Validation Testing Split]

    E --> F[Baseline Models]
    E --> G[AIS Optimization]
    E --> H[PSO Optimization]

    F --> I[Random Forest and ANN]
    G --> J[AIS Feature Selection]
    H --> K[PSO Feature Selection]

    J --> L[AIS RF and ANN]
    K --> M[PSO RF and ANN]

    I --> N[Performance Evaluation]
    L --> N
    M --> N

    N --> O[Model Comparison]
    N --> P[Prediction Generation]
    N --> Q[Graphical Visualization]

    O --> R[Export Results]
    P --> R
    Q --> R
```

---

## Project Methodology

### 1. Data Collection

The copper ore dataset is loaded from the legacy Excel file using Pandas and the XLRD library.

The dataset provides geological and geographical information associated with known copper mineralization occurrences.

### 2. Data Preprocessing

The preprocessing pipeline performs:

- Automatic dataset header detection
- Column name normalization
- Missing value identification
- Missing value imputation
- Duplicate record removal
- Geographical coordinate conversion
- Categorical feature encoding
- Numerical feature standardization
- Host-rock category generation
- Rare category filtering

### 3. Feature Engineering

Geological features are transformed into numerical representations suitable for machine learning algorithms.

The selected input attributes may include:

- State
- Geological formation
- Decimal latitude
- Decimal longitude

Categorical variables are transformed using One-Hot Encoding.

Numerical variables are standardized using StandardScaler.

### 4. Dataset Splitting

The cleaned dataset is divided approximately into:

| Dataset Partition | Percentage |
|-------------------|------------|
| Training | 60% |
| Validation | 20% |
| Testing | 20% |

The same dataset partitions are reused across baseline, AIS and PSO implementations.

The validation dataset is used for optimization and model selection, while the testing dataset is reserved for final evaluation.

---

## Machine Learning Models

### Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to perform classification.

It is used to identify relationships between geological input features and host-rock categories.

#### Baseline Random Forest Configuration

| Parameter | Value |
|-----------|-------|
| Number of Estimators | 300 |
| Maximum Depth | 15 |
| Minimum Samples Split | 4 |
| Minimum Samples Leaf | 2 |
| Class Weight | Balanced |
| Random State | 42 |

#### Advantages

- Handles nonlinear geological relationships.
- Supports multiclass classification.
- Provides feature importance measurements.
- Reduces dependence on individual decision trees.
- Supports high-dimensional encoded datasets.

---

## Artificial Neural Network

The Artificial Neural Network learns nonlinear relationships between geographical features, geological formations and host-rock categories.

### Neural Network Architecture

```text
Input Geological Features
          |
          v
Dense Layer - 128 Neurons
          |
          v
ReLU Activation
          |
          v
Dropout - 0.30
          |
          v
Dense Layer - 64 Neurons
          |
          v
ReLU Activation
          |
          v
Dropout - 0.25
          |
          v
Dense Layer - 32 Neurons
          |
          v
ReLU Activation
          |
          v
Dropout - 0.20
          |
          v
Softmax Output Layer
          |
          v
Predicted Host Rock Category
```

Batch normalization is additionally used in the baseline and PSO neural network implementations.

### ANN Configuration

| Parameter | Value |
|-----------|-------|
| Hidden Layers | 3 |
| Hidden Neurons | 128, 64, 32 |
| Activation Function | ReLU |
| Output Activation | Softmax |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Maximum Epochs | 150 |
| Maximum Batch Size | 32 |
| Early Stopping Patience | 15 |
| Loss Function | Sparse Categorical Cross-Entropy |

---

## Artificial Immune System Optimization

Artificial Immune System is a nature-inspired optimization technique based on the biological immune system.

The project implements the Clonal Selection Algorithm (CLONALG) to optimize geological feature selection and Random Forest hyperparameters.

### AIS Workflow

1. Initialize an antibody population.
2. Generate candidate feature subsets.
3. Decode candidate model hyperparameters.
4. Calculate antibody affinity.
5. Select high-affinity antibodies.
6. Generate antibody clones.
7. Apply affinity-based hypermutation.
8. Evaluate mutated antibodies.
9. Preserve the best solution using immune memory.
10. Replace weaker antibodies.
11. Repeat until the maximum generation count is reached.
12. Train models using the optimized solution.

### AIS Fitness Function

```math
F(a)=F1_{macro}(a)-\lambda\frac{S_a}{S_T}
```

Where:

- F(a) represents antibody fitness.
- F1_macro represents validation macro F1-score.
- S_a represents the selected feature count.
- S_T represents the total available feature count.
- Lambda represents the feature penalty coefficient.

### AIS Configuration

| Parameter | Value |
|-----------|-------|
| Population Size | 15 |
| Generations | 20 |
| Selected Antibodies | 5 |
| Maximum Clones | 4 |
| Random Replacements | 3 |
| Feature Penalty | 0.02 |
| Random Seed | 42 |

### AIS Optimization Targets

- Geological feature selection
- Number of Random Forest estimators
- Maximum tree depth
- Minimum samples split
- Minimum samples leaf
- Maximum feature ratio

The ANN is subsequently trained using the AIS-selected geological features.

### AIS Accuracy Visualization

![AIS Accuracy Graph](ais_accuracy_graph.png)

### AIS Optimization Convergence

![AIS Convergence Graph](ais_convergence_graph.png)

---

## Particle Swarm Optimization

Particle Swarm Optimization is a population-based optimization algorithm inspired by the collective behavior of birds and other biological swarms.

Each particle represents a candidate geological feature subset and Random Forest hyperparameter configuration.

### PSO Workflow

1. Initialize particle positions and velocities.
2. Decode particle feature masks.
3. Decode model hyperparameters.
4. Evaluate particle fitness.
5. Update personal best positions.
6. Update the global best position.
7. Calculate updated particle velocities.
8. Update particle positions.
9. Adjust the inertia weight.
10. Repeat until the maximum iteration count is reached.
11. Extract the optimal feature subset.
12. Train PSO-optimized classification models.

### Velocity Update Equation

```math
v_i^{t+1}=wv_i^t+c_1r_1(p_i-x_i^t)+c_2r_2(g-x_i^t)
```

### Position Update Equation

```math
x_i^{t+1}=x_i^t+v_i^{t+1}
```

Where:

- v represents particle velocity.
- x represents particle position.
- w represents inertia weight.
- c1 represents the cognitive coefficient.
- c2 represents the social coefficient.
- p represents personal best position.
- g represents global best position.
- r1 and r2 represent random values.

### PSO Fitness Function

```math
Fitness=F1_{macro}-\lambda\frac{N_{selected}}{N_{total}}
```

### PSO Configuration

| Parameter | Value |
|-----------|-------|
| Swarm Size | 20 |
| Maximum Iterations | 25 |
| Maximum Inertia Weight | 0.9 |
| Minimum Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.5 |
| Social Coefficient | 1.5 |
| Velocity Limit | 0.25 |
| Feature Penalty | 0.02 |
| Random Seed | 42 |

### PSO Optimization Targets

- Geological feature selection
- Random Forest estimator count
- Maximum tree depth
- Minimum samples split
- Minimum samples leaf
- Maximum feature ratio

The PSO-selected feature subset is also used to train the Artificial Neural Network.

### PSO Accuracy Visualization

![PSO Accuracy Graph](pso_accuracy_graph.png)

### PSO Optimization Convergence

![PSO Convergence Graph](pso_convergence_graph.png)

---

## Model Performance Evaluation

The classification models are evaluated using multiple statistical performance metrics.

### Accuracy

Accuracy measures the proportion of correctly classified test samples.

```math
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
```

### Precision

Precision measures the proportion of positive predictions that are correct.

```math
Precision=\frac{TP}{TP+FP}
```

### Recall

Recall measures the proportion of actual positive samples correctly identified by the model.

```math
Recall=\frac{TP}{TP+FN}
```

### F1-Score

F1-score represents the harmonic mean of precision and recall.

```math
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
```

### Macro F1-Score

Macro F1-score calculates the unweighted average of individual class F1-scores.

```math
MacroF1=\frac{1}{C}\sum_{i=1}^{C}F1_i
```

Where C represents the number of classification categories.

The binary metric definitions are applied on a per-class basis where appropriate. Weighted and macro averaging are used for multiclass evaluation.

---

## Results and Visualization

### Model Accuracy Graph

The following visualization represents the training and validation accuracy of the baseline Artificial Neural Network.

![Model Accuracy Graph](accuracy_graph.png)

The accuracy graph helps analyze:

- Training performance
- Validation performance
- Model convergence
- Learning behavior
- Potential overfitting
- Classification effectiveness

---

### Model Loss Graph

![Model Loss Graph](loss_graph.png)

The loss graph illustrates changes in training and validation loss throughout the neural network training process.

---

### Geological Feature Correlation Heatmap

![Correlation Heatmap](heatmap.png)

The heatmap represents statistical relationships between available geological features.

It helps identify:

- Correlated geological attributes
- Redundant input features
- Relationships between numerical variables
- Potential feature dependencies

---

### Baseline Model Comparison

![Model Comparison](comparison_graph.png)

The comparison graph evaluates the Random Forest and Artificial Neural Network models using:

- Accuracy
- Precision
- Recall
- Weighted F1-score
- Macro F1-score

---

### Overall Classification Results

![Result Graph](result_graph.png)

The result graph summarizes the classification performance of the implemented baseline models.

The numerical results are available in:

`result.csv`

---

### Prediction Analysis

![Prediction Graph](prediction_graph.png)

The prediction graph compares the actual and predicted geological host-rock category distributions.

The detailed predictions are stored in:

`prediction.csv`

The prediction file includes available metadata and model outputs such as:

- Record ID
- Locality
- State
- Geological formation
- Actual host-rock category
- Random Forest prediction
- ANN prediction
- Prediction confidence
- Prediction correctness

Prediction confidence represents the model's estimated class probability and should not be interpreted as the probability of discovering copper deposits.

---

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

The confusion matrix illustrates the relationship between actual and predicted geological categories.

It helps identify correctly classified samples and classification errors.

---

### Geological Feature Importance

![Feature Importance](feature_importance.png)

Feature importance analysis identifies geological attributes that contribute to Random Forest classification decisions.

The numerical feature importance values are available in:

`feature_importance.csv`

---

### Geographical Mineral Distribution

![Mineral Distribution](mineral_distribution.png)

The geographical distribution graph visualizes the locations of known copper occurrences using latitude and longitude.

Different host-rock categories are represented separately to support exploratory geological analysis.

---

### State-Wise Copper Occurrence Distribution

![State Wise Distribution](state_wise_distribution.png)

The state-wise distribution graph illustrates the number of available copper occurrence records associated with different geographical states.

These counts represent dataset records rather than verified estimates of total mineral reserves.

---

## AIS Results

### AIS Model Comparison

![AIS Model Comparison](ais_comparison_graph.png)

### AIS Geological Feature Heatmap

![AIS Heatmap](ais_heatmap.png)

### AIS Classification Results

![AIS Results](ais_result_graph.png)

### AIS Prediction Analysis

![AIS Prediction Graph](ais_prediction_graph.png)

### AIS Feature Importance

![AIS Feature Importance](ais_feature_importance.png)

### AIS Feature Selection

![AIS Feature Selection](ais_feature_selection_graph.png)

### AIS Performance Improvement

![AIS Improvement Graph](ais_improvement_graph.png)

---

## PSO Results

### PSO Model Comparison

![PSO Model Comparison](pso_comparison_graph.png)

### PSO Geological Feature Heatmap

![PSO Heatmap](pso_heatmap.png)

### PSO Classification Results

![PSO Results](pso_result_graph.png)

### PSO Prediction Analysis

![PSO Prediction Graph](pso_prediction_graph.png)

### PSO Feature Importance

![PSO Feature Importance](pso_feature_importance.png)

### PSO Feature Selection

![PSO Feature Selection](pso_feature_selection_graph.png)

### PSO Performance Improvement

![PSO Improvement Graph](pso_improvement_graph.png)

---

## Comparative Analysis of Baseline, AIS and PSO

![Overall Model Comparison](pso_comparison_graph.png)

| Feature | Baseline | AIS | PSO |
|---------|----------|-----|-----|
| Random Forest | Yes | Yes | Yes |
| Artificial Neural Network | Yes | Yes | Yes |
| Feature Selection | All Available Features | Clonal Selection | Particle Swarm |
| Hyperparameter Optimization | Fixed | Yes | Yes |
| Population-Based Search | No | Yes | Yes |
| Immune Memory | No | Yes | No |
| Personal Best | No | No | Yes |
| Global Best | No | Best Antibody | Yes |
| Hypermutation | No | Yes | No |
| Velocity Update | No | No | Yes |
| Convergence Analysis | No | Yes | Yes |
| Model Serialization | Yes | Yes | Yes |
| Prediction Generation | Yes | Yes | Yes |
| Graphical Visualization | Yes | Yes | Yes |

### AIS vs PSO Convergence

![AIS PSO Convergence](pso_ais_pso_convergence_comparison.png)

The convergence graph compares the best recorded fitness values obtained by AIS and PSO.

For rigorous optimization efficiency comparisons, both algorithms should use equivalent fitness-evaluation budgets and multiple random seeds.

### Overall Model Ranking

![Model Ranking](pso_model_ranking_graph.png)

The model ranking graph displays the observed test accuracy of the available baseline and optimized classifiers.

Actual numerical performance values are generated during execution and stored in:

- `result.csv`
- `ais_result.csv`
- `pso_result.csv`
- `pso_comparison.csv`
- `pso_model_ranking.csv`

No fixed accuracy values are assumed before model execution.

---

## Project Directory Structure

```text
AI-Based Copper Ore Mineralization Analysis and Potential Zone Prediction/
|
|-- Copper_Ore.xls
|-- README.md
|
|-- model.h5
|-- model.pkl
|-- model.yaml
|-- model.json
|
|-- accuracy_graph.png
|-- loss_graph.png
|-- heatmap.png
|-- comparison_graph.png
|-- result.csv
|-- result_graph.png
|-- prediction.csv
|-- prediction_graph.png
|-- prediction_correctness.png
|-- confusion_matrix.png
|-- classification_report.csv
|-- feature_importance.csv
|-- feature_importance.png
|-- mineral_distribution.png
|-- state_wise_distribution.csv
|-- state_wise_distribution.png
|-- evaluation_summary.json
|
|-- ais_model.h5
|-- ais_model.pkl
|-- ais_model.yaml
|-- ais_model.json
|-- ais_accuracy_graph.png
|-- ais_loss_graph.png
|-- ais_heatmap.png
|-- ais_comparison.csv
|-- ais_comparison_graph.png
|-- ais_result.csv
|-- ais_result_graph.png
|-- ais_prediction.csv
|-- ais_prediction_graph.png
|-- ais_prediction_correctness.csv
|-- ais_prediction_correctness.png
|-- ais_convergence.csv
|-- ais_convergence_graph.png
|-- ais_optimization_accuracy.png
|-- ais_selected_features.csv
|-- ais_feature_selection_graph.png
|-- ais_feature_importance.csv
|-- ais_feature_importance.png
|-- ais_confusion_matrix.png
|-- ais_classification_report.csv
|-- ais_mineral_distribution.png
|-- ais_state_wise_distribution.csv
|-- ais_state_wise_distribution.png
|-- ais_improvement.csv
|-- ais_improvement_graph.png
|-- ais_training_history.csv
|-- ais_evaluation_summary.json
|
|-- pso_model.h5
|-- pso_model.pkl
|-- pso_model.yaml
|-- pso_model.json
|-- pso_accuracy_graph.png
|-- pso_loss_graph.png
|-- pso_heatmap.png
|-- pso_comparison.csv
|-- pso_comparison_graph.png
|-- pso_result.csv
|-- pso_result_graph.png
|-- pso_prediction.csv
|-- pso_prediction_graph.png
|-- pso_prediction_correctness.csv
|-- pso_prediction_correctness.png
|-- pso_convergence.csv
|-- pso_convergence_graph.png
|-- pso_optimization_accuracy.png
|-- pso_inertia_weight_graph.png
|-- pso_selected_features.csv
|-- pso_feature_selection_graph.png
|-- pso_feature_importance.csv
|-- pso_feature_importance.png
|-- pso_confusion_matrix.png
|-- pso_classification_report.csv
|-- pso_mineral_distribution.png
|-- pso_state_wise_distribution.csv
|-- pso_state_wise_distribution.png
|-- pso_improvement.csv
|-- pso_improvement_graph.png
|-- pso_model_ranking.csv
|-- pso_model_ranking_graph.png
|-- pso_training_history.csv
|-- pso_ais_pso_convergence_comparison.png
|-- pso_evaluation_summary.json
```

Some geographical and comparative visualizations are generated only when the required data and model files are available.

---

## Installation

### Prerequisites

- Python 3.10 or another compatible Python version
- Jupyter Notebook
- Pip package manager
- Copper ore geological dataset

### Install Required Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow keras xlrd h5py joblib pyyaml jupyter
```

Alternatively, execute the following command inside Jupyter Notebook:

```python
%pip install pandas numpy matplotlib seaborn scikit-learn tensorflow keras xlrd h5py joblib pyyaml
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## How to Run the Project

### Step 1: Configure Dataset Path

Place the dataset inside the project directory.

```python
from pathlib import Path

BASE_DIR = Path.cwd()

DATASET_PATH = BASE_DIR / "Copper_Ore.xls"
```

For a Windows-based installation, configure the absolute project path if necessary.

### Step 2: Train Baseline Models

Execute the baseline model training code to generate:

```text
model.h5
model.pkl
model.yaml
model.json
```

### Step 3: Generate Baseline Results

Execute the evaluation and visualization code.

The implementation generates accuracy graphs, correlation heatmaps, comparison graphs, predictions and classification reports.

### Step 4: Execute AIS Optimization

Run the Artificial Immune System implementation.

All AIS-generated output files use the following prefix:

```text
ais_
```

### Step 5: Execute PSO Optimization

Run the Particle Swarm Optimization implementation.

All PSO-generated output files use the following prefix:

```text
pso_
```

### Step 6: Analyze Results

Compare the generated evaluation files:

```text
result.csv
ais_result.csv
pso_result.csv
pso_comparison.csv
```

The final PSO implementation automatically includes compatible AIS models in the comparison when the required AIS files are available.

---

## Model Serialization

The project exports trained models and configuration files in four formats.

| Format | Description |
|--------|-------------|
| H5 | Trained Artificial Neural Network |
| PKL | Random Forest model and preprocessing bundle |
| YAML | Model configuration and evaluation metrics |
| JSON | Neural network architecture |

### Baseline Model Files

```text
model.h5
model.pkl
model.yaml
model.json
```

### AIS Model Files

```text
ais_model.h5
ais_model.pkl
ais_model.yaml
ais_model.json
```

### PSO Model Files

```text
pso_model.h5
pso_model.pkl
pso_model.yaml
pso_model.json
```

---

## Loading Trained Models

### Load Baseline Random Forest

```python
import joblib

bundle = joblib.load("model.pkl")

model = bundle["model"]
preprocessor = bundle["preprocessor"]
label_encoder = bundle["label_encoder"]

print("Model loaded successfully")
```

### Load Artificial Neural Network

```python
from tensorflow.keras.models import load_model

model = load_model("model.h5", compile=False)

model.summary()
```

### Load AIS Model

```python
import joblib

ais_bundle = joblib.load("ais_model.pkl")

ais_model = ais_bundle["model"]
ais_preprocessor = ais_bundle["preprocessor"]
ais_feature_mask = ais_bundle["feature_mask"]

print("AIS model loaded successfully")
```

### Load PSO Model

```python
import joblib

pso_bundle = joblib.load("pso_model.pkl")

pso_model = pso_bundle["model"]
pso_preprocessor = pso_bundle["preprocessor"]
pso_feature_mask = pso_bundle["feature_mask"]

print("PSO model loaded successfully")
```

Only load PKL files from trusted sources because serialized Python objects can execute code during loading.

---

## Example Prediction Using PSO

```python
import joblib
import pandas as pd
import numpy as np

bundle = joblib.load("pso_model.pkl")

model = bundle["model"]
preprocessor = bundle["preprocessor"]
label_encoder = bundle["label_encoder"]
feature_mask = bundle["feature_mask"]
feature_columns = bundle["feature_columns"]

sample = pd.DataFrame([{
    "STATE": "RAJASTHAN",
    "FORMATION": "ARAVALLI",
    "LATITUDE_DECIMAL": 27.5,
    "LONGITUDE_DECIMAL": 75.8
}])

sample = sample.reindex(columns=feature_columns)

processed = np.asarray(
    preprocessor.transform(sample),
    dtype=np.float32
)

selected = processed[:, feature_mask]

prediction = model.predict(selected)

predicted_category = label_encoder.inverse_transform(
    prediction
)

confidence = model.predict_proba(selected).max(axis=1)

print("Predicted Host Rock:", predicted_category[0])
print("Model Confidence:", confidence[0] * 100, "%")
```

The input values above are illustrative. They are not a verified mineral exploration site or a validated copper occurrence prediction.

---

## Applications

The framework can support exploratory research in:

- Geological data analysis
- Mineral resource characterization
- Copper mineralization studies
- Host-rock classification
- Geological feature identification
- Geospatial mineral occurrence analysis
- Mining-related data analytics
- Geological decision-support systems
- Nature-inspired optimization research
- Machine learning-based mineral exploration research

---

## Research Contributions

The project investigates the following technical contributions:

- Integration of machine learning with geological data analysis.
- Automated geological feature preprocessing.
- Host-rock classification using Random Forest and ANN.
- AIS-based geological feature selection.
- PSO-based geological feature selection.
- Nature-inspired Random Forest hyperparameter optimization.
- Comparative evaluation of baseline and optimized models.
- Feature reduction using population-based optimization.
- Geographical visualization of known mineral occurrences.
- Reusable model serialization.
- Automated prediction and evaluation report generation.

---

## Advantages

- Automated geological data processing.
- Support for multiclass geological classification.
- Reusable machine learning models.
- Multiple optimization algorithms.
- Feature importance analysis.
- Automated model performance comparison.
- Reproducible experimental configuration.
- High-resolution graphical visualizations.
- Structured CSV-based result reporting.
- Modular framework for future research extensions.

---

## Limitations

- Model performance depends on dataset quality and sample availability.
- Missing geological attributes may affect prediction reliability.
- Rare geological categories may be excluded during preprocessing.
- Host-rock categories are derived from keyword-based grouping rules.
- Geological category definitions require domain-expert validation.
- AIS and PSO do not guarantee improvements over baseline models.
- Optimization algorithms may require considerable computational time.
- ANN architectures are fixed rather than directly optimized by AIS or PSO.
- Random dataset splitting may not establish geographical generalization.
- The dataset primarily represents known copper mineralization occurrences.
- Host-rock classification does not establish the probability of discovering new copper deposits.
- True mineral prospectivity prediction requires additional geological, geochemical, geophysical and spatial validation data.

---

## Future Enhancements

- Integration of satellite remote sensing data.
- GIS-based mineral prospectivity mapping.
- Geochemical anomaly detection.
- Geophysical data integration.
- Copper ore grade prediction using suitable grade data.
- Mineral reserve estimation using verified reserve data.
- Spatial cross-validation.
- Hybrid AIS-PSO optimization.
- Genetic Algorithm-based feature selection.
- Differential Evolution optimization.
- XGBoost and LightGBM integration.
- Graph Neural Networks for geological relationships.
- Explainable AI using SHAP and LIME.
- Bayesian hyperparameter optimization.
- Interactive Streamlit dashboard.
- Real-time geological decision-support systems.
- Three-dimensional mineral deposit visualization.
- Independent geological field validation.

---

## Reproducibility

The project uses a fixed random seed:

```python
SEED = 42
```

The baseline, AIS and PSO implementations reuse the same training, validation and testing partitions.

For more rigorous research evaluation, future experiments should include:

- Multiple independent random seeds
- Repeated experimental trials
- Spatially separated validation datasets
- Equal optimization evaluation budgets
- Statistical significance testing
- Computational runtime analysis
- Feature stability analysis
- Independent geological validation

---

## Conclusion

The AI-Based Copper Ore Mineralization Analysis and Potential Zone Prediction project provides an integrated computational framework for analyzing geological characteristics associated with known copper mineralization occurrences.

By combining Random Forest, Artificial Neural Networks, Artificial Immune System optimization and Particle Swarm Optimization, the framework investigates geological feature selection, hyperparameter optimization and classification performance.

The system generates trained models, evaluation metrics, prediction reports, geographical visualizations and comparative performance graphs.

The project establishes a foundation for further research into AI-assisted mineral exploration and geological decision-support systems.

Additional geological datasets and spatial validation are necessary before applying the framework to real-world mineral prospectivity prediction.

---

## References

1. Breiman, L. (2001). Random Forests. Machine Learning, 45, 5–32.

2. Kennedy, J., and Eberhart, R. (1995). Particle Swarm Optimization. Proceedings of the IEEE International Conference on Neural Networks.

3. De Castro, L. N., and Von Zuben, F. J. (2002). Learning and Optimization Using the Clonal Selection Principle. IEEE Transactions on Evolutionary Computation.

4. Goodfellow, I., Bengio, Y., and Courville, A. (2016). Deep Learning. MIT Press.

5. Scikit-learn Documentation:
   https://scikit-learn.org/

6. TensorFlow Documentation:
   https://www.tensorflow.org/

7. Pandas Documentation:
   https://pandas.pydata.org/

8. Geological Survey of India:
   https://www.gsi.gov.in/

---

## License

The project is intended for academic, educational and research purposes.

Users should comply with the original dataset's applicable licensing and redistribution requirements.

---

## Acknowledgements

Acknowledgements are extended to geological data providers, open-source machine learning communities and researchers contributing to artificial intelligence, mineral exploration and nature-inspired optimization.

---

## Keywords

Artificial Intelligence, Machine Learning, Deep Learning, Copper Ore,
Copper Mineralization, Mineral Exploration, Geological Analysis,
Host Rock Classification, Random Forest, Artificial Neural Network,
Artificial Immune System, AIS, CLONALG, Particle Swarm Optimization,
PSO, Feature Selection, Hyperparameter Optimization, Geospatial Analysis,
Mineral Prospectivity, Computational Intelligence.

---

## Support

If you find this project useful for academic or research purposes,
consider giving the repository a star on GitHub.

**AI-Based Copper Ore Mineralization Analysis and Potential Zone Prediction**
