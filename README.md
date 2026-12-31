# IN3062 Group 10 London Bike Sharing

Can weather improve estimates of recorded hourly London bike hires beyond calendar information?

We will compare linear regression, random forest regression and a small dense neural network against two simple baselines.
The target, `cnt`, is the recorded number of hires starting in an hour. The weather variables describe conditions during that hour. An advance forecast would need weather information available at the time of prediction.`t1` is the measured air temperature, and `t2` is the feels-like temperature. Both are given in degrees Celsius (°C).

## Run the notebook

1. If `data/raw/london_merged.csv` is missing, download [Mavrodiev's London Bike Sharing dataset (2019)](https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset) and extract the CSV into `data/raw/`. Keep that folder local.
Please note this is a Kaggle dataset and is 'Powered by TfL Open Data'.

2. From the repository folder, create an environment with Python 3.12 or 3.14 and start Jupyter using PowerShell. If the environment and dependencies are already installed, run only the last command.

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m notebook
   ```

   **TensorFlow for [notebook 04](notebooks/04_neural_networks.ipynb)**

   Before running the neural network for the first time, run this command in a temporary cell at the top of the notebook. It installs TensorFlow in the Python environment the notebook is using.

   ```python
   %pip install tensorflow==2.22.0
   ```

   Once the installation finishes, delete the temporary cell, restart the kernel and select **Run All**.

3. Open [01_data_and_baselines.ipynb](notebooks/01_data_and_baselines.ipynb) and choose **Run All**. The notebook checks the CSV, plots hourly hires and compares both baselines with linear regression on the same dates. It runs calendar-only and calendar-plus-weather versions and tests adding temperature squared.
