# Has Internet Humour Become More Absurd and Ironic?

### A Temporal Analysis of Know Your Meme Entries from 2005 to 2025

## Project Overview

Internet memes are an important part of digital culture, reflecting how people communicate, express ideas, and engage with humour online. This project investigates how the composition of internet humour has changed between 2005 and 2025, with particular attention to absurdist/surreal and ironic/meta humour.

Using documented meme entries from Know Your Meme (KYM), the study combines manual annotation, statistical analysis, and machine learning to examine changes in humour categories over time.

## Research Questions

- How has the distribution of different humour categories changed between 2005 and 2025?
- Has absurdist/surreal humour become more prominent over time?
- Has ironic/meta humour increased or decreased?
- Has reference/parody/satire-based humour remained prominent?
- Can text-based machine-learning models identify patterns associated with Absurdist/Ironic humour?

## Dataset

The project uses the **SemioMeme dataset**, which contains documented meme entries sourced from Know Your Meme (KYM).

- Initial dataset: 16,974 entries
- Cleaned dataset: 13,402 meme entries
- Study period: 2005–2025
- Manually annotated sample: 1,260 entries (60 per year)

The unit of analysis is a documented meme entry or format, rather than an individual social-media post.

## Methodology

The project follows three main approaches:

**1. Manual Annotation and Statistical Analysis**

A sample of 1,260 meme entries was manually classified into seven primary humour categories. Inter-annotator reliability was assessed using Cohen's kappa. Statistical tests and logistic regression were used to examine changes in category distributions and temporal trends.

**2. Machine-Learning Classification**

Three classification algorithms were evaluated:

- Logistic Regression
- Linear Support Vector Machine (SVM)
- Complement Naive Bayes

TF-IDF was used to represent textual features, including meme titles, tags, descriptions, and OCR-derived text. The seven categories were grouped into two classes: Absurdist/Ironic and Non-absurdist.

**3. Model-Assisted Analysis**

The selected classifier was applied to the remaining entries in the cleaned dataset to explore broader temporal patterns. These predictions were treated as supplementary evidence rather than a replacement for the human-annotated analysis.

## Key Findings

- Absurdist/surreal humour increased from **9.22% (2005–2019) to 32.22% (2020–2025)**.
- Ironic/meta humour decreased from **23.22% to 7.22%**.
- Reference/parody/satire remained the largest category, with no statistically significant change between the two periods.
- The combined share of absurdist/surreal and ironic/meta humour increased from **32.44% to 39.44%**, mainly driven by the rise in absurdist humour.
- The temporal machine-learning model achieved a macro F1-score of **54.01%**, indicating limited generalisation to newer meme entries.

Overall, the findings suggest that absurdist humour has become more prominent in the documented meme entries studied, rather than both absurdist and ironic humour increasing together.

## Demonstration Video
[Watch the demonstration video](https://mahindraecolecentrale-my.sharepoint.com/:v:/g/personal/se24ucse120_mahindrauniversity_edu_in/IQBFaKh0xnsnSI0UFdaJWEK4AYZeBSu7lIAf5PMlo2DY9vs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=NGXrSz)

## Repository Structure

```text
memeory-lane/
├── data/
│   ├── source_data.zip
│   └── Annotated Sample.csv
├── notebooks/
│   └── meme_evolution_analysis.ipynb
├── results/
├── report/
├── demo/
├── .gitignore
├── requirements.txt
└── README.md
```

## Running the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/adarsh684/memeory-lane.git
   cd memeory-lane
   ```

2. Install the required Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook in Google Colab or a local Jupyter environment.

4. Ensure the dataset and annotation files are available at the paths expected by the notebook before running the analysis.

## Team

**Memeory Lane**

