# Installing and Running LogLens
 
This guide walks you through getting LogLens, running it for the first time, and fixing common problems. It is written for students and new technical staff who understand basic CSV files and have used a terminal. For an overview of what LogLens does, see the [README](../README.md).
 
## Contents
 
- [Before you begin](#before-you-begin)
- [Step 1: Get the files](#step-1-get-the-files)
- [Step 2: Open a terminal in the repository root](#step-2-open-a-terminal-in-the-repository-root)
- [Step 3: Check your Python version](#step-3-check-your-python-version)
- [Step 4: Confirm LogLens runs](#step-4-confirm-loglens-runs)
- [Step 5: Run LogLens on the sample file](#step-5-run-loglens-on-the-sample-file)
- [Step 6: Run LogLens on your own file](#step-6-run-loglens-on-your-own-file)
- [Troubleshooting](#troubleshooting)
- [Getting help](#getting-help)
 
## Before you begin
 
Requirements:
 
- **Python 3.10 or newer**
- A terminal
 
LogLens uses only the Python standard library, so you do **not** need `pip install` or any third-party packages.
 
The **repository root** is the top-level folder of the downloaded project. It contains `loglens.py`. Run all commands in this guide from there.
 
## Step 1: Get the files
 
1. Open the LogLens repository page on GitHub.
2. Download the repository as a ZIP file using the repository page's code download option.
3. Extract the ZIP file to a folder you can find again.
 
## Step 2: Open a terminal in the repository root
 
1. Open a terminal.
2. Change into the extracted folder so that your terminal is in the repository root:
 
```bash
cd path/to/loglens-folder
```
 
   Replace `path/to/loglens-folder` with the real location on your computer. Make sure the folder directly contains `loglens.py`.
 
## Step 3: Check your Python version
 
```bash
python --version
```
 
The output should show Python 3.10 or newer (for example, `Python 3.10.1`). If it does not, install a newer version of Python before continuing.
 
> **Note:** On some computers the command is `python3` or `py` instead of `python`. If `python` does not work, try one of those, and use it in place of `python` for the rest of this guide.
 
## Step 4: Confirm LogLens runs
 
```bash
python loglens.py --help
```
 
You should see the valid command-line options. If you see an error instead, go to [Troubleshooting](#troubleshooting).
 
## Step 5: Run LogLens on the sample file
 
Count the `ERROR` records in the sample data included with the repository:
 
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
 
Expected output:
 
```text
Records matching ERROR: 2
```
 
Omit `--level` to count all records:
 
```bash
python loglens.py --file data/sample_logs.csv
```
 
Expected output:
 
```text
Records matching ALL: 6
```
 
If your output matches, LogLens is working.
 
## Step 6: Run LogLens on your own file
 
1. Check that your CSV has a header row with the columns `timestamp`, `level`, and `message`, and that the levels are `INFO`, `WARN`, or `ERROR` in uppercase. See the [input format](../README.md#input-format).
2. Run LogLens with the path to your file:
 
```bash
python loglens.py --file path/to/your-log.csv --level ERROR
```
 
   Replace `path/to/your-log.csv` with the real path to your file. The `--level` option is optional; leave it out to count all records.
 
LogLens reads your file but does not change it, and it does not send your data anywhere.
 
## Troubleshooting
 
| Symptom | What to check |
|---|---|
| An error saying `loglens.py` cannot be found | Your terminal may not be in the repository root. Return to [Step 2](#step-2-open-a-terminal-in-the-repository-root). |
| An error saying your CSV file cannot be found | Check the `--file` path and the spelling of the file name, including its extension. |
| An error saying `python` cannot be found | Try `python3` or `py` instead. |
| An error when starting LogLens | LogLens requires Python 3.10 or newer. Check your version with [Step 3](#step-3-check-your-python-version). |
| A problem reading your CSV | Check that the header names and uppercase levels match the [input format](../README.md#input-format). |
 
A "cannot be found" error is usually caused by the wrong folder or path, so check those first.
 
## Getting help
 
If the steps above do not solve your problem, open an issue on the project's GitHub page and include:
 
- Your operating system and Python version
- The exact command you ran
- The full error message
- What you expected to happen
 
> **Do not post private or sensitive log data in a public issue.** Describe the problem in words and, if an example helps, include only a short, sanitized sample with private details removed.
 
