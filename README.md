<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/kku-logo-dark.png" />
    <img src="assets/kku-logo-light.png" alt="King Khalid University logo" height="120" />
  </picture>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mubsir-logo-dark.png" />
    <img src="assets/mubsir-logo-light.png" alt="Mubsir logo" height="120" />
  </picture>
</p>

<h1 align="center">AI-Based Detection of Channel-Rotating, Low-and-Slow Insider Data Exfiltration</h1>

<p align="center">
  <strong>MUBSIR (مُبصر): small daily leaks, seen as one pattern across e-mail, USB and web</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white" alt="Python 3" />
  <img src="https://img.shields.io/badge/Model-LightGBM-success" alt="LightGBM model" />
  <img src="https://img.shields.io/badge/Explainability-SHAP-purple" alt="SHAP explainability" />
  <img src="https://img.shields.io/badge/Dashboard-Plotly%20Dash-teal?logo=plotly&logoColor=white" alt="Plotly Dash dashboard" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql&logoColor=white" alt="PostgreSQL database" />
  <img src="https://img.shields.io/badge/Channels-Email%20%7C%20USB%20%7C%20Web-orange" alt="Email, USB and web channels" />
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-red" alt="All rights reserved" />
</p>

---

## 🎬 The Problem

A malicious insider does not need to steal everything at once. They can leak a little data each day and switch between
e-mail, USB and web uploads, so that no single day and no single channel looks suspicious.

This is what the project title describes. Low-and-slow means small amounts over many days. Channel-rotating means moving
from one way of sending data to another, such as e-mail today and USB tomorrow.

https://github.com/user-attachments/assets/0842a9c5-612f-4c8f-a83c-1609eba32a64

<p align="center">
  <i>Video length 2:28, with English subtitles. The screens in the video are illustrative.</i>
</p>

---

## 📌 Overview

**MUBSIR (مُبصر)** learns what is normal for each employee and follows small deviations as they build up over time,
across the three channels together. Every working day, each active employee receives a risk score from 0 to 100. High
scores raise an alert, and each alert comes with the main reasons behind it.

MUBSIR supports the analyst's decision. It does not block activity or disable accounts.

---

## 🏗️ System Architecture

MUBSIR runs on three separate servers: one shows the results, one keeps the data and one calculates the risk. Follow the
numbers from 1 to 7 to see how they work together.

<p align="center">
  <img src="assets/server-architecture.png" alt="Diagram of the three servers: application (Ubuntu Linux), database (Ubuntu Linux) and model (Kali Linux). 1: employee activity is stored in the database. 2: the security analyst and the administrator open the dashboard over HTTPS. 3: the application server starts the daily run. 4: the model server reads activity and baselines. 5: it writes scores, reasons and alerts back. 6: the dashboard shows the results. 7: it saves reviews and audit records." width="900" />
</p>

---

## ⚙️ Core Detection Pipeline

This section shows how MUBSIR finds a low-and-slow leak. The system repeats the same six steps for every working day. The data is
read from the database, goes through the detection service, and the results return to the same database.

```text
┌─────────────────────────────────────────────────────┐
│  STEP 1   COLLECT                                   │
│  E-mail, USB and web activity                       │
└─────────────────────────────────────────────────────┘
                          │  save
                          ▼
┌─────────────────────────────────────────────────────┐
│  DATABASE (PostgreSQL)                              │
│  Daily activity + each employee's normal behaviour  │
└─────────────────────────────────────────────────────┘
                          │  read
                          ▼
┌─────────────────────────────────────────────────────┐
│  DETECTION SERVICE                                  │
│  STEP 2   COMPARE with the employee's normal        │
│  STEP 3   CONNECT the days and channels             │
│  STEP 4   SCORE the risk and find the reasons       │
└─────────────────────────────────────────────────────┘
                          │  save
                          ▼
┌─────────────────────────────────────────────────────┐
│  DATABASE (the same one)                            │
│  STEP 5   STORE the score, the reasons and any alert│
└─────────────────────────────────────────────────────┘
                          │  show
                          ▼
┌─────────────────────────────────────────────────────┐
│  DASHBOARD                                          │
│  STEP 6   REVIEW by the security analyst            │
└─────────────────────────────────────────────────────┘
```

### Step 1: Collect the activity

MUBSIR monitors three ways data can leave an organisation. The activity is saved in the database.

| Channel | What is counted |
|---|---|
| E-mail | Messages sent to external recipients |
| USB | Files copied to removable media |
| Web | Uploads over HTTP |

### Step 2: Compare each employee with their own normal

The detection service reads the activity from the database, together with each employee's baseline: a summary of how
that employee usually behaves, taken from their earlier activity.

> **Example:** ten external e-mails in one day may be normal for a sales employee, but unusual for someone who normally
> sends two.

### Step 3: Connect the days and the channels

One small deviation means little. MUBSIR adds up the deviations over the last 5, 10 and 20 working days and looks at
the three channels together, so a low-and-slow leak becomes visible. On the dashboard, the analyst can switch between
the same three periods.

Here is a simple example of how small actions add up over 20 working days:

| | Days 1–5 | Days 6–10 | Days 11–15 | Days 16–20 |
|---|:---:|:---:|:---:|:---:|
| **What happened** | A few extra e-mails | A few files copied to USB | A few web uploads | A few extra e-mails |
| **Each day alone** | Looks harmless | Looks harmless | Looks harmless | Looks harmless |
| **All days together** | Small deviation | Growing | Growing | **Clear pattern** |

### Step 4: Calculate the risk and explain it

A machine learning model (LightGBM) turns this behaviour into a risk score from 0 to 100. A second method (SHAP) then
shows which behaviours raised or lowered the score.

Before every run, MUBSIR checks that the model files have not been changed. If they have, scoring stops.

### Step 5: Store the result and raise an alert

Every score and its main reasons are saved back to the database. What happens next depends on the risk level:

| Risk level | What MUBSIR does |
|---|---|
| Normal | Keeps monitoring |
| Suspicious | Keeps monitoring and shows the level on the dashboard |
| High | Raises an alert, unless the employee already has an active one |

### Step 6: Review by the analyst

The dashboard reads the results from the database. The analyst opens the alert, sees the reasons, investigates the
employee's activity and records a decision. The final decision is always made by a person.

---

## 🧪 Dataset Preparation

Real data about insider attacks is rarely public. MUBSIR was therefore built on CERT r6.2, a public dataset with synthetic
employee activity. The team cleaned it, then added the low-and-slow, channel-rotating attacks that it does not include. Each
attack scenario was built from five dimensions, so the attacks differ from one another.

<p align="center">
  <img src="assets/dataset-preparation.png" alt="Dataset preparation. Start: CERT r6.2 with 4,000 synthetic employees and more than 130 million log records. Stage 1, data engineering: organise the logs into one record per employee per day, learn each employee's normal behaviour, and check the records. Stage 2, attack simulation: select attackers, simulate attack scenarios, and label every attack day. Each scenario uses five dimensions: duration, off-days, channel switching, multichannel activity and stealth. Final dataset: the 995 employees who used at least two channels, with 400 simulated attackers and 595 benign employees, split into 859 for development and 136 for testing." width="900" />
</p>

> [!NOTE]
> All employees in this project are synthetic, including those in the results and the dashboard images. No real files or
> real employee data were used.

---

## 🏆 Results

The final test used 136 employees that the model had never seen: 52 simulated attackers and 84 benign employees. The test
was run once, after all decisions about the model were final.

| Attackers detected | False alerts | Median time to first alert |
| :---: | :---: | :---: |
| **48 of 52 (92.3%)** | **1 of 84 benign employees (1.2%)** | **3 working days** after the attack starts |

| Measure | Result | What it means |
|---|:---:|---|
| Precision | 97.96% | Of the employees who were flagged, how many were really attackers |
| F1-score | 95.05% | One score that balances finding attackers with avoiding false alerts |
| ROC-AUC | 0.989 | How well attackers are ranked above benign employees (1 is perfect, 0.5 is random) |

---

## 📸 Dashboard Preview

Select an image to enlarge it.

| 1. Main Dashboard | 2. Early Warning | 3. Alerts |
| :---: | :---: | :---: |
| ![Main dashboard](assets/dashboard.png) | ![Early warning](assets/early-warning.png) | ![Alerts list](assets/alerts.png) |
| *New alerts, daily risk levels and overall exposure* | *Employees to watch and where unusual activity goes* | *Risk score, priority, main reason and review status* |

| 4. Alert Details | 5. User Investigation | 6. System Overview |
| :---: | :---: | :---: |
| ![Alert details](assets/alert-details.png) | ![User investigation](assets/user-investigation.png) | ![System overview](assets/system-overview.png) |
| *What raised and what lowered the risk score* | *Channel activity, accumulated deviation and switching* | *Administrator view of alerts, accounts and monitoring* |

---

## 🔐 Security by Design

MUBSIR is designed to handle sensitive employee data, so it is protected in several layers. If one control fails, others remain.

| Layer | How it is protected |
|---|---|
| **Sign-in** | Passwords are hashed with Argon2id. Every user also needs a one-time code from an authenticator app (2FA). Five wrong passwords in a row lock the account temporarily; wrong codes are slowed down by the request limits. |
| **Access** | Analysts and administrators have separate roles and pages. Permissions are checked on the server, not only hidden in the interface. |
| **Stored data** | The names and e-mail addresses of employees and system users, 2FA secrets and analyst notes are encrypted before they are stored. Activity records are not: they keep the addresses that messages were sent to, because detection needs them. |
| **Data in transit** | Connections between the browser, dashboard, detection service and database are encrypted with TLS. |
| **Database** | The dashboard and the detection service use separate accounts, each with only the permissions it needs. |
| **Model** | The model's SHA-256 fingerprint is checked before every run. If a file was changed, scoring stops. |
| **Application** | User input is validated on the server, database queries are parameterized, and excessive requests are limited. |
| **Audit log** | Sign-ins, alert reviews and administrative actions are recorded, and the dashboard and detection accounts cannot change or delete the records. Only the database administrator could remove this protection. |

**Planned for real deployment:** verifying the sources that send activity logs, checking incoming logs, and applying data
retention rules.

---

## 👥 Project Team

| Reef Mohammad Alshehri | Ghada Sultan Alqarni |
| :---: | :---: |
| **Remas Ahmed Al-Sultan** | **Retaj Faisal Alghamdi** |
| **Shatha Ibrahim Al-Duraimi** | **Remas Mushabbab Alshahrani** |

**Supervised by:** Dr. Amani Ibraheem

---

## 🎓 Project & Acknowledgments

MUBSIR was developed as a B.Sc. Cybersecurity Capstone Project at King Khalid University, 2026.

**Dataset:** [CERT Insider Threat Test Dataset](https://kilthub.cmu.edu/articles/dataset/Insider_Threat_Test_Dataset/12841247)
r6.2, Software Engineering Institute, Carnegie Mellon University. It is not included in this repository.

**Data preparation:** [Python](https://www.python.org/), with [DuckDB](https://github.com/duckdb/duckdb), [pandas](https://github.com/pandas-dev/pandas), [NumPy](https://github.com/numpy/numpy) and [Apache Arrow](https://github.com/apache/arrow).

**Machine learning:** [LightGBM](https://github.com/lightgbm-org/LightGBM) for the detection model and [SHAP](https://github.com/shap/shap) for the explanations. [scikit-learn](https://github.com/scikit-learn/scikit-learn), [XGBoost](https://github.com/dmlc/xgboost),
[CatBoost](https://github.com/catboost/catboost) and [Optuna](https://github.com/optuna/optuna) were used to compare and tune models.

**Detection service:** [FastAPI](https://github.com/fastapi/fastapi) and [Uvicorn](https://github.com/Kludex/uvicorn).

**Dashboard:** [Dash](https://github.com/plotly/dash), [Plotly](https://github.com/plotly/plotly.py) and [Flask](https://github.com/pallets/flask), served by [Gunicorn](https://github.com/benoitc/gunicorn) and [Nginx](https://nginx.org/).

**Database:** [PostgreSQL](https://www.postgresql.org/), accessed with [SQLAlchemy](https://github.com/sqlalchemy/sqlalchemy) and [Psycopg](https://github.com/psycopg/psycopg).

**Security:** [argon2-cffi](https://github.com/hynek/argon2-cffi), [cryptography](https://github.com/pyca/cryptography), [PyOTP](https://github.com/pyauth/pyotp) and [qrcode](https://github.com/lincolnloop/python-qrcode).

**Testing and servers:** [pytest](https://github.com/pytest-dev/pytest) for testing, with servers running on [Ubuntu Linux](https://ubuntu.com/) and [Kali Linux](https://www.kali.org/).

---

## 📜 Rights and Access

© 2026 Mubsir Team. All rights reserved. No permission is given to copy, modify, distribute or use this material without
written permission from the team. See [LICENSE](LICENSE).

The King Khalid University name and logo belong to the university. Other product names belong to their owners.

For questions, collaboration or academic access, please open an issue in this repository.

> [!NOTE]
> This repository is a project showcase. The source code, trained model and detailed design are private.

---

<p align="center">
  <strong>MUBSIR: Learn. Detect. Explain.</strong>
</p>

<p align="center">
  <i>King Khalid University · 2026</i>
</p>
