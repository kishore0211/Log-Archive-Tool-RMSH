# Log Archive Tool

A simple command-line log archiving tool built using Bash scripting on Linux.

This project archives logs from a specified directory into compressed `.tar.gz` files. Each archive is given a timestamp-based filename, and the operation is recorded in a history log.

## Project Information

- **Roadmap.sh Project:** [Log Archive Tool](https://roadmap.sh/projects/log-archive-tool)
- **GitHub Repository:** [Log-Archive-Tool-RMSH](https://github.com/kishore0211/Log-Archive-Tool-RMSH)

## Features

- Accepts a log directory as a command-line argument.
- Validates whether the provided directory exists.
- Compresses log files into `.tar.gz` archives.
- Generates filenames using the current date and time.
- Stores archives in a dedicated directory.
- Records archive operations with timestamps in a history log.

## Requirements

- Linux environment
- Bash
- tar
- date

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/kishore0211/Log-Archive-Tool-RMSH.git
```

**2. Navigate to the project directory**

```bash
cd Log-Archive-Tool-RMSH
```

**3. Make the script executable**

```bash
chmod +x log-archive
```

## Usage

Run the script by providing the directory containing the logs:

```bash
./log-archive <log-directory>
```

### Example

```bash
./log-archive /var/log
```

You can also test it using your own directory:

```bash
mkdir -p ~/test-logs
echo "Sample log entry" > ~/test-logs/application.log

./log-archive ~/test-logs
```

## Output

The tool creates the following directory structure in the current working directory:

```text
log-archive-lab/
├── archives/
│   └── logs_archive_YYYYMMDD_HHMMSS.tar.gz
└── archive_history.log
```

### Example Archive Filename

```text
logs_archive_20261212_100648.tar.gz
```

### Archive History

Each successful archive operation is recorded in `archive_history.log`.

Example:

```text
[2026-12-12 10:06:48] Created log-archive-lab/archives/logs_archive_20261212_100648.tar.gz from /home/user/test-logs
```

## Error Handling

If no directory is provided or the specified directory does not exist, the script displays:

```text
Usage: log-archive <log-directory>
```

The script exits with an error status when the input is invalid.

## What I Learned

Through this project, I practised:

- Linux command-line fundamentals.
- Bash scripting and variables.
- Command-line arguments.
- Conditional statements and directory validation.
- File and directory management.
- Log compression using tar and gzip.
- Generating timestamps using the date command.
- File redirection and logging.
- Git and GitHub fundamentals.

## Author

**Kishore Sivamaniraj**

[GitHub Profile](https://github.com/kishore0211)

---

*Completed as part of the Roadmap.sh DevOps Projects learning journey.*
