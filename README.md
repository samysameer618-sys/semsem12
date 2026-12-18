# Sleep Health Analytics Dashboard

A Streamlit data-exploration project that visualizes relationships between sleep duration, sleep quality, stress, occupation, and lifestyle indicators in the supplied dataset.

## Features
- Summary metrics for age, record count, daily steps, and sleep duration.
- Explore sleep quality against stress level.
- Compare average sleep duration by occupation.
- Compare sleep-quality patterns by gender.
- Additional pair-plot and correlation exploration.

## Technology
Python · Streamlit · Pandas · NumPy · Plotly · Seaborn · Matplotlib

## Run locally
1. Clone this repository and open its folder.
2. Create and activate a Python virtual environment.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the dashboard:
   ```bash
   streamlit run trial.py
   ```

Keep `sleep.csv` and `website.jpg` in the same folder as `trial.py`; both are included in the repository.

## Project note
This is an exploratory portfolio project using the included dataset. Its visualizations describe associations in the data and should not be interpreted as medical advice or evidence of causation.
