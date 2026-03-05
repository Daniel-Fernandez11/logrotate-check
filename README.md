# LogRotateCheck

LogRotateCheck is a Bash script that helps monitor log directories and detect potential log management issues on Linux systems.

The script verifies that logrotate is installed and that its main configuration file exists. It also scans a specified directory for large log files that exceed a defined size limit and records warnings in a log file.

LogRotateCheck can be executed manually or scheduled using cron to provide periodic checks of system log directories.

# Purpose

Log files can grow quickly on Linux systems and may eventually consume significant disk space if they are not rotated properly.
LogRotateCheck provides a simple way to detect oversized log files and verify that logrotate is configured, helping system administrators maintain healthy log management.

# Usage

./logrotate-check.sh log_directory

Example:

./logrotate-check.sh /var/log

# How It Works

The script validates the input argument, verifies that the specified directory exists, checks if logrotate is installed and if its main configuration file is present, scans the directory for .log files larger than the configured size limit, and records warnings in a log file when large logs are detected.

# Logs

When large log files are detected or configuration issues are found, entries are written to:

~/logrotate-check.log

Each log entry includes a timestamp and a description of the detected issue.

# Requirements

Bash shell, Linux system, logrotate utility, cron (optional).

# Author

Jose Daniel Fernandez - GitHub: https://github.com/Daniel-Fernandez11
