# 🔍 Network Port Scanner

A simple Python-based multi-threaded port scanner that detects open ports on a target system.

---

## 🚀 Features
- Scan custom port ranges
- Multi-threaded scanning (fast)
- Detect open ports
- Simple command-line interface

---

## 🛠️ Technologies Used
- Python 3
- Socket Programming
- Threading

---

## 📌 How It Works
The scanner attempts TCP connections to each port in the given range:
- Open ports respond successfully
- Closed ports reject or timeout

---

## ▶️ How to Run

```bash
python3 scanner.py