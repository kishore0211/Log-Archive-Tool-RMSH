# Log Archive Tool

A simple command-line tool in Bash that archives and compresses logs into timestamped `.tar.gz` files, stores them in a dedicated archive directory, logs each run's date and time to a history file, and can run on a schedule via `cron`.

## Project Page & Repository
- Repository: https://github.com/kishore0211/Log-Archive-Tool-RMSH

## Requirements
- Linux/Unix environment with `bash`, `tar`, `date`, and `cron`

## Usage

Run the tool from the command line and pass the target log directory as an argument:

```bash
./log-archive <log-directory>
