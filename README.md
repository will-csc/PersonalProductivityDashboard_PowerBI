# 📊 Personal Productivity Dashboard

A project developed in **Power BI** to monitor personal performance and productivity over time.  
The goal is to transform everyday data into **visual and practical insights**, making it easier to track goals and time spent on different activities.

## 📷 Overview
<img width="1399" height="788" alt="image" src="https://github.com/user-attachments/assets/162cfa51-fb9d-4c82-99b7-18e507c2e1de" />

---

## 🧠 Objective

The **Personal Productivity Dashboard** was created to:
- Evaluate weekly performance;
- Measure time spent on tasks;
- Compare productivity between periods;
- Track progress on long-term goals.

---

## ⚙️ Features

- **📅 Weekly Productivity:** Horizontal graph showing the volume of tasks completed per day.  
- **🥧 Task Distribution:** Pie chart showing the percentage of each type of task (study, wellness, goals, etc.).
- **🎯 Long-Term Task Goal:** Progress bar indicating the percentage completed and the number of tasks performed.  
- **⏱️ Time Spent:** Display of total time invested in the period, compared to the previous month.
- **📈 Performance Indicators:** Cards with month-to-month percentage variation.

---

## 🧮 Key DAX Measures

```DAX
-- Percentage of Goal
Percentage_Goal = DIVIDE([Number_of_Long-Term_Tasks_Completed], [Number_of_Long-Term_Tasks], 0)

-- Productivity (%)
Productivity = DIVIDE([Tasks_Completed], [Total_Tasks], 0)

-- Time Spent (hours)
Time_Spent = SUM(BD_Completed[Time_Spent])

Translated with DeepL.com (free version)
```

## 🧰 Tools Used

- Power BI Desktop
- Linguagem DAX
- Modelagem de Dados
- Design de Dashboards
