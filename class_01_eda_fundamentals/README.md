# Week 12 Class 1 — Wine Chemistry EDA

## Question and context

This independent exploratory data analysis (EDA) investigates the chemical measurements recorded for 178 wine samples in `uci_wine_public.csv`. Each row represents one sample. The `sample_id` field is an identifier and `target` contains three integer-coded classes (0, 1 and 2). The class field is used only for descriptive comparisons; no classifier is trained and no causal conclusions are made.

The three measurable analytical questions are:

1. **How are alcohol and color intensity distributed across all 178 wine samples?** Required fields: `alcohol` and `color_intensity`. The analysis uses descriptive statistics and a histogram of alcohol.
2. **Do the recorded alcohol and color-intensity measurements differ descriptively among target classes 0, 1 and 2?** Required fields: `target`, `alcohol` and `color_intensity`. The analysis compares class-wise summaries and displays color intensity by class with a boxplot.
3. **How does proline vary across the three target classes, and are any observations flagged as unusually low or high by the IQR screening rule?** Required fields: `target` and `proline`. The analysis compares class-wise summaries and checks IQR fences without automatically deleting observations.

## Data quality audit

The supplied CSV contains **178 rows and 15 columns**. It has 14 numeric columns and one object/string identifier column (`sample_id`). There are **zero missing cells**, **zero duplicate `sample_id` values** (178 unique IDs), and **zero duplicate complete rows**. The 13 chemical measurement columns contain no negative values. The `target` counts are 59 for class 0, 71 for class 1 and 48 for class 2.

These checks describe the supplied file; they do not prove that measurements were collected accurately, that identifiers are authentic, or that the sample is free from transcription, selection or measurement bias. IQR flags are prompts for review, not proof of erroneous measurements. No valid extremes were silently removed. The CSV does not specify measurement units, so results are reported in the dataset's recorded scale rather than assigning unsupported units.

## Evidence-based findings

1. **Alcohol differs descriptively among the target classes.** Mean alcohol is **13.74** in class 0, **12.28** in class 1 and **13.15** in class 2. This is a descriptive difference only; other characteristics may differ between the groups, and the comparison does not show that class membership causes alcohol differences.
2. **Mean color intensity is highest in class 2.** The class-wise means are **5.53** for class 0, **3.09** for class 1 and **7.40** for class 2. The boxplot is needed to consider within-class spread and overlap; means alone do not describe every sample, and the recorded units are not documented in the CSV.
3. **Proline varies substantially across the dataset.** The overall observed range is **278 to 1,680** in the dataset-reported scale. Class-wise means are **1,115.71** (class 0), **519.51** (class 1) and **629.90** (class 2). This variation may reflect genuine chemical differences or other data-collection factors. IQR screening cannot establish that an extreme value is an error; checking original laboratory records and provenance information would help.

**Overall limitation:** the supplied CSV does not include measurement-unit metadata or the provenance sheet referenced in the Student Lab Guide. Findings are therefore limited to the recorded values and supplied class codes. This is preliminary EDA, not a causal or predictive study.

## Run

1. Open a terminal in the `class_01_eda_fundamentals/` folder.
2. Create a virtual environment:
   - Windows: `py -m venv .venv` then `.venv\\Scripts\\activate`
3. Install the dependencies: `pip install -r requirements.txt`
4. Start Jupyter: `jupyter notebook`
5. Open `Week12_Class1_Wine_Chemistry_EDA_Completed.ipynb` and choose **Run All**. The CSV is included in this same folder and the notebook searches for it there.

The `eda_investigation_STARTER.ipynb` is retained as the supplied starter file. The completed analysis is in `Week12_Class1_Wine_Chemistry_EDA_Completed.ipynb`.

## Files in this folder

- `uci_wine_public.csv` — supplied dataset used for the analysis.
- `eda_investigation_STARTER.ipynb` — original starter notebook.
- `Week12_Class1_Wine_Chemistry_EDA_Completed.ipynb` — completed EDA notebook.
- `requirements.txt` — Python dependencies.
- `Week12_Class1_Student_Lab_Guide.docx` — original student lab instructions.
- `README.md` — this completed project guide and findings.

## GitHub PR

- Branch: `feature/week12-class01-eda`
- PR URL: **Add the URL of your own Pull Request after creating it.**
- Summary: This work adds three measurable EDA questions, reproducible schema and data-quality checks, descriptive summaries, labelled plots using different chart types, three evidence-based findings with limitations, and source/assumption documentation. No classifier is trained, no causal claims are made, and no observations are automatically removed.
- Reviewer checks: confirm the notebook runs from top to bottom, verify the CSV path, inspect the audit and descriptive tables, check plot labels and units caveat, and review the cautious interpretation of findings.

From the repository root, use the workflow specified in the Student Lab Guide (adjusting the path only if your repository layout differs):

```bash
git switch -c feature/week12-class01-eda
git add class_01_eda_fundamentals/
git commit -m "feat: investigate wine data for class 1"
git push -u origin feature/week12-class01-eda
```

Open a Pull Request from this feature branch to your own `main` branch. Do not merge until review. Add your student name, date and PR URL to the notebook before submission.
