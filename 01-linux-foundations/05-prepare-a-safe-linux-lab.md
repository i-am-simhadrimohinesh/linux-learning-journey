# Prepare a Safe Linux Learning Lab

**Prerequisites:** [Linux Architecture and Core Components](04-linux-architecture-and-core-components.md)  
**Estimated time:** 15–25 minutes, depending on the environment chosen

## 1. Learning Objective

Choose a suitable way to access Linux and prepare an isolated environment for the exercises in this repository.

## 2. Concept

You do not need to replace your current operating system to start learning Linux. You can use Linux alongside it or access a temporary practice environment.

Common options:

| Option | What it provides | Suitable when |
|---|---|---|
| WSL | A Linux environment integrated with Windows. | You use Windows and want convenient command-line practice. |
| Virtual machine (VM) | A separate Linux computer running inside your existing computer. | You want to practise system administration with more isolation and a full Linux OS. |
| Browser-based lab | A temporary Linux terminal or guided environment online. | You want to try commands without installing anything. |
| Spare physical machine | Linux installed directly on dedicated hardware. | You have an unused device and understand installation risks. |
| Cloud VM | A remote Linux machine hosted by a cloud provider. | You want to practise remote systems; costs and account limits must be checked. |

For most beginners, WSL or a VM is a good starting point. A browser-based lab is useful for short exercises. Use Ubuntu LTS as the default distribution for this journey.

## 3. How It Works

Choose the environment based on what you need to practise:

- **Command-line lessons:** WSL, a VM or a browser terminal is usually sufficient.
- **Services, storage and boot lessons:** A full VM is generally more suitable because some system-level operations are restricted in WSL or browser labs.
- **Remote access lessons:** Two Linux environments or one Linux environment plus a remote host are useful.
- **Risky experiments:** Use a disposable VM snapshot so you can return to a known-good state.

A VM shares your computer's physical resources. Give it enough memory and disk space for the distribution you choose, but leave resources available for your host operating system.

## 4. Commands / Examples

No Linux commands are required in this setup lesson. Follow the official instructions for the environment you choose.

**Official setup guides:**

- [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Ubuntu on WSL](https://documentation.ubuntu.com/wsl/)
- [Ubuntu Desktop installation](https://ubuntu.com/tutorials/install-ubuntu-desktop)
- [Ubuntu Server installation](https://ubuntu.com/server/docs/)
- [VirtualBox User Manual](https://www.virtualbox.org/manual/UserManual.html)
- [LabEx Linux Playgrounds](https://labex.io/playgrounds)

## 5. Try It Yourself

1. Decide whether you will use WSL, a VM or a browser-based lab.
2. Choose Ubuntu LTS for the default exercises unless you have a specific reason to use another distribution.
3. Follow the official setup guide for your chosen environment.
4. Confirm that you can open the Linux environment and reach its terminal.
5. If you use a VM, learn how to shut it down safely and create a snapshot before risky experiments.

## 6. Mini Challenge

Write a short setup note for yourself containing:

- The environment you selected.
- The Linux distribution and release you installed or opened.
- Where you will store practice files.
- How you will reset the environment if an experiment breaks it.

## 7. Quick Recap

- You can learn Linux without replacing your current operating system.
- WSL, VMs and browser labs serve different learning needs.
- A VM is useful for isolated system-level experiments.
- Ubuntu LTS is the default environment for this journey.
- Use official setup instructions and keep risky practice isolated.

## 8. Next Step

Level 01 is complete. Continue to [Level 02 — Command Line and Filesystem](../02-command-line-and-filesystem/01-terminal-shell-and-command-basics.md) when that lesson is published.

## 9. References

- [Microsoft — Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Ubuntu on WSL documentation](https://documentation.ubuntu.com/wsl/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [VirtualBox User Manual](https://www.virtualbox.org/manual/UserManual.html)
