# Machine Learning Foundations

A mathematics-first, implementation-focused study of machine learning fundamentals.

This repository is a working record of my effort to understand the ideas behind machine learning algorithms—not only how to call them through a library, but how their mathematics translates into code and experiments.

## Learning workflow

For each topic, the intended workflow is:

1. **Understand the mathematics** — define the problem, assumptions, notation, and objective.
2. **Build intuition** — connect the equations to geometric or practical interpretations.
3. **Implement from scratch** — use Python and NumPy to make the mechanics explicit.
4. **Compare with established tools** — reproduce the result with scikit-learn where appropriate.
5. **Evaluate and reflect** — inspect errors, assumptions, limitations, and differences between implementations.

The repository accompanies my study of the [Machine Learning Specialization by DeepLearning.AI](https://www.coursera.org/specializations/machine-learning-introduction), while keeping the implementations and experiments as the primary focus.

## Topics

The planned learning sequence is:

| Area | Topics |
|---|---|
| Regression | Linear regression, cost functions, gradient descent, feature scaling, polynomial regression |
| Classification | Logistic regression, sigmoid function, decision boundaries, regularization |
| Practical ML | Data preparation, model evaluation, scikit-learn workflows |
| Experiments | Small, reproducible experiments connecting theory with implementation |

> This is a work in progress. The table describes the intended sequence, not a claim that every topic or implementation is already complete.

## Tools

- **Python** — implementation language
- **NumPy** — numerical operations and from-scratch algorithms
- **Pandas** — data handling
- **Matplotlib** — visual analysis
- **scikit-learn** — reference implementations and evaluation
- **Jupyter Notebook** — experiments and explanations

## Repository principles

- Prefer understandable implementations over clever shortcuts.
- Keep mathematical notation and code consistent.
- Make experiments reproducible and explain evaluation choices.
- Distinguish measured results from hypotheses or planned work.
- Record limitations instead of overstating conclusions.

## Getting started

Clone the repository:

```bash
git clone https://github.com/PVSSP656/ml-foundations.git
cd ml-foundations
```

Create and activate a virtual environment, then install the dependencies used by the notebooks or scripts:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

Install packages as they are introduced in the project:

```bash
python -m pip install numpy pandas matplotlib scikit-learn jupyter
```

## Learning reference

- [Machine Learning Specialization — DeepLearning.AI](https://www.coursera.org/specializations/machine-learning-introduction)
- [NumPy documentation](https://numpy.org/doc/)
- [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- [Matplotlib documentation](https://matplotlib.org/stable/)

## About

**P. V. S. Subramanya Prasad**  
Integrated MSc Mathematics student | Interested in Machine Learning, AI Engineering, and research.

This repository is actively evolving as I work through the foundations, implement algorithms, and document what I learn.
