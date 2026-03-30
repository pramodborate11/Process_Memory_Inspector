# 🧠 Process Memory Inspector

A Linux-based C program that inspects a running process using its PID and displays detailed information about the process and its memory layout.

---

## 📌 Features

* Inspect process using PID
* Display process details:

  * Name
  * PID
  * State
  * Number of threads
* Show memory layout:

  * Heap
  * Stack
  * Text (Executable)
  * Data (Writable)
  * VDSO / VVAR
  * Anonymous memory

---

## ⚙️ How It Works

This program reads system files from the `/proc` filesystem:

* `/proc/[pid]/status` → to get process information
* `/proc/[pid]/maps` → to get memory layout

---

## 🛠️ Technologies Used

* C Programming
* Linux System Programming
* `/proc` filesystem

---

## 🚀 How to Run

### 1. Compile the program

```bash
gcc process_memory_inspector.c -o inspector
```

### 2. Run the program

```bash
./inspector
```

### 3. Enter PID

```bash
Enter the PID of a process that you want to inspect
```

---

## 📋 Sample Output

```
----------- Marvellous Process Inspector -----------

Enter the PID of a process that you want to inspect
1234

------------------- Process Information ------------------
Name:   bash
Pid:    1234
State:  S (sleeping)
Threads:    1

----------------------- Memory Layout --------------------
...
```

---

## 🧩 Code Overview

* `GetSectionType()` → Identifies memory section (Heap, Stack, Text, Data, etc.)
* `ShowProcessInformation()` → Displays process details
* `ShowMemoryLayout()` → Displays memory structure

---

## ⚠️ Requirements

* Linux OS
* GCC Compiler

---

## ❗ Limitations

* Works only on Linux
* Requires a valid PID

---

## 📈 Future Improvements

* Add GUI interface
* Export output to file
* Real-time monitoring

---

## 👨‍💻 Author

**Pramod Borate**
