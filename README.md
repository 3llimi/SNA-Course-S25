# System and Network Administration — Spring 2025

This repository contains 11 lab reports from the System and Network Administration course. The assignments cover how to inspect and maintain a Linux system, automate recurring work, and deploy and monitor containerized applications.

## Lab assignments

| Lab | What the assignment asks you to solve |
| --- | --- |
| [1. Linux and boot fundamentals](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab1%20Report.pdf) | Identify the host, shell, and kernel, then determine how the machine boots by inspecting disk partitions, UEFI boot order, and GRUB. |
| [2. Filesystems and the command line](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab2%20Report.pdf) | Identify mounted devices and filesystem details, then use pipes and redirection to process command output and work with files. |
| [3. File permissions and log filtering](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab3%20Report.pdf) | Verify who can modify a shared file after ownership changes, then filter errors and warnings and mask IP addresses in a server log. |
| [4. Bash scripting](Lab%204/Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab4%20Report.pdf) | Write scripts that report user and system information and create a compressed home-directory backup that preserves file permissions. |
| [5. Processes and signals](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab5%20Report.pdf) | Inspect process states and resource usage, send signals to processes, and write a script that handles interrupts. |
| [6. Task scheduling](Lab%206/Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab6%20Report.pdf) | Use cron and anacron to schedule directory and Nginx backups, remove old archives, and log when scheduled jobs run. |
| [7. systemd and package management](Lab%207/Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab7%20Report.pdf) | Trace systemd dependencies, run a web service that displays live system metrics, configure a custom target, and build a Linux package. |
| [8. Docker](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab8%20Report.pdf) | Serve a host-mounted page with Nginx in Docker, forward container logs to rsyslog, and fix a Dockerfile that fails to build or run. |
| [9. Docker Compose and persistent storage](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab9%20Report.pdf) | Scale a FastAPI service to three instances, plan how to manage its secrets, and use Docker volumes to retain database backups. |
| [10. Git and GitLab CI/CD](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab10%20Report.pdf) | Manage Git branch history and set up a GitLab pipeline that builds, tests, publishes, and deploys a Dockerized application. |
| [11. Security monitoring](Ahmed%20Baha%20Eddine%20Alimi%20SNA%20Lab11%20Report.pdf) | Set up a Wazuh server and Linux agent, then verify that Docker events from the monitored machine appear in the dashboard. |

Scripts and service files are available in [Lab 4](Lab%204), [Lab 6](Lab%206), and [Lab 7](Lab%207).
