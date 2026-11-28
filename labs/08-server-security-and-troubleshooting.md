# Lab 08 — Server Security and Troubleshooting Scenario

**Level:** Advanced  
**Estimated time:** 90–120 minutes  
**Prerequisites:** Levels 04, 06, 07 and 08 — Users and Permissions, Networking and Remote Access, Storage and System Operations, Security and Troubleshooting  
**Environment:** Ubuntu LTS or a Linux virtual machine; WSL can complete most tasks  
**Privileges:** Normal user for the main scenario; no sudo required

## 1. Scenario

You have been asked to investigate a small Linux application workspace after a user reports:

- The application cannot read one of its configuration files.
- A local test endpoint is not responding as expected.
- The disk and service health need to be checked.
- The team wants a short security review before the workspace is handed over.

You will reproduce these issues safely inside a dedicated directory under your home folder, collect evidence, fix only the problems you introduced, and document the result.

This is a defensive administration exercise. Do not test against systems you do not own or have explicit permission to assess.

## 2. Safety boundaries

- Work only inside the lab directory created below.
- Do not change permissions on system directories or real application files.
- Do not edit SSH server configuration, firewall rules, system services or account databases for this exercise.
- Do not scan networks or attempt access to other machines.
- Run the test web server on the loopback address (127.0.0.1), so it is reachable only from the same machine.
- Stop the test process when finished.
- Do not place real passwords, API keys, tokens or private data in the sample files.

## 3. Prepare the incident workspace

Create the directory structure:

~~~bash
export LAB="$HOME/linux-practice/security-incident"
mkdir -p "$LAB/app/config" "$LAB/app/logs" "$LAB/evidence" "$LAB/scripts"
~~~

Create a harmless application configuration and sample log:

~~~bash
printf 'APP_MODE=practice\nAPP_PORT=8765\n' > "$LAB/app/config/app.conf"
printf 'INFO application workspace created\n' > "$LAB/app/logs/app.log"
printf 'INFO startup check completed\n' >> "$LAB/app/logs/app.log"
~~~

Inspect the structure:

~~~bash
find "$LAB" -maxdepth 4 -print
~~~

Record the initial state:

~~~bash
date
hostname
df -h "$LAB"
~~~

## 4. Incident A — Investigate a file permission problem

Simulate a read-permission failure for your current non-root user by removing all permissions from the practice file:

~~~bash
chmod 000 "$LAB/app/config/app.conf"
stat "$LAB/app/config/app.conf"
ls -l "$LAB/app/config/app.conf"
~~~

Inspect your identity and groups:

~~~bash
id
whoami
groups
~~~

Try reading the file as your current user:

~~~bash
cat "$LAB/app/config/app.conf"
~~~

The read should fail with “Permission denied” when you are not running as root. Root can bypass ordinary file permission checks, so if your shell is root, use a normal unprivileged account for this exercise.

**Think before changing anything:** Who owns the file? Which permission bits are set? Is this a file or directory access problem? Which identity is actually running the application?

Restore owner-only access to the practice configuration:

~~~bash
chmod 600 "$LAB/app/config/app.conf"
~~~

The owner can now read and write the file; group and other users have no access. A real application must run under an identity that is authorized to read its configuration. Do not assume that 600 or 640 is correct for every application; choose permissions based on the intended owner, group and access requirements.

Confirm:

~~~bash
stat "$LAB/app/config/app.conf"
cat "$LAB/app/config/app.conf"
~~~

## 5. Incident B — Investigate a local service that is not responding

Create a small static status page:

~~~bash
printf '<h1>Practice service is running</h1>\n' > "$LAB/app/index.html"
~~~

Start a local-only HTTP server on port 8765:

~~~bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory "$LAB/app"
~~~

Keep this terminal open. In a second terminal, inspect the listener:

~~~bash
ss -ltn
~~~

Check the endpoint:

~~~bash
curl -i http://127.0.0.1:8765/
~~~

Now request the wrong port deliberately:

~~~bash
curl --max-time 3 -i http://127.0.0.1:8766/
~~~

The second request should fail because no test service is listening on that port. Do not interpret every connection failure as a firewall problem.

Use this troubleshooting order:

1. Is the process running?
2. Is it listening on the expected address and port?
3. Is the client requesting the same address and port?
4. Does the service log or terminal show an error?
5. Is a firewall or routing issue actually indicated by evidence?

Return to the first terminal and stop the test server with Ctrl+C when you have finished. Confirm the listener is gone:

~~~bash
ss -ltn
~~~

If you are using separate terminals, export LAB again in the second terminal or use the full path to the workspace.

## 6. Incident C — Review application logs

Inspect the sample log:

~~~bash
cat "$LAB/app/logs/app.log"
~~~

Add simulated events:

~~~bash
printf 'WARNING configuration permission changed during test\n' >> "$LAB/app/logs/app.log"
printf 'ERROR test endpoint requested on an unused port\n' >> "$LAB/app/logs/app.log"
~~~

Search for warnings and errors:

~~~bash
grep -inE 'warning|error|failed' "$LAB/app/logs/app.log"
~~~

Display the most recent entries:

~~~bash
tail -n 5 "$LAB/app/logs/app.log"
~~~

The entries are deliberately written by you; they are not real system events. In an actual incident, preserve relevant logs and timestamps before changing the system.

## 7. Security review — Inspect, do not modify

Review the practice workspace's permissions:

~~~bash
find "$LAB" -type d -exec stat -c '%A %U:%G %n' {} \;
find "$LAB" -type f -exec stat -c '%A %U:%G %n' {} \;
~~~

Review your account and current identity:

~~~bash
id
getent passwd "$USER"
getent group "$(id -gn)"
~~~

If available, inspect SSH client configuration and server configuration without editing them:

~~~bash
ls -ld "$HOME/.ssh" 2>/dev/null
ls -l "$HOME/.ssh" 2>/dev/null
~~~

Do not display or copy private key contents. A private key should remain readable only by its owner. If an SSH server configuration file exists, inspecting it may require elevated read access; skip it rather than using sudo for this lab.

Check whether a host firewall utility is present:

~~~bash
command -v ufw
command -v firewall-cmd
command -v nft
~~~

The presence or absence of a command does not prove whether the host is protected. Firewall status is environment-specific. Do not enable, disable or flush firewall rules during this exercise.

## 8. Storage and system health review

Inspect the filesystem containing the lab:

~~~bash
df -h "$LAB"
df -i "$LAB"
du -sh "$LAB"
~~~

Inspect processes and uptime:

~~~bash
uptime
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
~~~

If systemd is running, you may inspect failed units:

~~~bash
systemctl --failed --no-pager
~~~

If systemd is unavailable in WSL or a container, record that as an environment limitation. Do not try to install or start a service manager for this lab.

## 9. Create an incident report

Create a report file:

~~~bash
nano "$LAB/evidence/incident-report.md"
~~~

Use this template:

~~~text
# Practice Incident Report

## Summary
Describe the two simulated problems.

## Environment
- Date and time:
- Host:
- Distribution or environment:
- Lab directory:

## Evidence collected
- File owner and permission mode:
- Application process and listening address:
- Successful endpoint request:
- Failed endpoint request:
- Relevant log entries:
- Filesystem and process observations:

## Root cause
Explain the permission mismatch and the incorrect endpoint port.

## Actions taken
Describe only the changes made inside the lab workspace.

## Verification
Explain how you confirmed the configuration could be read and the local service responded on the expected port.

## Security observations
List any permission, key-handling, firewall or logging observations. Do not include secrets.

## Remaining risks and recommendations
State what would need review on a real server, with authorization.
~~~

Fill in the report using your own observations. Do not copy assumptions as facts. For example, do not state that a firewall blocked the request when you demonstrated that the client used the wrong port.

## 10. Mini challenge — Build a read-only incident collector

Create a script named collect-evidence.sh that accepts an output directory and writes a timestamped report containing:

- Date and hostname.
- Current user and group identity.
- Filesystem capacity for the supplied output directory.
- Uptime and memory information when available.
- A process snapshot.
- Listening TCP sockets when ss is installed.

Requirements:

- Default to a directory under your home folder.
- Validate that the output directory can be created and entered.
- Check for optional commands before using them.
- Do not use sudo.
- Do not change system settings, restart services, kill processes or alter permissions.
- Print the final report path.
- Do not include private key contents, passwords or environment variables.

Test the script with a normal output directory and with a deliberately invalid path. Explain how the script handles unavailable commands.

## 11. Completion checklist

- [ ] Created an isolated incident workspace.
- [ ] Identified and corrected the simulated file permission issue.
- [ ] Started a loopback-only test service and verified its listener.
- [ ] Explained why the wrong-port request failed.
- [ ] Collected and searched sample application logs.
- [ ] Inspected identity, permissions, SSH directory metadata and firewall tooling safely.
- [ ] Checked filesystem, uptime and process information.
- [ ] Wrote an incident report based on observed evidence.
- [ ] Completed the read-only incident collector challenge.
- [ ] Stopped the test service.

## 12. Final learning checkpoint

A good troubleshooting process is evidence-driven:

1. Define the reported symptom.
2. Confirm the scope and environment.
3. Collect relevant evidence before making changes.
4. Form a testable hypothesis.
5. Change one thing at a time within the authorized scope.
6. Verify the result.
7. Document the cause, action, result and remaining risk.

Security and troubleshooting are continuous operational practices. Completing this lab does not certify a server as secure; a real assessment requires a defined scope, authorization, service-specific requirements and a review of the full environment.

## Next step

All eight practical labs are now available. Revisit any lab after completing its prerequisite lessons, then use the roadmap and free resources to deepen areas relevant to your goals.
