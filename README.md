# python-dictionary-practice
Python practice exercises demonstrating dictionary fundamentals, dynamic fee calculations (Student Card), and case-insensitive subject lookups (Marks Lookup) built in Google Colab.
# Python Dictionary Practice

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/riaz-kashif-kr/python-dictionary-practice/blob/main/dictionaries_practice.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)

Concise Python exercises practicing dictionary operations, fee calculations, and sanitized user lookups.

## Exercises

| Section | Goal | Concepts |
| :--- | :--- | :--- |
| **Basics** | Create, modify, and inspect a `student` dict | Key indexing, `len()`, `in` operator |
| **A. Student Card** | Print formatted details and compute `Subtotal` | f-strings, adding keys, arithmetic |
| **B. Marks Lookup** | Safely fetch and update subject scores | `input()`, `.strip().lower()`, `if/else` |

## Sample Output

**Student Card**
```text
Name: Heer
Grade: 11
Subjects: 3
Sibling: no
{'name': 'Heer', 'grade': 11, 'subjects': 4, 'sibling': 'no', 'fee_per_subject': 1500}
Subtotal: 6000
```

**Marks Lookup** *(input: `  Chemistry `)*
```text
Subject:   Chemistry 
91
{'maths': 78, 'physics': 90, 'chemistry': 91}
```

## Run
Click the **Open in Colab** badge above (or open [`dictionaries_practice.ipynb`](./dictionaries_practice.ipynb)) and run the cells. Try inputs like `physics`, `  Chemistry `, or `biology` at the prompt.
