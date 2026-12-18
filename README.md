<h1 align="center">Hi, I'm Ali 👋</h1>
 
<p align="center">
  <b>Automation, data pipelines and machine learning with Python</b>
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle">
</p>
 
---
 
I build Python projects that automate things, talk to APIs, and process data and images. I like turning an idea into a working tool, whether that is a scheduled data pipeline, a desktop app, an email automation or a computer vision script.
 
Lately I have been focusing on two things: automation that runs on its own, such as a daily stock data pipeline on GitHub Actions, and machine learning with scikit-learn. On the machine learning side I practice leakage-safe preprocessing, classification and regression through hands-on projects, including a Kaggle competition entry.
 

---
 
## What I Work With
 
**Data & Analysis**
 
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4c72b0?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
 
**Machine Learning**
 
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-2c3e50?style=flat-square)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)
 
Pipeline and ColumnTransformer, leakage-safe preprocessing, SMOTE, Logistic, Linear and Ridge Regression, cross-validation, model evaluation (confusion matrix, ROC-AUC, RMSE).
 
**Automation & APIs**
 
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![yfinance](https://img.shields.io/badge/yfinance-6001D2?style=flat-square)
![requests](https://img.shields.io/badge/requests-2C5BB4?style=flat-square)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-43B02A?style=flat-square)
![SMTP](https://img.shields.io/badge/SMTP-555555?style=flat-square)
 
**Desktop, Images & Storage**
 
![Tkinter](https://img.shields.io/badge/Tkinter-306998?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-3776AB?style=flat-square)
![PyInstaller](https://img.shields.io/badge/PyInstaller-2C2D72?style=flat-square)
 
**Tools**
 
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
 
---
 
## Projects
 
### Python Projects
 
| Project | Description | Tech |
|---|---|---|
| **Stock-Data-Collector** <img src="https://img.shields.io/badge/Private_Repository-181717?style=flat&logo=github&logoColor=white" alt="Private repository">  | Daily stock data pipeline on GitHub Actions: 20 symbols collected with yfinance and committed back to the repository automatically. | Python, yfinance, GitHub Actions, CSV, JSONL |
| [**Tinify-Image-Compressor-GUI**](https://github.com/dircapwonder/Tinify-Image-Compressor-GUI) | Desktop app that compresses and resizes JPG, PNG and WebP images with the TinyPNG API. Also available as a standalone Windows .exe. | Python, Tkinter, threading, Tinify API, PyInstaller |
| [**Coin-Market-Track-App**](https://github.com/dircapwonder/Coin-Market-Track-App) | Desktop crypto portfolio tracker with live prices and profit/loss calculation. | Python, Tkinter, SQLite, CoinMarketCap API |
| [**Daily-Weather-Reporter**](https://github.com/dircapwonder/Daily-Weather-Reporter) | Fetches current weather for cities in Turkey, the UK, and around the world, draws it onto story-style images, and emails them as PDFs. | Python, Pillow, OpenWeatherMap |
| [**Daily-Web-Report-Mailer**](https://github.com/dircapwonder/Daily-Web-Report-Mailer) | Scrapes stock quote data into a daily CSV and emails the report via SMTP. | Python, BeautifulSoup, smtplib |

> [!NOTE]
> **Stock-Data-Collector** <img src="https://img.shields.io/badge/Private_Repository-181717?style=flat&logo=github&logoColor=white" alt="Private repository">
>
> A fully automated daily stock data pipeline. A GitHub Actions workflow runs a Python collector every day (it can also be started manually). The collector pulls the latest daily price bar (open, high, low, close, volume) with yfinance for 20 symbols: 17 stocks across tech, finance, energy, health and consumer sectors, the SPY and QQQ ETFs, and the VIX index. It skips dates that are already recorded, keeps a raw JSONL snapshot of every fetch, writes a log, and keeps going when a single symbol fails. The workflow then commits the updated data back to the repository.


  
### ML Learning Projects
 
Projects I built while learning machine learning.
 
| Project | Description | Tech |
|---|---|---|
| [**House-Pricing-Kaggle**](https://github.com/dircapwonder/House-Pricing-Kaggle) | House price prediction for a Kaggle competition on the Ames Housing data: log-transformed target, scikit-learn Pipelines and ColumnTransformer, Linear Regression vs Ridge with 5-fold cross-validation. Kaggle score: 15,109.6 (mean absolute error in dollars). | Python, Pandas, NumPy, scikit-learn |
| [**Classification-Hands-On**](https://github.com/dircapwonder/Classification-Hands-On) | Binary classification on the Student Depression Detection dataset: encoding, scaling and SMOTE, then Logistic Regression evaluated with metrics, a confusion matrix and ROC-AUC (0.991). | Python, Pandas, scikit-learn, imbalanced-learn, Seaborn, Matplotlib, kagglehub |
| [**Full-Data-Preprocess**](https://github.com/dircapwonder/Full-Data-Preprocess) | Leakage-safe preprocessing template for tabular data: split → impute → cap outliers → encode → scale → SMOTE. Built as a personal reference while learning ML. | Python, Pandas, NumPy, scikit-learn, imbalanced-learn |
 
<details>
<summary><b>Simple Projects</b> (small scripts and early projects)</summary>
 
<br>
 
| Project | Description | Tech |
|---|---|---|
| [**Face-Detection**](https://github.com/dircapwonder/Face-Detection) | Detects faces in single or multiple images using a Haar Cascade classifier. | Python, OpenCV |
| [**Simple-Password-Generator**](https://github.com/dircapwonder/Simple-Password-Generator) | Two small Python scripts that generate passwords: a random one and a more readable, word-based one. | Python, secrets |
| [**Basic-Titanic-Analysis**](https://github.com/dircapwonder/Basic-Titanic-Analysis) | Exploratory data analysis of the Titanic dataset: survival rates by gender, class and age group, with visualizations. My first step into data analysis. | Python, Pandas, Matplotlib, Seaborn |
 
</details>
 
---
 
## Currently
 
- Learning machine learning with Python: data preprocessing, classification, regression, and model evaluation
- Next up: model training and validation tutorials, hyperparameter tuning
- Collecting daily stock data with a GitHub Actions pipeline
- Exploring more ways to automate everyday tasks with Python
 
 

## Reach Me
- LinkedIn: 
[Ali Ergün](https://www.linkedin.com/in/dircapwonder/)
- Email: 
ergunali16@gmail.com

