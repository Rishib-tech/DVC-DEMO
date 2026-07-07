# Data Version Control (DVC) Demo

A simple beginner-friendly project demonstrating how to use **DVC (Data Version Control)** with **Git** to track changes in datasets.

## Project Overview

This repository shows how to:

* Initialize a DVC project
* Track a dataset using DVC
* Commit DVC metadata with Git
* Modify the dataset and create a new version
* Push code and DVC files to GitHub

The purpose is to understand how Git and DVC work together:

* **Git** tracks code and lightweight metadata (`.dvc` files).
* **DVC** tracks large datasets and their versions without storing them directly in Git.

## Repository Structure

```text
.
├── data/
│   └── data.txt
├── data.dvc
├── .dvc/
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Initialize DVC (if creating a new project)

```bash
dvc init
git add .
git commit -m "Initialize DVC"
```

### 3. Track a dataset

```bash
dvc add data/data.txt
git add data.dvc .gitignore
git commit -m "Track dataset with DVC"
```

### 4. Modify the dataset

Make changes to `sample.csv`, then run:

```bash
dvc add data/sample.csv
git add data.dvc
git commit -m "Update dataset version"
```

## What You'll Learn

* Why Git alone is not ideal for versioning large datasets
* How DVC tracks data independently of Git
* How dataset versions evolve over time
* The relationship between Git commits and DVC metadata

## Technologies Used

* Git
* DVC (Data Version Control)
* GitHub

## License

This project is intended for learning and demonstration purposes.