# 🏎️ Delta Time Indicator

### A Racing Sector Performance Analysis System

A Python-based racing analytics project that compares reference sector timings with driver timings to analyse performance differences across three racing sectors.

## 📌 Project Overview

The Delta Time Indicator calculates sector-wise delta times, compares lap performance, identifies time gains and losses, and presents the results through data tables and interactive visualizations.

This project is developed as an educational prototype using manually entered timing data.

## ✨ Features

- Three-sector timing comparison
- Automatic delta time calculation
- Faster, slower and equal performance classification
- Total lap time comparison
- Fastest sector identification
- Biggest sector time gain and loss analysis
- Sector-wise improvement percentages
- Input validation
- Formatted results table using Pandas
- Interactive racing analytics dashboard using Plotly

## 🧮 Delta Time Formula

**Delta Time = Driver Sector Time − Reference Sector Time**

- Negative value: Faster
- Positive value: Slower
- Zero: Same performance

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- Matplotlib
- Plotly

## ⚙️ How It Works

1. Enter reference timings for three sectors.
2. Enter driver timings for the same three sectors.
3. The program validates the input.
4. It calculates the delta time for each sector.
5. It analyses overall lap performance.
6. It displays the results in a table and interactive dashboard.

## ▶️ How to Run

1. Open the notebook in Google Colab.
2. Run the project code.
3. Enter the reference sector timings.
4. Enter your sector timings.
5. View the calculated results and dashboard.

## 📊 Sample Input

| Sector | Reference | Driver |
|---|---:|---:|
| Sector 1 | 30 | 29 |
| Sector 2 | 28 | 27 |
| Sector 3 | 32 | 31 |

**Reference Lap:** 90 seconds

**Driver Lap:** 87 seconds

**Overall Delta:** -3 seconds

**Performance:** FASTER

## 🚀 Future Enhancements

- Multiple-driver comparison
- Historical lap analysis
- Live racing telemetry integration
- Advanced performance visualizations
- Web-based racing analytics dashboard

## 📌 Project Scope

This is an educational racing analytics prototype. It currently uses manually entered timing values and does not connect to live Formula 1 telemetry or official live timing feeds.

## 👩‍💻 Author

**[Your Name]**

Python | Data Analysis | Programming

---

*Built as a learning project to explore Python programming, data analysis and racing performance visualization.*
