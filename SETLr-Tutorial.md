SETLr is a powerful tool for creating RDF from tabular sources. This page will teach you the fundamentals of using SETLr to create semantic extract, transform, and load (SETL) workflows. We will start with a simple example of a spreadsheet containing just a few rows and columns, gradually introducing new SETL concepts and ideas as we work with more columns. By the end you will know the principles of SETLr and how to write your own SETL scripts.

# Installation

To start, check out the code from Github, optionally create a python virtual environment, and install it using pip:

```bash
git clone git@github.com:tetherless-world/setlr.git
cd setlr

# Optional, but recommended.
virtualenv --no-site-packages venv
source venv/bin/activate

pip install -e .
```

# Sample Data

To follow along with this tutorial, copy and paste the table in Sample Data into a spreadsheet program like Excel and save it as a CSV file called social.csv in an empty directory.

| ID | Name | MarriedTo | Knows | DOB |
| --- | --- | --------- | ----- | --- |
| Alice | Alice Smith | Bob | Bob, Charles | 1/12/1983 |
| Bob | Bob Smith | Alice | Alice, Charles | 3/23/1985 |
| Charles | Charles Brown | | Alice, Bob | 12/15/1955 |
| Dave | Dave Jones | | | 4/25/1967 |

