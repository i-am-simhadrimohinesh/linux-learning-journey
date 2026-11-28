# System Monitoring

**Prerequisites:** [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md), [Signals, Jobs and Priority](../04-users-processes-and-software/05-signals-jobs-and-priority.md), [Mounts, Space and Filesystem Maintenance](../07-storage-and-system-operations/02-mounts-space-and-filesystem-maintenance.md), [Services and systemd](../07-storage-and-system-operations/04-services-and-systemd.md) and [Logs and Log Management](../07-storage-and-system-operations/06-logs-and-log-management.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Inspect CPU, memory, disk capacity, running processes, service state and basic system activity using standard Linux monitoring tools.

## 2. Concept

**Monitoring** means collecting and observing information about a system over time so that you can understand its health and notice unusual behavior.

A useful first view includes:

| Area | What to observe |
|---|---|
| CPU | How busy processors are and which processes use CPU time. |
| Memory | Total, used, cached and available RAM; swap use. |
| Storage capacity | Free space on each mounted filesystem. |
| Inodes | Whether the filesystem has enough file and directory entries available. |
| Processes | Which programs are running and how much CPU/memory they use. |
| Services | Whether important services are active or failed. |
| System activity | Load average, disk I/O, paging and recent events. |

A single snapshot does not tell the whole story. Compare observations over time and note what is normal for the machine.

Two common misunderstandings:

- Linux uses otherwise idle memory for cache. Low “free” memory by itself does not prove memory pressure; the **available** value is often more useful.
- Load average is not a CPU percentage. Interpret it in context of processor count and whether processes are waiting for CPU or other resources.

## 3. How It Works

Linux exposes performance and system information through utilities and kernel interfaces.

- `top` presents a live view of processes and CPU/memory activity.
- `free` summarizes RAM and swap.
- `df` reports capacity and inode use for mounted filesystems.
- `ps` shows a process snapshot.
- `uptime` reports how long the system has been running and displays load averages.
- `vmstat` reports process, memory, paging, block I/O and CPU statistics.

Monitoring is observational. Do not terminate a process or change resource limits just because it appears busy. First learn what the process does and whether its behavior is expected.

## 4. Commands / Examples

### Overall uptime and load average

~~~bash
uptime
nproc
~~~

Load average shows 1-, 5- and 15-minute averages of runnable and certain uninterruptible tasks. Compare those values with the available CPU count; they are not percentages.

### Live CPU and process activity

~~~bash
top
~~~

Press `q` to quit. Review the CPU summary and sort of processes shown. Do not kill processes during this exercise.

### Memory and swap

~~~bash
free -h
swapon --show
~~~

Look at the `available` memory column, not just `free`.

### Filesystem capacity and inode use

~~~bash
df -hT
df -i
~~~

A filesystem can run short of inodes even when it still has free bytes. `df -i` helps identify that condition.

### Process snapshot

~~~bash
ps -eo pid,ppid,user,comm,%cpu,%mem --sort=-%cpu | head
~~~

This lists a small sample of processes ranked by reported CPU use.

### System activity sample

~~~bash
vmstat 1 5
~~~

This prints five reports at one-second intervals. The first report includes averages since boot; subsequent reports show activity over each interval.

### Service health

~~~bash
systemctl --failed
systemctl list-units --type=service --state=running
~~~

### Disk I/O details (optional)

If the `sysstat` package is installed, `iostat` can display device-level I/O statistics:

~~~bash
iostat -xz 1 3
~~~

On Ubuntu, `iostat` is provided by the `sysstat` package. Do not install additional monitoring tools on a managed machine without approval.

| Command | What it shows |
|---|---|
| `uptime` | Uptime and load average. |
| `nproc` | Number of processing units available to the current process. |
| `top` | Live process, CPU and memory view. |
| `free -h` | RAM and swap summary. |
| `df -hT` / `df -i` | Filesystem capacity/type and inode availability. |
| `ps` | A snapshot of processes. |
| `vmstat` | Process, memory, paging, block I/O and CPU statistics. |
| `iostat` | CPU and block device I/O statistics (when installed). |

## 5. Try It Yourself

On your own Linux machine, collect a short system snapshot:

1. Record `uptime` and `nproc`.
2. Inspect `top` for one minute, then quit.
3. Record `free -h` and identify available memory.
4. Check `df -hT` and `df -i`.
5. Review the highest CPU processes shown by `ps`.
6. Run `vmstat 1 5` and observe whether processes are waiting or swapping.
7. Check failed services using `systemctl --failed`.

Do not publish raw system reports without checking for usernames, process arguments, paths or other sensitive values.

## 6. Mini Challenge

A server has 95% of its RAM shown as used, but the `free -h` output still reports substantial available memory and the system is responsive.

Explain why this alone does not prove the server is out of memory. Which values and additional observations would help you decide whether memory pressure exists?

## 7. Quick Recap

- Monitor CPU, memory, storage, inodes, processes and services.
- Use repeated observations rather than relying only on one snapshot.
- The available memory column is more useful than free memory alone.
- Load average is not a percentage; compare it with CPU count and system context.
- Disk bytes and inodes are different capacity limits.
- `vmstat` and `iostat` provide additional evidence about activity and I/O.

## 8. Next Step

Continue to [Performance Diagnosis](06-performance-diagnosis.md). You now know the monitoring commands; next you will use them to narrow down a suspected bottleneck.

## 9. References

- [Ubuntu Server documentation](https://ubuntu.com/server/docs/)
- [vmstat manual](https://man7.org/linux/man-pages/man8/vmstat.8.html)
- [free manual](https://man7.org/linux/man-pages/man1/free.1.html)
- [top manual](https://man7.org/linux/man-pages/man1/top.1.html)
- [iostat manual](https://man7.org/linux/man-pages/man1/iostat.1.html)
