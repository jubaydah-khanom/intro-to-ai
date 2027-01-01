# IN3062 Group 10 London Bike Sharing

Can weather improve estimates of recorded hourly London bike hires beyond calendar information?

We compare linear regression, random forest regression and a small dense neural network against simple baselines. Each model is trained twice, once with calendar information only and once with weather added, so that we can measure how much weather helps.

The target, `cnt`, is the recorded number of hires starting in an hour. The weather variables describe conditions during that hour. An advance forecast would need weather information available at the time of prediction. `t1` is the measured air temperature and `t2` is the feels-like temperature, both in degrees Celsius (°C).

## Notebooks

| Notebook | What it does | Author |
|---|---|---|
| [01_data_and_baselines](notebooks/01_data_and_baselines.ipynb) | Checks and explores the data, sets up the data split and scores the baselines | Alexandra |
| [02_linear_regression](notebooks/02_linear_regression.ipynb) | Linear regression, with and without weekend-by-hour effects | Yusra |
| [03_random_forest](notebooks/03_random_forest.ipynb) | Random forest, including tuning, seed checks and feature importance | Jubaydah |
| [04_neural_networks](notebooks/04_neural_networks.ipynb) | Neural network, including training length and seed checks | Warda |
| [05_final_test](notebooks/05_final_test.ipynb) | Compares all the models on validation and the final test, with an error analysis of the best model | Everyone |

Start with notebook 05 for the main results. Notebooks 01 to 04 show how each model was developed. Each notebook can be run on its own.

## How to run the notebooks

### 1. Get the data

If `data/raw/london_merged.csv` is missing, download [Mavrodiev's London Bike Sharing dataset (2019)](https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset) and extract the CSV into `data/raw/`. Keep that folder local. The dataset is from Kaggle and is 'Powered by TfL Open Data'.

### 2. Set up Python and start Jupyter

Use Python 3.12 or 3.14. Notebook 04 was run with Python 3.12, so use that version if you want to train the neural network. Run these commands from the repository folder. If everything is already installed, run only the last one.

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

**Mac or Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook
```

### 3. Install TensorFlow (notebook 04 only)

The other notebooks do not need TensorFlow. Notebook 05 uses scores copied from notebook 04, so the neural network is not retrained there.

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\python.exe -m pip install tensorflow==2.22.0
```

**Mac or Linux**

```bash
.venv/bin/python -m pip install tensorflow==2.22.0
```

### 4. Run a notebook

Open a notebook from the `notebooks` folder and choose **Restart & Run All**. Notebook 04 trains many networks, so it takes much longer than the others.

## How we split the data

The data is split by time, so that models are always scored on later hours than they were trained on.

| Stage | Trained on | Scored on |
|---|---|---|
| Validation (three periods) | All hours before each period | Jan to Mar, Apr to Jun and Jul to Sep 2016 |
| Final test | 15,136 hours before 1 October 2016 | 2,278 hours from 1 October 2016 to 3 January 2017 |

Settings were chosen using validation only. Notebook 05 compares the models on July to September 2016, the latest validation period, and then on the final test.

## Results

RMSE in hires per hour (lower is better):

| Model | Validation (Jul to Sep 2016) | Final test |
|---|---|---|
| Day-and-hour mean (baseline) | 662.97 | To be added |
| Linear regression, calendar only | 537.79 | 432.87 |
| Linear regression, calendar + weather | 435.57 | 422.06 |
| Random forest, calendar only | 438.49 | 360.37 |
| **Random forest, calendar + weather** | **261.47** | **313.36** |
| Neural network, calendar only | 439.53 | 362.97 |
| Neural network, calendar + weather | 293.65 | 336.27 |

The random forest with weather had the lowest RMSE in both periods. Adding weather reduced RMSE for all three models, but by less in the final test than in validation.

## Reference

Mavrodiev, H. (2019) *London Bike Sharing Dataset*. Kaggle. Available at: https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset. Powered by TfL Open Data.
