# Assignment 1: Linux Shell Scripting

Two bash scripts for system monitoring and log analysis.

## Scripts

### sysinfo.sh
Prints hostname, date/time, logged-in user, disk usage, memory usage, and top 5 processes by memory. Also saves output to a dated file (`sysinfo_YYYY-MM-DD.txt`).

```bash
bash sysinfo.sh
```

**Sample output:**
```
===== System Info: Fri Nov 27 04:10:24 PM IST 2026 =====

Hostname:      shivamrkm
Date/Time:     Fri Nov 27 04:10:24 PM IST 2026
Logged-in user: shivamrkm

--- Disk Usage (/) ---
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p5  137G   86G   44G  67% /

--- Memory Usage ---
               total        used        free      shared  buff/cache   available
Mem:           7.1Gi       4.5Gi       984Mi       127Mi       2.0Gi       2.6Gi
Swap:          2.0Gi       144Mi       1.9Gi

--- Top 5 Processes by Memory ---
USER      PID    %CPU  %MEM  VSZ        RSS     TTY   STAT  START  TIME  COMMAND
shivamr+  4783   3.6   8.1   106234852  610184  tty2  Sl+   12:07  8:47  /opt/google/chrome/chrome
shivamr+  10319  0.3   6.6   1365152    493800  tty2  Sl+   12:18  0:52  /home/shivamrkm/Downloads/Telegram/Telegram
shivamr+  52436  3.5   6.5   152127179  487472  tty2  Sl+   15:53  0:35  /opt/google/chrome/chrome --type=renderer
shivamr+  5896   2.1   6.4   151908795  477880  tty2  Sl+   12:09  5:10  /opt/google/chrome/chrome --type=renderer
shivamr+  6711   5.3   5.4   151905145  403132  tty2  Sl+   12:10  12:52 /opt/google/chrome/chrome --type=renderer

Output saved to sysinfo_2026-11-27.txt
```

### log_report.sh
Takes a log file as an argument and prints total requests, 404 error count, and top 3 IPs.

```bash
bash log_report.sh /path/to/access.log
```

If no file is provided:
```
Usage: ./log_report.sh <log-file>
```

**Sample output:**
```
===== Log Report: access.log =====

Total requests:  12
404 errors:      3

--- Top 3 IP Addresses ---
192.168.1.10 - 4 requests
203.0.113.5 - 3 requests
10.0.0.1 - 3 requests
```

## Cron — run sysinfo.sh every hour

Add this line with `crontab -e`:

```
0 * * * * /full/path/to/sysinfo.sh
```
