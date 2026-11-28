# Demand Forecasting for Perishable Foodstuff Using Time Series Analysis and Machine Learning

A web-based decision support system that records daily product sales, sent and returned quantities, and applies **time series analysis and machine learning** (ARIMA, Naive Bayes, Random Forest, ANN) to forecast future demand for a foodstuff company. The goal is to help decision makers reduce losses from expired products (the company's products expire in about 3 days).

> Final graduation project – Faculty of Computer Science, MSA University (October University for Modern Sciences and Arts) in partnership with the University of Greenwich.
>
> **Author:** Abdelrahman Alaa (183395)
> **Supervisor:** Dr. Islam El-Shaarawy
> **Date:** January 2021

---

## Table of Contents

- [Problem](#problem)
- [Features](#features)
- [User Roles](#user-roles)
- [Forecasting Models](#forecasting-models)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Database](#database)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Known Limitations](#known-limitations)
- [Future Work](#future-work)
- [References](#references)

---

## Problem

The company prepares more products than it sells, and the unsold products expire. This wastes money and resources. Manual planning is slow and often inaccurate, so the project builds a system that studies past sales records and predicts future demand.

## Features

- **Sign up** with a verification code issued by the IT manager
- **Login / Logout** with role-based menus
- **Insert Sent** and **Insert Return** records (date, branch, product, quantity)
- **Edit records** (decision maker reviews and confirms staff entries)
- **Enter events** that may affect sales (holidays, special days)
- **Forecasting** – runs several models and saves 30 predictions to the database
- **Reports** – total income (month / 3 days), top 3 products, top 3 branches, average model error, incoming events
- **Feedback** – staff and decision makers can send feedback to the IT team

## User Roles

| Role | Can do |
|------|--------|
| **Staff** (chief distributors / distributors) | Insert sent, insert return, send feedback |
| **Decision Maker (DM)** | Edit records, enter events, run forecasting, view analysis and reports, check staff feedback |

## Forecasting Models

When the decision maker clicks **Forecasting**, the web app sends API requests to Python web services that build:

1. **ARIMA** (Auto-Regressive Integrated Moving Average)
2. **Naive Bayes**
3. **Random Forest**

The residual error percentage of each model is saved in the sales record table. Then a final **Artificial Neural Network (ANN)** service uses those results to produce **30 predictions**, which are stored in a `forecasting` table and displayed to the user.

## Tech Stack

- **Front end:** HTML, CSS, JavaScript
- **Back end:** PHP (login, sign-up, records) and Python **Flask** (forecasting web services)
- **Database:** MySQL (managed with phpMyAdmin)
- **Machine learning / analysis:** Python, pandas, scikit-learn, statsmodels, TensorFlow/Keras, matplotlib
- **Dev tools:** XAMPP (Apache + MySQL), Visual Studio Code

## System Architecture

1. **Input:** company sales records, staff entries through the web app, weather and vacation datasets, and decision maker events/news
2. **Storage:** MySQL database
3. **Processing:** data filtering, conversion to tables, analysis to choose the best methods, machine learning component
4. **Output:** statistics, charts, and reports shown to the decision maker

## Database

Database name: `demand_forecasting`

Main tables: `user`, `branch`, `product`, `items`, `order`, `supplier`, `news`, and the sales/forecasting tables used by the ML services.

## Getting Started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP)
- Python 3.x
- Visual Studio Code (optional)

### 1. Clone the repository

```bash
git clone https://github.com/Abdelrahman3300/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Set up the web server

1. Copy the project folder into `C:\xampp\htdocs\` (for example `htdocs/Grad`).
2. Start **Apache** and **MySQL** from the XAMPP control panel.

### 3. Create the database

1. Open `http://localhost/phpmyadmin`.
2. Create a database named `demand_forecasting`.
3. Import the provided `.sql` file (if included in the repo).

### 4. Configure the database connection

Edit `db.php` and set your own values:

```php
$servername = "localhost";
$username   = "root";
$password   = "";
$dbname     = "demand_forecasting";
```

Test it by opening `http://localhost/Grad/db.php`. You should see **Connection done**.

### 5. Install Python dependencies

```bash
pip install flask pandas numpy scikit-learn statsmodels tensorflow matplotlib mysql-connector-python
```

### 6. Run the forecasting web services

```bash
python app.py
```

The services expose routes such as `/ARIMA`, `/NAIVE`, and `/MLANN`.

### 7. Open the app

Go to `http://localhost/Grad/` and sign up or log in.

## Project Structure

> Adjust this to match your actual folders.

```
.
├── php/                # Login, sign-up, menus, records, reports pages
│   ├── db.php          # Database connection
│   └── welcome.php     # Welcome page
├── python/             # Flask web services and ML models
│   └── app.py
├── database/           # SQL export of the demand_forecasting database
├── docs/               # Thesis, diagrams, screenshots
└── README.md
```

## Testing

The system was tested for:

- Registration form validation (blank fields, minimum and maximum lengths)
- Login with valid and invalid credentials
- Menu navigation and logout
- Feedback submission
- Automatic API requests that build ARIMA, Naive Bayes, Random Forest, and ANN models
- Full system flow (login, sign-up, edit records, forecasting, reports)

All test cases passed in the final report.

## Known Limitations

This is an academic prototype. Before any real deployment, fix the following:

- **SQL injection:** queries are built from raw user input. Use prepared statements.
- **Passwords:** stored and compared as plain text. Use `password_hash()` and `password_verify()`.
- **Database credentials:** the default `root` user with an empty password is for local development only.
- **Forecast accuracy:** the reports page shows average error rates of about 26–37%, so models need more tuning and data.

## Future Work

- Add more machine learning algorithms
- Add automatic weather forecasting to improve sales prediction
- Improve the GUI with more analysis features

## References

1. Khaldi et al. (2017). *Artificial Neural Network Based Approach for Blood Demand Forecasting: Fez Transfusion Blood Center Case Study.* BDCA'17.
2. Dannecker et al. (2013). *Efficient forecasting for hierarchical time series.* CIKM '13.
3. Nivasanon et al. (2019). *Demand forecasting for online market stock: case study cleanroom apparel.* IC4E '19.
4. Faloutsos et al. (2019). *Classical and Contemporary Approaches to Big Time Series Forecasting.* SIGMOD '19.

## License

Add a license of your choice (for example MIT) or state that this project is for academic use only.
