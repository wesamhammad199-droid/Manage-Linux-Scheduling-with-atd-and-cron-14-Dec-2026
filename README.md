# Linux Advanced Case Study 01
## Task Automation with atd and cron

## Project Overview
This project demonstrates how to manage one-time and recurring scheduled tasks in Linux using `atd` and `cron`.

The case study covers scheduling background jobs, monitoring job queues, configuring recurring tasks, verifying execution, and cleaning up scheduled jobs.

## Objectives
- Manage Linux scheduling services (`atd` and `cron`).
- Schedule one-time jobs using the `at` utility.
- Monitor and cancel pending jobs using `atq` and `atrm`.
- Configure recurring tasks using `crontab`.
- Verify scheduled task execution.
- Clean up test jobs to prevent unnecessary log entries.

## Prerequisites
- Linux operating system.
- Terminal access.
- `at` utility installed.
- `cron` service available.
- Basic knowledge of Linux commands and systemd.

---

## Task 1: Inspect atd Daemon State

Check whether the `at` utility is installed:

```bash
which at
```

Check the status of the `atd` service:

```bash
sudo systemctl status atd
```

Start the service if it is inactive:

```bash
sudo systemctl start atd
```

Verify that the service is active:

```bash
sudo systemctl status atd
```

## Task 2: Schedule a One-Time Task

Schedule a job to execute after 2 minutes and create `/tmp/at-test.txt`:

```bash
echo "date > /tmp/at-test.txt" | at now + 2 minutes
```

This command submits the job non-interactively through standard input.

## Task 3: Audit and Verify One-Time Jobs

List pending jobs:

```bash
atq
```

Identify the Job ID from the output.

Wait for the scheduled execution time, then verify the file:

```bash
ls -l /tmp/at-test.txt
```

Display its contents:

```bash
cat /tmp/at-test.txt
```

## Task 4: Manage and Cancel Queued Jobs

Schedule a new job to execute after 5 minutes:

```bash
echo "echo 'This is an at job test'" | at now + 5 minutes
```

List the job queue:

```bash
atq
```

Copy the generated Job ID and cancel the job:

```bash
atrm JOB_ID
```

Replace `JOB_ID` with the actual job number.

Verify that the job has been removed:

```bash
atq
```

## Task 5: Inspect cron Daemon State

Check the cron service:

```bash
sudo systemctl status crond
```

On distributions that use the service name `cron`, use:

```bash
sudo systemctl status cron
```

Start the appropriate service if it is inactive:

```bash
sudo systemctl start crond
```

Or:

```bash
sudo systemctl start cron
```

## Task 6: Configure Minute-Interval Recurring Tasks

Open the current user's crontab:

```bash
crontab -e
```

Add the following entry:

```bash
* * * * * date >> /tmp/cron-test.txt
```

This job runs every minute and appends the current system timestamp to `/tmp/cron-test.txt`.

Save the file and exit the editor.

Verify the configuration:

```bash
crontab -l
```

## Task 7: Audit Recurring Job Output

Wait for 2–3 minutes, then inspect the output file:

```bash
cat /tmp/cron-test.txt
```

Verify that new timestamps are appended every minute.

## Task 8: Configure Off-Peak Daily Schedules

Open the user crontab:

```bash
crontab -e
```

Add the following entry:

```bash
0 2 * * * echo "case study" >> /tmp/daily-task.txt
```

This job runs every day at 02:00 AM and appends a status message to `/tmp/daily-task.txt`.

Verify the entry:

```bash
crontab -l
```

## Task 9: Crontab Lifecycle Management & Cleanup

Display the current user's crontab:

```bash
crontab -l
```

Open it for editing:

```bash
crontab -e
```

Remove the test entries created in Tasks 6 and 8:

```bash
* * * * * date >> /tmp/cron-test.txt
0 2 * * * echo "case study" >> /tmp/daily-task.txt
```

Delete only these test entries. Preserve any unrelated cron jobs.

Save the changes and exit.

Verify the cleanup:

```bash
crontab -l
```

If no active jobs remain, the crontab should be empty or report that no crontab exists.

---

## Important Commands Summary

| Command | Description |
|---|---|
| `systemctl status atd` | Check atd service status |
| `at` | Schedule one-time jobs |
| `atq` | List pending at jobs |
| `atrm` | Remove scheduled at jobs |
| `crontab -l` | List current user's cron jobs |
| `crontab -e` | Edit current user's crontab |
| `date` | Display current system date and time |
| `cat` | Display file contents |

## Conclusion

This case study demonstrates practical Linux task automation using `atd` and `cron`.

It covers one-time scheduling, recurring scheduling, job monitoring, execution verification, and safe cleanup of scheduled tasks.

**Project:** Linux Advanced Case Study 01  
**Topic:** Task Automation with atd and cron
