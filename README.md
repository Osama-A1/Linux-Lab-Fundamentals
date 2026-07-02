# CyberSecurity Home Lab & Linux Fundamentals

## Overview
This repository documents my virtual home lab setup. I use this environment to learn Linux system administration and practice cybersecurity concepts in a safe, isolated network.

## Lab Setup
* **Hypervisor:** VirtualBox
* **Operating System:** Kali Linux
* **Network:** NAT Network (configured to keep the lab isolated from my host machine).

## Core Concepts Practiced
I have completed a 10-lesson Linux core series and successfully practiced the following topics inside this lab environment:

1. **File Management & Navigation:** Used commands like `pwd`, `ls`, `cd`, `mkdir`, and `touch` to manage files and deep directory structures via CLI.
2. **Text Filtering & Pipes:** Practiced using `grep` to find specific keywords inside system files and used pipes (`|`) to pass outputs between commands.
3. **Service Management:** Learned how to control background system services (start, stop, status, enable, disable) using `systemctl`.
4. **Process Control:** Monitored system behavior using `ps -aux` and `htop`, and practiced managing or terminating processes using process IDs (PIDs) and `kill -9`.
5. **Web & Networking Basics:** Created quick local web servers using `python3 -m http.server` and interacted with HTTP headers using `curl -v` and `wget`.
6. **CLI Automation & Logs:** Used redirection operators (`>` and `>>`) to modify scripts, tracked live authentication events with `tail -f`, and generated sequential files using bracket expansion `{1..100}`.

## Lab Screenshot
Here is a live screenshot of my Kali Linux environment running inside VirtualBox:



<img width="1919" height="863" alt="Screenshot 2026-07-02 063500" src="https://github.com/user-attachments/assets/de73fd28-a9ed-433e-8a69-9eb61756043d" />
