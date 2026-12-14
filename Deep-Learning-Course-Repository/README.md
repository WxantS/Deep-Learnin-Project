# Deep Learning — Course Repository

A personal academic repository for organizing coursework, assignments, lecture notes, laboratory exercises, experiments, and projects for the **Deep Learning** course.

> **Student:** [Your Name]  
> **University:** [Your University]  
> **Course:** Deep Learning  
> **Academic Year:** [2026–2027]  
> **Semester:** [Semester]

---

## Repository Overview

This repository is a central workspace for the entire course. It is designed to grow throughout the semester as new assignments, labs, and projects are completed.

| Section | Description |
|---|---|
| `assignments/` | Course assignments and homework |
| `lectures/` | Lecture notes, summaries, and examples |
| `labs/` | Practical laboratory exercises |
| `projects/` | Individual and group projects |
| `datasets/` | Dataset descriptions, download instructions, and small permitted samples |
| `models/` | Saved model checkpoints and model documentation |
| `experiments/` | Training runs, comparisons, and experiment logs |
| `reports/` | Final reports and supporting documents |
| `resources/` | Useful papers, links, references, and learning materials |

## Repository Structure

```text
deep-learning-course/
│
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
│
├── assignments/
│   ├── assignment-01/
│   ├── assignment-02/
│   ├── assignment-03/
│   ├── assignment-04/
│   └── assignment-05/
│
├── lectures/
│   ├── lecture-01/
│   ├── lecture-02/
│   ├── lecture-03/
│   ├── lecture-04/
│   └── lecture-05/
│
├── labs/
│   ├── lab-01/
│   ├── lab-02/
│   └── lab-03/
│
├── projects/
│   ├── project-01/
│   └── final-project/
│
├── datasets/
├── models/
├── experiments/
├── reports/
└── resources/
```

*Add more numbered folders whenever needed. The initial numbered folders are placeholders, not a statement of the total number of course tasks.*

## Recommended Folder Contents

### Assignments and Labs

Use a consistent structure inside each assignment or lab folder:

```text
assignment-01/
├── README.md
├── notebook.ipynb
├── src/
├── results/
└── report/
```

Not every task needs all these files. Keep only what is relevant.

### Projects

For larger projects, use a more detailed structure:

```text
project-name/
├── README.md
├── notebooks/
├── src/
├── data/
├── models/
├── results/
├── requirements.txt
└── report/
```

### Lectures

Suggested contents:

```text
lecture-01/
├── notes.md
├── examples.ipynb
└── resources.md
```

## Environment Setup

Python 3.10+ is recommended. Install the common course dependencies:

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter lab
```

Some assignments may require additional libraries. Add them to the relevant assignment's `requirements.txt` or update the root requirements file when they are used across the course.

## Working with Git

Use clear commit messages that describe each change:

```text
Add lecture 01 notes
Complete assignment 01
Add CNN laboratory notebook
Update final project results
Fix data preprocessing
```

## Data and Model Files

- Do not upload large datasets directly to GitHub.
- Add dataset source links and download instructions in the relevant folder.
- Do not upload private, confidential, or restricted data.
- Large model checkpoints should be stored externally when appropriate; document how to obtain them.
- Commit only files you are permitted to share.

## Academic Integrity

- Cite datasets, papers, tutorials, and reused code.
- Clearly distinguish your own work from adapted material.
- Follow the course policy for AI-assisted work and disclose assistance where required.
- Verify code and results before submission.

## Progress Tracker

Update this table as the semester progresses.

| Course component | Status | Notes |
|---|---|---|
| Assignment 01 | Not started | |
| Assignment 02 | Not started | |
| Assignment 03 | Not started | |
| Lectures | In progress | Add lecture folders as needed |
| Labs | Not started | |
| Final project | Not started | |

## Contact

**Student:** [Your Name]  
**Course:** Deep Learning  
**Institution:** [Your University]
