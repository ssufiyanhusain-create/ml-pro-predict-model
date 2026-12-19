# ML Pro Predict model

## Project Overview
ML Pro Predict model is a project that includes model training scripts and interactive web applications for salary prediction based on years of experience. It utilizes a simple linear regression model trained on salary data and provides user interfaces via Streamlit.

## Verified Features
- Simple linear regression model training and evaluation using historical salary data.
- Calculation of statistical metrics such as mean, median, mode, variance, standard deviation, correlation, skewness, SSR, SSE, SST, and R-squared.
- Model serialization and persistence using `pickle` (`Linear_r_m.pkl`).
- Interactive web applications (`front.py` and `new f.py`) built with Streamlit to predict salaries based on user-inputted years of experience.

## Technologies Supported by the Evidence
- Python
- Streamlit
- scikit-learn
- pandas
- numpy
- matplotlib
- pickle

## Project Structure
```text
ML Pro Predict model/
├── front.py
├── ML 1st Task.py
└── new f.py
```

## Installation and Setup
No installation instructions or dependency files (such as `requirements.txt`) are provided in the project evidence. Ensure you have Python and the required libraries (`streamlit`, `numpy`, `pandas`, `matplotlib`, `scikit-learn`) installed in your environment.

## Usage
To train the model and generate the pickle file, run:
```bash
python "ML 1st Task.py"
```

To run the Streamlit web applications for predictions, use:
```bash
streamlit run front.py
```
or
```bash
streamlit run new f.py
```

## Security Guidance
- The code contains hardcoded local absolute paths (e.g., `C:\Users\...`), which should be avoided or refactored for portability and security. 
- Ensure that sensitive file paths and user directories are not exposed when sharing or deploying the code.
