# FPL20-Pandas-Filtering-and-Sorting
# -FPL20-Pandas-Filtering-and-Sorting
A Python solution using Pandas to filter student records (marks >= 60 and attendance >= 75), sort eligible students by marks descending and name alphabetically on ties, display the records and total eligible count (or No Eligible Students), and provide three sample input/output test cases covering eligible students, no eligible students, 
# FPL20: Pandas Filtering and Sorting

A Python program using **Pandas** to read student records (`name marks attendance`), filter eligible students (`marks >= 60` and `attendance >= 75`), sort them by `marks` descending and `name` alphabetically on ties, and display the eligible records along with the total eligible count (or `No Eligible Students` when none qualify).

## Requirements

- Python 3.8+
- Pandas (`pip install pandas`)

## Usage

Run the script and provide `n` on the first line followed by `n` lines of `name marks attendance` (where `marks` and `attendance` are between `0` and `100`):

```bash
python pandas_student_eligibility.py
