# Installing Python on Windows (and a first virtual environment)

### Table of contents

- [1 Before you start](#1-before-you-start)
- [2 Install Python with the Python install manager](#2-install-python-with-the-python-install-manager)
- [3 Check the installation](#3-check-the-installation)
- [4 The classic installer (Python 3.15 and earlier)](#4-the-classic-installer-python-315-and-earlier)
- [5 A first virtual environment](#5-a-first-virtual-environment)
- [6 Anaconda: when to choose it](#6-anaconda-when-to-choose-it)
- [7 macOS and Linux](#7-macos-and-linux)
- [8 If things go wrong](#8-if-things-go-wrong)

### 1 Before you start

You need Windows 10 or 11, an internet connection, about 100 MB of free space, and permission to install programs.
Download Python **only from python.org** (or the Microsoft Store entry "Python Install Manager"). "Free Python setup"
files on other sites can carry malware.

Two words used below:

- **Terminal**: a window where you type commands. Press the Windows key, type **PowerShell** (or **Terminal**), press Enter.
- **PATH**: the list of folders in which Windows looks for a command. If Python's folder is on PATH, typing `python`
  works in every terminal.

### 2 Install Python with the Python install manager

Since Python 3.14, the makers of Python recommend the **Python install manager** for Windows. It installs Python, keeps
several versions side by side, and updates them.

1. Open **python.org → Downloads → Windows** and download the **Python install manager**.
2. Run the downloaded file. Check that the publisher is the **Python Software Foundation**, then press **Install**.
3. Open a terminal and type `python`, then Enter. The first time, the install manager downloads and installs the newest
   Python by itself. When it asks whether to add Python to PATH, answer **yes**.
4. When you see the prompt `>>>`, Python is running. Type `exit()` to leave.

### 3 Check the installation

Open a **new** terminal (a terminal reads PATH only when it opens) and type:

```text
python --version
py list
```

The first command prints the version, for example `Python 3.14.0`. The second lists every Python on the computer.
(With the classic installer of section 4, the launcher's list command is `py -0` instead.) Then run a one-line program
from the terminal:

```text
python -c "print('Hello')"
```

It prints `Hello`. IDLE, Python's own small editor, is now in the Start menu (search for **idle**); if it is not,
`py -m idlelib` opens it.

### 4 The classic installer (Python 3.15 and earlier)

The older full installer (an `.exe` file) is still offered up to Python 3.15; it stops with Python 3.16. If you use it,
tick **Add python.exe to PATH** on its first screen **before** you press **Install Now**. Without that tick, `python` is
"not recognized" in a terminal. At the end it shows **Setup was successful**; then check it as in section 3.

### 5 A first virtual environment

**Why.** Every project needs its own packages, sometimes in different versions: one project may need an old version of
pandas, another the newest. Installing everything into the one Python of the computer soon mixes them up. A **virtual
environment** is a private copy of Python's package folder for one project: packages installed into it stay with that
project and do not touch any other.

**How.** Python has the tool built in (the module `venv`). In a terminal, inside your project folder:

```text
python -m venv .venv
.venv\Scripts\Activate.ps1
```

The first line makes the environment in a folder named `.venv` (the dot keeps it out of the way). The second line
**activates** it in PowerShell: the prompt now starts with `(.venv)`, and `python` and `pip` now mean the environment's
own copies. Install packages as usual, for example `pip install pandas`; they go into `.venv` only. Type `deactivate`
to leave.

- In the older Command Prompt (cmd), activate with `.venv\Scripts\activate.bat` instead.
- If PowerShell refuses with "running scripts is disabled on this system", allow local scripts for your own user once:
  `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, then activate again.
- VS Code finds `.venv` by itself: choose it with **Python: Select Interpreter** (see [Setting Up VS Code for Python (Part 1)](003-vscode-1.md)).

To check that you are inside the environment, run `python -c "import sys; print(sys.prefix != sys.base_prefix)"`:
it prints `True` inside a virtual environment and `False` outside.

### 6 Anaconda: when to choose it

**Anaconda** is a separate distribution: its own Python plus hundreds of packages for data science (NumPy, pandas,
Matplotlib, Jupyter) and its own tool, `conda`, for environments. It is a large download (several GB). Choose it if you
want all the data-science tools at once with no setup; otherwise, the plain Python of section 2 with a virtual
environment (section 5) is lighter and is what most developers use. Anaconda's installation and Jupyter are described
in [Installing and Using Jupyter Notebook](002-jupyternb.md). Do not mix the two carelessly: a package installed for one Python is not
seen by the other.

### 7 macOS and Linux

- **macOS:** download the macOS installer from python.org → Downloads → macOS and open the `.pkg` file. In the
  Terminal, type `python3` (not `python`). A virtual environment: `python3 -m venv .venv`, then
  `source .venv/bin/activate`.
- **Linux** (Ubuntu and others): Python 3 is usually already there; check with `python3 --version`. If `venv` is
  missing, install it with `sudo apt install python3-venv`.

### 8 If things go wrong

| What you see | Why | Fix |
|---|---|---|
| `'python' is not recognized as an internal or external command …` | Python is not installed, or its folder is not on PATH | Open a **new** terminal. Still the same? Try `py`. Still the same? Run the installer again and allow PATH (section 2, step 3, or the tick in section 4) |
| Typing `python` opens the Microsoft Store | Windows' "app execution alias" points to the Store when it cannot find Python | Install Python (section 2). Then Start → **Manage app execution aliases**: the Python entries of the install manager must be **On** |
| `python --version` shows an old version | Two Pythons are installed; Windows finds the old one first | List them (`py list`, or `py -0`), uninstall the old one in Settings → Apps, or run programs with `py` |
| "running scripts is disabled on this system" when activating `.venv` | PowerShell's execution policy blocks scripts | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (section 5) |
| A package is "not found" although you installed it | It was installed into another Python or another environment | Activate the right environment first, then `python -m pip install <package>`: `python -m pip` always installs into the Python you are running |
