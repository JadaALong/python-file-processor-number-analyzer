# Python File Processor & Number Analyzer

This project is a multi-functional Python program that allows users to write numeric input to a text file, read and validate stored values, convert them to floats, and compute the minimum, maximum, and total of the dataset. It demonstrates real-world use of Python techniques such as file handling, modular programming, exception management, loops, and data processing.

---

## 🚀 Features

- Write any number of user-provided values to a text file  
- Read and validate each line from the file  
- Convert numeric strings into floats  
- Ignore blank lines automatically  
- Detect and reject invalid (non-numeric) input  
- Compute:
  - Minimum value  
  - Maximum value  
  - Total sum  
- Organized design using multiple functions  
- Graceful error handling with try/except blocks  
- User-friendly messaging and program behavior  

---

## 🧠 Concepts Used

This project applies several core Python concepts:

- **Functions & modular programming**  
- **File handling** (`open`, read, write)  
- **Exception handling** (`try/except`)  
- **Input validation**  
- **Lists & numeric processing**  
- **Loops**  
- **Conditional logic**  
- **String sanitizing (`strip()`)**  
- **The `min()`, `max()`, and `sum()` functions**  

---

## 📁 File Overview

- `main.py` — Contains the full program including:
  - `write_file()` → Writes numbers to a file  
  - `read_file()` → Reads and validates file input  
  - `min_max()` → Returns minimum and maximum  
  - `main()` → Controls overall program flow  

- `file1.txt` — Data file used to store user input

---

## 📘 How the Program Works

1. The user chooses whether to write new numbers to `file1.txt`.  
2. If yes, the program prompts for a number count and collects values.  
3. The program reads all numbers from the file, validating them one by one.  
4. Non-numeric or empty lines are skipped or rejected.  
5. The validated numbers are converted into a list of floats.  
6. The program calculates:
   - Minimum  
   - Maximum  
   - Total  
7. Results are displayed cleanly to the user.

---

## 🖥 Sample Output

