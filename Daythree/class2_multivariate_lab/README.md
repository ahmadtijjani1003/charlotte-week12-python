# Class 3 Independent Investigation — Wine

**Charlotte Project · Week 12**

## 1. Purpose

This project investigates the bundled, unmodified Wine dataset using multivariate exploratory data analysis (EDA).

The purpose is to understand how different wine measurements relate to one another, compare relationships across the three original wine classes, identify possible confounding effects, and communicate evidence-based findings.

The investigation uses correlation, descriptive statistics, group comparisons, and visualisations. These methods help identify patterns in the data, but they cannot prove that one variable causes a change in another.

## 2. Dataset source

- **File:** `03_DATA/wine_UCI_sklearn_PUBLIC_unmodified.csv`
- **Dataset:** Wine dataset associated with the scikit-learn teaching dataset.
- **Dataset size:** 178 observations and 14 columns.
- **Variables:** 13 numerical wine measurements and one original class label (`class_label`).
- **Original class distribution:**
  - Class 0: 59 observations.
  - Class 1: 71 observations.
  - Class 2: 48 observations.

The supplied CSV is included unchanged. The original dataset should not be overwritten or modified.

## 3. Project structure

```text
class2_multivariate_lab/
├── 03_DATA/
│   └── wine_UCI_sklearn_PUBLIC_unmodified.csv
├── guides/
│   └── Week12_Class3_Independent_Lab_Guide.docx
├── lab/
│   └── class2_multivariate_lab.ipynb
├── README.md
└── requirements.txt
```

## 4. Analytical questions

**Question 1:**

How are alcohol, flavanoids, and total phenols related across the full Wine dataset, and do the relationships between these measurements look similar within each of the three original wine classes?

**Question 2:**

How are colour intensity, hue, and proline related across the full Wine dataset, and do these relationships change when the data is compared separately within each original wine class?

**Why are these questions meaningful?**

These questions examine several wine measurements together rather than studying each variable in isolation. Comparing overall patterns with patterns within each class helps determine whether a relationship observed in the full dataset is also present within individual groups.

This comparison also helps identify whether class grouping may influence the apparent relationship between two measurements.

## 5. Required work completed

The investigation includes:

- Inspection of all variables and their data types.
- Checks for missing values and duplicate records.
- Examination of numerical distributions and original class sizes.
- Correlation analysis of selected wine measurements.
- Overall and within-class relationship comparisons.
- Labelled charts showing selected relationships.
- A confounding check considering the possible influence of wine class.
- Three evidence-based findings and two limitations.
- An explanation of insufficient evidence and a follow-up investigative question.

## 6. Reproduction steps

1. Keep the supplied project folder structure unchanged.
2. Open a terminal in the project folder.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `lab/class2_multivariate_lab.ipynb`.
6. Run all notebook cells from top to bottom.

The notebook uses a relative dataset path:

```python
DATA_PATH = Path('../03_DATA/wine_UCI_sklearn_PUBLIC_unmodified.csv')
```

If the notebook or CSV is moved, update the path accordingly.

## 7. Key findings

**Finding 1: Flavanoids and total phenols have a strong positive relationship overall.**

The overall Pearson correlation is approximately **0.865**, indicating a strong positive relationship between flavanoids and total phenols across the full dataset.

However, the relationship is weaker in Class 2, where the within-class correlation is approximately **0.239**. This suggests that the overall relationship does not necessarily describe every wine class equally well.

**Finding 2: Colour intensity and hue have a negative relationship overall.**

The overall Pearson correlation is approximately **-0.522**, indicating a moderate negative relationship between colour intensity and hue.

When the data is separated by class, the relationship is close to zero in Classes 0 and 1. This suggests that the overall pattern may partly reflect differences between the original wine classes rather than a consistent relationship within every class.

**Finding 3: Alcohol and flavanoids have a weak positive relationship overall.**

The overall Pearson correlation is approximately **0.237**, indicating a weak positive relationship between alcohol and flavanoids.

The strength of this relationship differs across the original classes. Therefore, using the overall correlation alone could hide differences between the groups.

These findings describe associations in this dataset. They do not establish that changes in one measurement cause changes in another.

## 8. Limitations

**Limitation 1: Group sizes are relatively small.**

The three groups contain 59, 71, and 48 observations respectively. These group sizes allow exploratory comparisons, but the within-class correlations may be sensitive to individual observations. The results should therefore be interpreted cautiously.

**Limitation 2: Correlation does not establish causation.**

The analysis identifies statistical relationships but cannot establish that one wine measurement causes another to change. Other measured or unmeasured factors may influence the observed patterns.

Additionally, Pearson correlation mainly measures linear relationships, so it may not fully describe non-linear patterns.

## 9. Confounding check and evidence interpretation

Wine class may be associated with several measurements at the same time. For example, differences in flavanoids, total phenols, colour intensity, and hue between classes may influence the overall correlations.

Comparing overall correlations with within-class correlations helps investigate this possibility.

If an overall relationship becomes weaker or changes direction after splitting the dataset by class, this suggests that differences between classes may contribute to the overall pattern.

However, this comparison does not prove that class is the only explanation. Other measured or unmeasured factors may also influence the relationships.

**Where is the evidence insufficient?**

The analysis cannot establish the causes of differences between wine measurements. It also cannot determine whether the observed relationships apply to all wines outside this dataset. The relatively small class groups and possible non-linear relationships limit the strength of conclusions.

## 10. Next investigative question

Would the relationships between alcohol, flavanoids, total phenols, colour intensity, and hue remain similar if additional wine samples were collected and the analysis controlled for other relevant wine characteristics?

A future investigation could use a larger dataset, examine additional variables, and compare Pearson and Spearman correlations to explore both linear and monotonic relationships.

## 11. GitHub submission

The project should be submitted through an individual GitHub repository.

Required steps:

1. Create the class-specific feature branch.
2. Add the notebook, README, requirements file, and permitted dataset.
3. Commit the completed work.
4. Push the feature branch to GitHub.
5. Open a Pull Request for review.
6. Confirm that the notebook runs from top to bottom using the supplied relative paths.

Do not commit instructor solutions, passwords, API keys, private keys, or other secrets.

---

**Conclusion**

This investigation demonstrates how multivariate EDA can reveal relationships between wine measurements and how those relationships may change when the data is separated into groups. It also demonstrates why analysts should examine group sizes, possible confounding, and limitations before drawing conclusions. All findings are exploratory and should not be interpreted as proof of causation.
