# Python Backdoor PoC (Educational) 🐍

![Language](https://img.shields.io/badge/Python-3.x-blue)
![Type](https://img.shields.io/badge/Type-Reverse_Shell-orange)
![Status](https://img.shields.io/badge/Educational-Use_Only-red)

**This repository contains a custom implementation of a Backdoor / Reverse Shell designed strictly for educational purposes to understand C2 (Command & Control) architecture.**

---

## ⚠️ Legal Disclaimer

**FOR EDUCATIONAL USE ONLY.**
This project is created to demonstrate how malware communicates and how to detect it.
**Do not use this against any person or system without explicit authorization.**
The author is not responsible for any misuse of this software for illegal operations.

---

## ⚙️ How It Works

In order for this project to work and successfully communicate with the target machine, the system relies on two main programs:

1.  **The Server (Attacker):** This runs on our **Kali Linux** machine. It listens for incoming connections and sends instructions.
2.  **The Payload (Target):** This runs on the **Windows** target machine. It connects back to the server and executes the commands we send.

They communicate with one another: from the server, we send instructions (commands), and the payload executes them and returns the output.

---

## 🧠 Technical Concepts

To understand and build this project, familiarity with the following concepts is required:

- **Reverse Shells:** Understanding how the target connects _back_ to the attacker (bypassing inbound firewalls).
- **Networking:** Knowledge of **Ports** (listening/forwarding) and **IP Addresses**.
- **Socket Programming:** Using Python's `socket` library for TCP communication.
- **Compilation:** Converting Python scripts to executable files (`.exe`) for Windows targets.

---

## 🚀 How to Run

### 1. Preparation

Before running, you must compile the client script into an executable for the Windows target.

- **Tool:** `pyinstaller`
- **Command:** `pyinstaller --onefile --noconsole backdoor.py`

### 2. Execution Steps

**Step A: Start the Server (Kali Linux)**
On your attacking machine, run the server script to start listening for the connection:

```bash
python3 server.py
```
