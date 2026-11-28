# Performance Diagnosis

**Prerequisites:** [System Monitoring](05-system-monitoring.md), [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md), [Network Inspection and Connectivity](../06-networking-and-remote-access/02-network-inspection-and-connectivity.md), [Mounts, Space and Filesystem Maintenance](../07-storage-and-system-operations/02-mounts-space-and-filesystem-maintenance.md) and [Logs and Log Management](../07-storage-and-system-operations/06-logs-and-log-management.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Use a repeatable method to investigate slow Linux systems, distinguish CPU, memory, storage and network symptoms and gather evidence before making changes.

## 2. Concept

A slow system is a symptom, not a diagnosis. The cause may be CPU saturation, memory pressure, disk I/O delays, full storage, a failing service, network latency or an application problem.

Use a simple evidence-first method:

1. **Scope:** Is one process, one host, one service or many hosts affected?
2. **Time:** When did the issue start? Is it continuous or intermittent?
3. **Change:** What changed recently (deployment, configuration, package update, traffic or data volume)?
4. **Resource:** Which resource is busy, saturated or reporting errors?
5. **Evidence:** Which process, service, device or connection correlates with the symptom?
6. **Verify:** After an approved change, did the symptom improve?

Do not tune the kernel, kill processes, restart services or change resource limits until the evidence points to a cause and the impact is understood.

## 3. How It Works

Investigate one resource at a time.

| Suspected area | Evidence to examine |
|---|---|
| CPU | CPU usage over time, runnable tasks, processes using CPU and processor count. |
| Memory | Available RAM, swap-in/swap-out activity, process memory and out-of-memory events. |
| Disk capacity | Free bytes and free inodes on mounted filesystems. |
| Disk I/O | I/O wait, device latency, queue depth and sustained read/write activity. |
| Network | Route, DNS, connection state, packet loss, latency and application response. |
| Service/application | Service state, application logs, recent configuration or deployment changes. |

A **high load average** does not automatically mean CPU saturation. Tasks waiting for disk or other uninterruptible resources can also contribute. Compare CPU activity with I/O wait, memory and device statistics.

A high memory-used percentage is not enough by itself. Linux uses memory for cache and can reclaim much of it. Check available memory, swapping and out-of-memory (OOM) messages.

## 4. Commands / Examples

### Establish a baseline

~~~bash
date
uptime
nproc
top
~~~

Record the time, load average, processor count and whether CPU is busy or idle.

### Check memory pressure

~~~bash
free -h
vmstat 1 5
~~~

In `vmstat`, review the run queue, swap-in/swap-out and I/O wait indicators. The first row is an average since boot; focus on subsequent interval rows when looking at current behavior.

### Check disk capacity and inodes

~~~bash
df -hT
df -i
~~~

If a filesystem is full, locate large directories carefully with `du`. Avoid deleting logs, database files or application data until their purpose and retention requirements are clear.

### Check device I/O (if sysstat is installed)

~~~bash
iostat -xz 1 3
~~~

Look for sustained latency and queues rather than treating one percentage as a universal performance score. Device type, workload and kernel statistics affect interpretation.

### Identify resource-heavy processes

~~~bash
ps -eo pid,ppid,user,comm,%cpu,%mem --sort=-%cpu | head
ps -eo pid,ppid,user,comm,%cpu,%mem --sort=-%mem | head
~~~

These are snapshots. A process's usage can vary, so compare with the live view from `top`.

### Check service failures and errors

~~~bash
systemctl --failed
journalctl -p err -b --no-pager | tail -n 50
~~~

Filter further for a service or time range when you know the affected unit and incident time.

### Check network and application behavior

~~~bash
ip route
ss -s
getent hosts example.com
curl -I --max-time 8 https://example.com
~~~

Compare a name-resolution result, local connection summary and application response. Use the correct destination for the incident; a public website test does not prove your private application path works.

### Check for recent kernel memory events

~~~bash
journalctl -k -b --no-pager | grep -iE 'out of memory|oom-kill'
~~~

If no matching output appears, that does not prove memory was never constrained; logs may be restricted or the event may not be recorded in that form.

## 5. Try It Yourself

Collect evidence on your own machine without intentionally overloading it:

1. Record the time, uptime and processor count.
2. Inspect CPU and process activity using `top`.
3. Check available memory and run `vmstat 1 5`.
4. Inspect filesystem capacity and inode use.
5. If available, run `iostat -xz 1 3`.
6. Check failed services and recent error logs.
7. Inspect the route and connection summary.

Create a short report with columns for **symptom**, **evidence**, **possible explanation** and **next check**. Do not change system settings during this first investigation.

## 6. Mini Challenge

A server is slow. Your observations show:

- CPU is mostly idle.
- Available memory is healthy.
- Load average is elevated.
- I/O wait appears repeatedly.
- A storage device reports sustained latency.

Which resource would you investigate next? Which commands would help you gather more evidence? Why would restarting an unrelated application be a poor first response?

## 7. Quick Recap

- Start with scope, time and recent changes.
- Treat performance complaints as symptoms until evidence identifies a bottleneck.
- Compare load average with CPU usage, I/O wait and processor count.
- Look at available memory and swap activity, not just used memory.
- Check filesystem capacity separately from device I/O.
- Correlate process, service and log evidence with the reported time.
- Make one approved change at a time and verify its effect.

## 8. Next Step

Continue to [Linux Troubleshooting](07-linux-troubleshooting.md). You will combine security, services, logs, storage, processes and networking into a practical diagnostic workflow.

## 9. References

- [Microsoft Learn — Troubleshoot Linux performance bottlenecks](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-performance-bottlenecks-linux)
- [vmstat manual](https://man7.org/linux/man-pages/man8/vmstat.8.html)
- [iostat manual](https://man7.org/linux/man-pages/man1/iostat.1.html)
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
