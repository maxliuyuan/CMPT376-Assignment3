# LogLens

LogLens is a local, command-line Python script that **counts the records in a CSV log file**: either all of them, or only those at a chosen log level (`INFO`, `WARN`, or `ERROR`). It does not repair your file or diagnose system failures.

It is designed for students and new technical staff who understand basic CSV files and have used a terminal, but have never used LogLens before.

## Privacy

LogLens runs locally. It reads your CSV file but does not modify it, and it does not upload, transmit, or store your data outside your computer.

## Requirements

- **Python 3.10 or newer.**
- LogLens uses only the Python standard library. You do not need `pip install` or any third-party packages.

## Quick start

1. Download the LogLens repository from GitHub and extract it. See the [installation guide](docs/INSTALL.md) for step-by-step instructions.
2. Open a terminal and go to the repository root. This is the folder that contains `loglens.py`.
3. Run LogLens against the included sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv
   ```

   Expected output:

   ```text
   Records matching ALL: 6
   ```

> **Note:** On some computers the command is `python3` or `py` instead of `python`. Use whichever works on yours.

## Usage

Run all commands from the repository root.

```bash
python loglens.py --file <path-to-your-csv> [--level <LEVEL>]
```

- `--file` (required): the path to the CSV file to read.
- `--level` (optional): count only records at this level. Valid values are `INFO`, `WARN`, and `ERROR` (uppercase). If omitted, all records are counted.
- `--help`: show all valid command-line options.

To see the options in your terminal:

```bash
python loglens.py --help
```

### Examples

Count only `ERROR` records in the sample file:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records, omit `--level` as shown in the [Quick start](#quick-start).

## Input format

Your input must be a CSV file whose header row contains these column names, spelled exactly as shown:

| Column | Contents |
|---|---|
| `timestamp` | When the event happened |
| `level` | The log level: `INFO`, `WARN`, or `ERROR` (uppercase) |
| `message` | A description of the event |

A sample file is included at `data/sample_logs.csv`.

## Getting help

If something does not work, first check the [troubleshooting section](docs/INSTALL.md#troubleshooting) of the installation guide. If the problem remains, open an issue on the project's GitHub page and include:

- Your operating system and Python version
- The exact command you ran
- The full error message
- A description of what you expected to happen

> **Do not post private or sensitive log data in a public issue.** Describe the problem in words and, if an example helps, include only a short, sanitized sample with private details removed.
