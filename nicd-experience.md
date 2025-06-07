Welcome to the nicd wiki!

I like the tutorial site created by Lindo and I am attempting to do same or similar.

This wiki provides a step-by-step guide to setting up and running your data science project using Conda, Jupyter, and GitHub.

## 📘 Contents

- [Getting Started](Getting-Started)
- [Setting Up the Environment](Setting-Up-the-Environment)
- [Running the Project](Running-the-Project)
- [Troubleshooting & Tips](Troubleshooting-&-Tips)

---

Need help or want to contribute? Please raise an issue or submit a pull request.

# Getting Started

Follow these instructions to set up the project locally on your machine.

## ✅ Prerequisites

- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Anaconda](https://www.anaconda.com/)
- Python 3.10+
- Git

## 📥 Clone the Repository

```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

## Project structure

my_project/
│
├── environment.yml
├── data/
├── notebooks/
├── scripts/
├── README.md
└── .gitignore

---

## ⚙️ 3. `Setting-Up-the-Environment.md`

```markdown
# Setting Up the Environment

Set up your isolated Python environment with all required packages.
```

## 1️⃣ Create the Environment

```bash
conda env create -f environment.yml

conda activate my_project_env

## Activate the environment

conda activate my_project_env

## Add Environment to Jupyter (optional)

python -m ipykernel install --user --name=my_project_env

```
This lets you select the environment as a kernel in Jupyter.
