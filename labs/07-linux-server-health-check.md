# Lab 07 — Linux Server Health-check Utility

**Level:** Advanced  
**Estimated time:** 75–90 minutes  
**Prerequisites:** Levels 05–08 — Shell Scripting and Automation, Networking and Remote Access, Storage and System Operations, Security and Troubleshooting  
**Environment:** Ubuntu LTS, WSL with Bash, or a Linux virtual machine  
**Privileges:** Normal user account; no sudo required for the core lab

## 1. Objective

Build a read-only Bash utility that gathers a useful snapshot of Linux system health and saves it to a timestamped report.

The utility will inspect:

- Host and operating-system information.
- Uptime and load averages.
- Memory and swap.
- Filesystem capacity and inode usage.
- CPU and process snapshots.
- Network interfaces, routes and listening sockets.
- Service-manager status when systemd is available.
- Recent system journal messages when readable.

The goal is to collect evidence, not to automatically repair or change the machine.

## 2. Understand a health check

A health check is a repeatable collection of measurements and status information. It helps an administrator notice unusual conditions and decide what to investigate next.

A single metric rarely proves that a system is healthy or unhealthy:

- High load can be normal on a busy multi-core system.
- Low free memory can be normal when Linux uses memory for cache.
- A filesystem nearing capacity may need investigation, but the correct threshold depends on workload.
- A service may be inactive by design.
- A failed command may indicate a missing utility, restricted permissions or an environment such as WSL that does not run systemd.

This lab records observations and labels a few simple thresholds as warnings. It does not claim to provide a complete monitoring or alerting platform.

## 3. Prepare a workspace

Create a directory for the utility and its reports:

~~~bash
mkdir -p "$HOME/linux-practice/health-check/reports"
mkdir -p "$HOME/linux-practice/health-check/scripts"
~~~

Check which common commands are available:

~~~bash
for cmd in bash date hostname uptime free df awk ps ip ss systemctl journalctl; do
    if command -v "$cmd" >/dev/null 2>&1; then
        printf 'Available: %s\n' "$cmd"
    else
        printf 'Not installed: %s\n' "$cmd"
    fi
done
~~~

Some commands may be missing in minimal installations or WSL. The script will check for optional commands rather than failing immediately.

## 4. Inspect the system manually

Run the following read-only commands and notice the type of information each provides.

**Host and operating system**

~~~bash
hostname
uname -a
cat /etc/os-release
~~~

**Uptime and load**

~~~bash
uptime
cat /proc/loadavg
~~~

**Memory and swap**

~~~bash
free -h
~~~

**Filesystem capacity and inode use**

~~~bash
df -hT
df -ih
~~~

**Processes**

~~~bash
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
~~~

**Network**

~~~bash
ip -brief address
ip route
ss -tuln
~~~

These commands provide a snapshot. They do not continuously monitor the system.

## 5. Create the health-check script

Open a new script:

~~~bash
nano "$HOME/linux-practice/health-check/scripts/health-check.sh"
~~~

Add the following:

~~~bash
#!/usr/bin/env bash

# Read-only Linux health snapshot.
# Usage: health-check.sh [report-directory]

set -u

REPORT_DIR=${1:-"$HOME/linux-practice/health-check/reports"}

if ! mkdir -p -- "$REPORT_DIR"; then
    printf 'Error: cannot create report directory: %s\n' "$REPORT_DIR" >&2
    exit 1
fi

REPORT_DIR=$(cd -- "$REPORT_DIR" && pwd -P) || exit 1
STAMP=$(date +%Y%m%d-%H%M%S)
REPORT="$REPORT_DIR/health-$STAMP.txt"

if [[ -e "$REPORT" ]]; then
    printf 'Error: report already exists: %s\n' "$REPORT" >&2
    exit 1
fi

# Confirm the report can be created before collecting system information.
if ! : > "$REPORT"; then
    printf 'Error: cannot write report file: %s\n' "$REPORT" >&2
    exit 1
fi

# Send report content to both the terminal and the report file.
exec > >(tee "$REPORT") 2>&1

section() {
    printf '\n==================================================\n'
    printf '%s\n' "$1"
    printf '==================================================\n'
}

run_if_available() {
    local cmd="$1"
    shift

    if command -v "$cmd" >/dev/null 2>&1; then
        "$cmd" "$@" || printf 'Notice: %s returned a non-zero status.\n' "$cmd"
    else
        printf 'Not available: %s\n' "$cmd"
    fi
}

section "Linux Health Check"
printf 'Generated: %s\n' "$(date --iso-8601=seconds 2>/dev/null || date)"
printf 'Report: %s\n' "$REPORT"

section "Host and Operating System"
printf 'Hostname: '
hostname 2>/dev/null || printf 'Unavailable\n'

if [[ -r /etc/os-release ]]; then
    # shellcheck disable=SC1091
    . /etc/os-release
    printf 'Distribution: %s\n' "${PRETTY_NAME:-Unknown}"
else
    printf 'Distribution information unavailable\n'
fi

run_if_available uname -a

section "Uptime and Load"
run_if_available uptime

if [[ -r /proc/loadavg ]]; then
    printf 'Load averages (1, 5, 15 minutes): '
    cat /proc/loadavg
fi

section "Memory and Swap"
run_if_available free -h

section "Filesystem Capacity"
run_if_available df -hT

section "Filesystem Inode Usage"
run_if_available df -ih

section "Filesystem Warning Check"
if command -v df >/dev/null 2>&1 && command -v awk >/dev/null 2>&1; then
    df -P -x tmpfs -x devtmpfs 2>/dev/null |
    awk '
        NR == 1 { next }
        {
            usage = $5
            gsub(/%/, "", usage)
            if (usage ~ /^[0-9]+$/ && usage >= 85) {
                printf "WARNING: %s is %s full (mounted on %s)\n", $1, $5, $6
                found = 1
            }
        }
        END {
            if (!found) print "No mounted filesystem at or above 85% usage was detected."
        }
    '
else
    printf 'Cannot evaluate filesystem usage: df or awk is unavailable.\n'
fi

section "Top CPU Processes"
if command -v ps >/dev/null 2>&1; then
    ps -eo pid,comm,%cpu,%mem --sort=-%cpu 2>/dev/null | head -n 11 ||
        printf 'Process snapshot unavailable.\n'
else
    printf 'Not available: ps\n'
fi

section "Network Interfaces"
run_if_available ip -brief address

section "Network Routes"
run_if_available ip route

section "Listening TCP and UDP Sockets"
run_if_available ss -tuln

section "Service Manager"
if command -v systemctl >/dev/null 2>&1; then
    SYSTEM_STATE=$(systemctl is-system-running 2>&1)
    case "$SYSTEM_STATE" in
        running|active)
            printf 'systemd state: %s\n' "$SYSTEM_STATE"
            ;;
        degraded)
            printf 'WARNING: systemd is running in a degraded state.\n'
            ;;
        *)
            printf 'systemd state: %s\n' "$SYSTEM_STATE"
            ;;
    esac

    case "$SYSTEM_STATE" in
        running|active|degraded)
            systemctl --failed --no-pager 2>&1 ||
                printf 'Could not list failed units.\n'
            ;;
        *)
            printf 'Failed-unit listing skipped because systemd is not running normally.\n'
            ;;
    esac
else
    printf 'Not available: systemctl\n'
fi
section "Recent System Journal"
if command -v journalctl >/dev/null 2>&1; then
    journalctl -n 20 --no-pager 2>&1 ||
        printf 'Journal is unavailable or access is restricted.\n'
else
    printf 'Not available: journalctl\n'
fi

section "Health Check Finished"
printf 'Report saved to: %s\n' "$REPORT"
printf 'This report is a diagnostic snapshot, not an automatic repair or complete monitoring system.\n'
~~~

Save the file and make it executable:

~~~bash
chmod u+x "$HOME/linux-practice/health-check/scripts/health-check.sh"
~~~

## 6. Run and inspect the report

Run the script:

~~~bash
"$HOME/linux-practice/health-check/scripts/health-check.sh"
~~~

The report is printed in the terminal and saved in the reports directory.

List generated reports:

~~~bash
ls -lh "$HOME/linux-practice/health-check/reports/"
~~~

Read the newest report:

~~~bash
LATEST=$(ls -t "$HOME/linux-practice/health-check/reports/"health-*.txt | head -n 1)
less "$LATEST"
~~~

If less is not installed, use:

~~~bash
cat "$LATEST"
~~~

Search the report for warnings and unavailable commands:

~~~bash
grep -inE 'warning|not available|unavailable|notice|failed' "$LATEST"
~~~

An unavailable command or restricted journal is not necessarily a system failure. Interpret the result in the context of your environment.

## 7. Add a simple custom threshold

The script currently flags mounted filesystems at or above 85% usage. This is an example threshold, not a universal production rule.

1. Open the script and find the section named Filesystem Warning Check.
2. Change 85 to 90.
3. Save and run the script again.
4. Compare the new report with the previous report.
5. Explain why a warning threshold should be chosen based on capacity, workload, growth rate and response time.

Do not fill a filesystem deliberately to trigger the warning.

## 8. Exercises

1. Run the utility with a custom report directory located inside the health-check workspace.
2. Compare two reports created at different times. Identify which values changed and which remained stable.
3. Find the memory and swap sections. Explain the difference between total, used, free and available memory as reported by free.
4. Compare filesystem capacity with inode usage. Explain why a filesystem can run out of inodes even when some storage space remains.
5. Inspect the network sections. Identify an interface, an address, a route and a listening socket if your environment exposes them.
6. If systemd is available, inspect the failed-unit section and investigate any result. Do not restart or disable services just to make the report look clean.
7. Run the script in WSL and in a full Linux VM if available. Record which sections differ and why.
8. Make the report directory unavailable or pass an invalid destination path in a controlled way. Confirm the script reports the error.

## 9. Mini challenge

Extend the script with a **disk summary** section that:

- Shows the filesystem with the highest percentage of space used.
- Shows the filesystem with the highest percentage of inode use.
- Prints a clear message if the relevant command output cannot be parsed.

Use df, awk and the concepts from the text-processing lessons. Test the change without creating artificial disk pressure.

Optional extension: Add a second script that reads a saved report and prints only lines containing WARNING, Notice or unavailable. Keep the original report unchanged.

## 10. Safety and good practices

- This utility is intended to be read-only. Do not add automatic cleanup, service restarts, firewall changes or process termination.
- Do not run it with sudo by default. If a section is restricted, record that limitation rather than escalating privileges without a specific reason.
- Treat process arguments, host details, IP addresses, listening ports and logs as potentially sensitive. Review a report before sharing it.
- The report may contain usernames, internal addresses, service names or log messages. Store and share it according to your organization's policies.
- A snapshot shows only one point in time. Use repeated monitoring and historical trends for capacity and performance analysis.
- Thresholds such as 85% filesystem usage are examples. Production thresholds depend on workload and operational requirements.
- WSL, containers and minimal installations may not expose systemd, journal logs, all network interfaces or the same host metrics as a full Linux server.

## 11. Completion checklist

- [ ] Inspected system information manually.
- [ ] Created and ran the health-check script.
- [ ] Saved and reviewed a timestamped report.
- [ ] Understood the filesystem warning threshold.
- [ ] Identified environment-specific unavailable sections.
- [ ] Compared at least two reports.
- [ ] Completed the disk-summary mini challenge.
- [ ] Reviewed the report for sensitive information before sharing.

## Next step

Continue to [Lab 08 — Server Security and Troubleshooting Scenario](08-server-security-and-troubleshooting.md) after completing the relevant lessons in Levels 04, 06, 07 and 08.
