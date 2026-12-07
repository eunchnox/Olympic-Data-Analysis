# 🏅 Jean's Python Learning Portfolio

**Freshman | Bioscience and Biotechnology Student | Python Beginner**

Hello! I am Jean. I am a first-year Bioscience and Biotechnology student. I am interested in learning how Python can help us explore and understand real-world data.

---

## 🏃 My First Python Data Story

### Age Differences and Sports Distribution in the Summer and Winter Olympics

### 1. My Question

I wanted to explore whether athletes' ages differ between the Summer and Winter Olympics and whether the sports offered in the two seasons have different distributions.

**Research question:**

How do the average ages of athletes and the distribution of sports differ between the Summer and Winter Olympics?

### 2. My Dataset

I used the **120 Years of Olympic History: Athletes and Results** dataset from Kaggle.

The dataset contains historical Olympic athlete and event information from 1896 to 2016. The main file, `athlete_events.csv`, includes:

- Athlete ID and name
- Sex
- Age
- Height and weight
- Team and National Olympic Committee (NOC)
- Olympic year and season
- Host city
- Sport and event
- Medal result

📁 Dataset: [120 Years of Olympic History: Athletes and Results on Kaggle](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)

**Data file used:** `athlete_events.csv`

### 3. Python Tools I Used

I completed the analysis in **Google Colab**.

Python packages:

- `pandas`
- `matplotlib`

The notebook reads the CSV file, checks the data, compares the average athlete age by Olympic season, and counts the sports represented in each season.

### 4. My Analysis

I focused on two comparisons:

1. **Average athlete age:** I compared the average age of athletes in the Summer and Winter Olympics. Rows without an age value were excluded from this calculation.
2. **Sports distribution:** I counted how many different sports were represented in each Olympic season.

The notebook creates charts to help show these comparisons. The results should be interpreted as patterns in this dataset, not as proof that the Olympic season itself causes age differences.

### 5. My Results

After running the notebook, add your actual results here:

- Average age in the Summer Olympics: **[add result]**
- Average age in the Winter Olympics: **[add result]**
- Number of sports in the Summer Olympics: **[add result]**
- Number of sports in the Winter Olympics: **[add result]**

The charts and calculated values in the notebook can be used to describe the main differences. I will write my conclusion after checking the output.

### 6. Three Pieces of Code I Can Explain

#### A. Reading the dataset

```python
df = pd.read_csv("athlete_events.csv")
```

This command reads the CSV file and stores the table in a pandas DataFrame called `df`.

#### B. Calculating average age by season

```python
df.groupby("Season")["Age"].mean()
```

`groupby("Season")` separates the rows into Summer and Winter groups. `["Age"].mean()` calculates the average age in each group.

#### C. Counting sports by season

```python
df.groupby("Season")["Sport"].nunique()
```

This counts the number of different sports in each season. `nunique()` counts unique values, so a sport is counted once in each season.

### 7. How I Used Generative AI

I used generative AI as a learning assistant to help me plan the analysis, understand pandas commands, and troubleshoot Python code. I reviewed the suggested code and used the notebook output to check the results.

**Example prompt:**

> How can I use pandas to compare the average athlete age in the Summer and Winter Olympics?

**What I learned:**

I learned how to read a CSV file, select columns, group data by category, calculate averages, count unique values, and create charts with Python.

---

## 📓 My Colab Notebook

The notebook for this project is available here:

[`notebook/olympic_data_story.ipynb`](notebook/olympic_data_story.ipynb)

Upload the notebook to GitHub and add a public **Open in Colab** link here if required.

---

## 🙋 About Me

I am a first-year Bioscience and Biotechnology student. This is one of my first Python data-analysis projects.

I hope to learn more about using data analysis to explore questions related to science, sports, and everyday life.

---

*Introduction to Python - Final Project - 2026*
