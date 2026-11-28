# Services and systemd

**Prerequisites:** [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md), [Signals, Jobs and Priority](../04-users-processes-and-software/05-signals-jobs-and-priority.md) and [Package Management](../04-users-processes-and-software/06-package-management.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Understand the difference between a process, a daemon and a service, and use systemd's systemctl command to inspect and manage services.

## 2. Concept

A **process** is a running instance of a program. A **daemon** is a background process that performs work without requiring a user to interact with it directly. A **service** is a managed unit of system functionality, commonly provided by one or more processes.

Examples include SSH access, scheduled task execution, web servers, databases and network services.

On many Linux distributions, **systemd** is the system and service manager. It commonly starts as PID 1 and manages startup, services, dependencies, timers and other units.

A service is not the same as a package. Installing a package may provide a service unit, but the service may still need to be started or enabled.

## 3. How It Works

systemd manages resources using **units**. Unit types include:

- `.service` — a service or process managed by systemd.
- `.timer` — a timer that activates another unit.
- `.mount` — a filesystem mount.
- `.target` — a group of units used to organize system states.
- `.socket` — a socket managed by systemd.

A service can have separate runtime and boot-start states:

- **Active/inactive:** Whether the service is running now.
- **Enabled/disabled:** Whether systemd is configured to start it automatically through its install relationships.

A service can be active but disabled, or inactive but enabled. Starting and enabling are different actions.

## 4. Commands / Examples

### Inspect systemd and services

Check systemd's version:

~~~bash
systemctl --version
~~~

List running service units:

~~~bash
systemctl list-units --type=service --state=running
~~~

Inspect a service, such as cron on an Ubuntu machine where it is installed:

~~~bash
systemctl status cron
~~~

Check runtime and boot-start state separately:

~~~bash
systemctl is-active cron
systemctl is-enabled cron
~~~

View the unit definition and its drop-in settings:

~~~bash
systemctl cat cron
~~~

If cron is not installed, use a service that exists on your lab machine. Do not install or stop a service just to make the example match.

### Understand service-management actions

These commands change service state. Use them only on a service you are authorized to manage:

~~~bash
sudo systemctl start SERVICE
sudo systemctl stop SERVICE
sudo systemctl restart SERVICE
sudo systemctl reload SERVICE
sudo systemctl enable SERVICE
sudo systemctl disable SERVICE
~~~

| Action | Meaning |
|---|---|
| `start` | Starts the service now. |
| `stop` | Stops the service now. |
| `restart` | Stops and starts the service. |
| `reload` | Asks the service to reload configuration, if supported. |
| `enable` | Configures the service to start automatically according to its unit install rules. |
| `disable` | Removes that automatic-start configuration; it does not necessarily stop a currently running service. |

Some services do not support reload. Restarting or stopping a network, storage or remote-access service can interrupt work or disconnect you. Confirm the impact before making changes.

To start a service now and enable it for future boots:

~~~bash
sudo systemctl enable --now SERVICE
~~~

Do not use the placeholder literally. Replace it only with a known service and only when you intend to change its startup behavior.

### User services

systemd can also manage services for an individual user:

~~~bash
systemctl --user list-units --type=service
~~~

User services run in the user's manager and are separate from system-wide services.

## 5. Try It Yourself

Use read-only checks:

1. Run `systemctl --version`.
2. Run `systemctl list-units --type=service --state=running`.
3. Choose one listed service and run `systemctl status SERVICE`.
4. Run `systemctl is-active SERVICE`.
5. Run `systemctl is-enabled SERVICE`.
6. Run `systemctl cat SERVICE` and identify where the unit definition comes from.

Do not stop, restart, enable or disable a production service during this exercise.

If your environment does not use systemd (some containers and minimal environments do not), note that and use an Ubuntu VM for the systemd practice.

## 6. Mini Challenge

A service reports as “active” but “disabled”.

Explain why these two results are not contradictory. Then describe what would happen if an administrator ran `systemctl enable SERVICE` and why that is not the same as starting it immediately.

## 7. Quick Recap

- A process is a running program; a daemon runs in the background; a service is a managed unit of functionality.
- systemd is a widely used system and service manager.
- systemctl inspects and controls systemd units.
- Active state describes whether a service is running now.
- Enabled state describes whether it is configured for automatic startup.
- State-changing commands can interrupt applications and users.

## 8. Next Step

Continue to [systemd Units and Timers](05-systemd-units-and-timers.md). You will build a small user-level service and schedule it with a timer.

## 9. References

- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [systemd.service manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs/)
