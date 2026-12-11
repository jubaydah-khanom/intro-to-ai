# IN3062 Group 10 London Bike Sharing

Can weather improve estimates of recorded hourly London bike hires beyond calendar information?

We will compare linear regression, random forest regression and a small dense neural network against two simple baselines.
The target, `cnt`, is the recorded number of hires starting in an hour. The weather variables describe conditions during that hour. An advance forecast would need weather information available at the time of prediction.

## Run the notebook

1. If `data/raw/london_merged.csv` is missing, download [Mavrodiev's London Bike Sharing dataset (2019)](https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset) and extract the CSV into `data/raw/`. Keep that folder local.
Please note this is a Kaggle dataset and is 'Powered by TfL Open Data'.

2. From the repository folder, create an environment with Python 3.12 and start Jupyter using PowerShell. If the environment and dependencies are already installed, run only the last command.

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m notebook
   ```

3. Open [01_data_and_baselines.ipynb](notebooks/01_data_and_baselines.ipynb) and choose **Run All**. The notebook checks the CSV, plots hourly hires and compares both baselines with linear regression on the same dates. It runs calendar-only and calendar-plus-weather versions and tests adding temperature squared.


## Next experiments

- Fit random forest using the same three date splits and scores as linear regression.
- Add the dense TensorFlow/Keras regressor suggested in the checkpoint feedback. Add its dependency when the network is ready to run.
- Use the same three date splits to measure how much recorded weather helps each model. Save the feature sets, model settings, any random seeds and the scores for each split so we can rerun the comparison.
- Once the choices are settled, evaluate on the reserved period and inspect errors by hour and weekday or weekend.
