## RIWI Sport — Data Analysis
This repository contains the data analysis for RIWI Sport, implemented using Python in a Jupyter Notebook.

## What's in This Project
Analysis Notebook: notebook/analysis.ipynb

SQL script with schema/data: data/scrip.sql

Dependencies list: requirements.txt

## License file: LICENSE

## Prerequisites
Python 3.8 or higher

pip (Python package manager)

(Optional) PostgreSQL if you want to restore and use the database locally

Installation and Setup (Quick Steps)
Clone the repository and enter the folder:

Bash

git clone 
cd Data-Analytics-Riwi-sport
Create and activate a virtual environment (recommended):

Bash

python -m venv venv
source venv/bin/activate     # Linux / macOS
# .\venv\Scripts\activate  # Windows (PowerShell/CLI)
Install dependencies:

Bash

pip install -r requirements.txt
Restore the database (Optional):

Bash

# Create the database
createdb riwi_sport
# Restore data/schema
psql -d riwi_sport -f data/scrip.sql
If the createdb or psql commands are not available, ensure PostgreSQL is installed and in your system's PATH.

## Environment Variables (Optional for DB connection): Create an .env file in the root directory with:

DB_HOST=localhost
DB_PORT=5432
DB_NAME=riwi_sport
DB_USER=your_username
DB_PASSWORD=your_password
Running the Notebook
Start Jupyter (Notebook or Lab):

Bash

jupyter notebook   # or: jupyter lab
In the Jupyter interface, open notebook/analysis.ipynb.

Execute the cells:

To run all cells at once: "Kernel" -> "Restart & Run All".

Or, execute cells one by one using Shift+Enter.

Note: If the plots do not display, add %matplotlib inline in an initial cell.

## Project Structure
Data-Analytics-Riwi-sport/
├── LICENSE
├── README.md
├── requirements.txt
├── data/
│   └── scrip.sql
└── notebook/
    └── analysis.ipynb
Main Dependencies
The dependencies are listed in requirements.txt. The most frequently used in the notebook include:

pandas

numpy

matplotlib

seaborn

sqlalchemy

psycopg2-binary

python-dotenv

Common Issues and Solutions
DB connection error: Check that PostgreSQL is running and that the credentials in the .env file are correct.

Library import error: Make sure your virtual environment is active and that you have installed the dependencies (pip install -r requirements.txt).

Notebook doesn't run: Restart the kernel and execute the cells in order.

## Contributing / Support
If you find a bug or want to suggest improvements, please open an issue in the repository. For contributions, create a fork and submit a pull request.

License
This repository is licensed under the terms indicated in the LICENSE file.

## AUTHOR
Daniela Martinez Quinto