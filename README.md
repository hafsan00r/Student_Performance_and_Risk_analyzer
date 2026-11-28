# Student Performance & Risk Analysis

This project analyzes student performance across Math, Reading, and Writing scores and identifies students who may be academically at risk.

The project uses **NumPy**, **pandas**, **Matplotlib**, **Seaborn**, and **Scikit-learn** to perform data analysis, risk identification, categorical encoding, feature scaling, and visualization.

## Objectives

- Calculate the overall average score for each student.
- Analyze class performance across different subjects.
- Identify students who may be academically at risk.
- Investigate the relationship between test preparation and academic risk.
- Convert categorical features into numerical values.
- Apply Min-Max Scaling and Z-Score Standardization.
- Create visualizations to communicate findings.
- Generate an analysis-ready output dataset.

## Dataset

The dataset contains performance information for 1,000 students.

## Main Features

- "math score" - Student's mathematics score
- "reading score" - Student's reading score
- "writing score" - Student's writing score
- "test preparation course" - Whether the student completed a test preparation course
- "lunch" - Student's lunch category
- "parental level of education" - Parent's education level

## Project Workflow

### 1. Student Performance Analysis

The three subject scores were converted into a 2D NumPy array.
Each row represents a student:

[Math, Reading, Writing]

The student's overall average was calculated across the three subjects using:

**np.mean(scores, axis=1)**

Subject-level statistics were calculated using "axis=0" to obtain class means, medians, standard deviations, minimums, and maximums.

### 2. At-Risk Student Identification

A student is classified as At Risk if:

- Their overall average score is below 60, OR
- Their Math score is below 50, OR
- Their Reading score is below 50, OR
- Their Writing score is below 50.

NumPy Boolean masks were used to identify and count at-risk students.

### 3. Test Preparation Analysis

The project compares at-risk rates between students who:

- Completed the test preparation course
- Did not complete the test preparation course

This helps investigate whether test preparation is associated with student performance and academic risk.

### 4. Categorical Encoding

Categorical features were converted into numerical representations.

**Examples:**

**Test preparation:**
completed -> 1
none -> 0

**Lunch:**
standard -> 1
free/reduced -> 0

Parental education levels were also converted into ordered numerical values.

### 5. Feature Scaling

Two scaling techniques were applied using Scikit-learn.

**Min-Max Scaling**

"MinMaxScaler" was used to transform subject scores into a range between 0 and 1.

**from sklearn.preprocessing import MinMaxScaler**

**scaler = MinMaxScaler()**
**minmax_scores = scaler.fit_transform(scores)**

**Z-Score Standardization**

"StandardScaler" was used to standardize the scores so that each subject has approximately:

Mean ≈ 0
Standard Deviation ≈ 1

**from sklearn.preprocessing import StandardScaler**

**scaler = StandardScaler()**
**z_scores = scaler.fit_transform(scores)**

### 6. Visualizations

The project includes visualizations such as:

- Student score distributions
- At-risk percentage by test preparation status

These visualizations help identify patterns that are not immediately obvious from the raw data.

## Technologies Used

- Python
- NumPy
- pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Student-Performance-Risk-Analysis/
│
├── data/
│   └── StudentsPerformance.csv
│
├── notebooks/
│   └── student_performance_risk_analysis.ipynb
│
├── outputs/
│   └── student_performance_risk_analysis.csv
│
├── README.md
└── requirements.txt
```

## Key Skills Demonstrated

- Data cleaning and exploration
- NumPy array manipulation
- Boolean masking
- Statistical analysis
- Pandas grouping and aggregation
- Categorical encoding
- Feature scaling
- Data visualization
- Scikit-learn preprocessing
- Data-driven interpretation

## Key Findings

The analysis investigates:

- Differences in performance between Math, Reading, and Writing.
- The proportion of students classified as at risk.
- Differences in at-risk rates based on test preparation.
- The distribution and variation of student scores.
