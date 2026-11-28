<p align="center">
  <img src="assets/icons/mentalstats_icon.webp" alt="MentalStats logo" width="120">
</p>

<h1 align="center">MentalStats</h1>

<p align="center">Student Mental Health Statistics — an interactive web dashboard</p>

<p align="center">
  <a href="https://kylecodesalot.github.io/MentalStats/"><strong>View the live site »</strong></a>
</p>

---

## About the Project

MentalStats is a web dashboard that visualizes survey data on university student mental health. It turns 310 survey responses collected between July and November 2020 into interactive charts that show student stress levels, how often students sought consultations, and how stress differs by age, gender, and course/program.

Every chart reads directly from the project's dataset, and most of them can be filtered by month range or re-sorted, so visitors can explore the data for themselves.

## Pages

| Page | What it shows |
| --- | --- |
| **Dashboard**<br>`index.html` | • Four summary indicators: stress trend, consultation trend, peak month of consults, and peak month of stress<br>• Monthly consults compared with the average stress score, filterable by start and end month<br>• Population vs. sample size chart |
| **Analytics**<br>`analytics.html` | • Monthly consults vs. average stress score<br>• Stress severity distribution, sortable by severity or count<br>• Number of consults per day of the week, filterable by month range and sortable |
| **Demographics**<br>`demographics.html` | • Age distribution of respondents<br>• Gender breakdown<br>• Number of respondents per course/program<br>• Average stress index by course and gender |
| **Explore**<br>`explore.html` | • Table of every survey response<br>• Filters for month range, course, gender, and stress level, plus sorting by score<br>• Live results count and a Reset Filters button |

### Stress Severity Levels

Each response's Stress Index Score (0–100) is grouped into one of five levels, used in the Analytics and Explore pages:

| Level | Stress Index Score |
| --- | --- |
| Low | 0 – 20 |
| Mild | 21 – 40 |
| Moderate | 41 – 60 |
| High | 61 – 80 |
| Severe | 81 – 100 |

## Dataset

The charts use `Final Combined Dataset.csv`, which contains 310 survey responses from July to November 2020, combined from the two original datasets kept in the `original_cvs/` folder.

| Column | Description |
| --- | --- |
| Timestamp | Date and time the response was recorded |
| Age | Age of the respondent |
| Course/Program | The respondent's field of study |
| Gender | The respondent's gender |
| Stress Index Score | Stress score from 0 to 100 |

### Sources

- [Borealis: University Student Mental Health](https://borealisdata.ca/dataset.xhtml?persistentId=doi:10.5683/SP3/VEIBVL)
- [Kaggle: Student Mental Health](https://www.kaggle.com/datasets/shariful07/student-mental-health)

## Built With

- **HTML5** — page structure
- **CSS3** — dark theme, responsive layout for desktop, tablet, and phone
- **JavaScript** — data processing, filters, and sorting
- **[D3.js v7](https://d3js.org/)** — loading the CSV and drawing every chart
- **[Google Fonts (Roboto)](https://fonts.google.com/specimen/Roboto)** — typography
- **GitHub Pages** — hosting

## Project Structure

```
MentalStats/
├── index.html                   Dashboard page
├── analytics.html               Analytics page
├── demographics.html            Demographics page
├── explore.html                 Explore page (data table)
├── style.css                    Shared styles and theme colors
├── Final Combined Dataset.csv   Dataset used by all charts
├── assets/
│   └── icons/                   Logo and menu icons
└── original_cvs/                Original source datasets
```

## Running Locally

The pages load the CSV file with JavaScript, so opening `index.html` directly from your file explorer will not show the charts. Run the project through a local web server instead, using either option below.

### Option 1: VS Code Live Server

1. Install the **Live Server** extension in Visual Studio Code.
2. Open the project folder in VS Code.
3. Right-click `index.html` and choose **Open with Live Server**.

### Option 2: Python

1. Open a terminal in the project folder.
2. Run the command below:
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

> An internet connection is needed either way, because D3.js and the Roboto font load from online CDNs.

## Deployment

The site is hosted on GitHub Pages from the `main` branch (`/ (root)` folder). Every push to `main` rebuilds and republishes the site automatically, usually within a minute or two.

## Disclaimer

This website is for educational purposes only. It is not intended for actual use, and it does not intend to be used for fraud or any other illegal purpose. The data and charts are not medical advice or a diagnostic tool.

## Author

**Prinze Kyle Santiago** — BSIT-3A
