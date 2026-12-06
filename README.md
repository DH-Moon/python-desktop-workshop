# python-desktop-workshop
Building Desktop Applications with Python (PySide6)

# Nuclear Toolbox — Installation Guide

Nuclear Toolbox is a desktop GUI application developed using Python and PySide6 for nuclear physics and nuclear data analysis.
The application supports both **Windows and macOS**.

## 1. Requirements and Recommended Environment

- **Operating system:** macOS or Windows 10/11 (64-bit).
- **Python:** **3.12 or 3.13 (recommended)**.
- **Compatibility note:** Python **3.11 also works**; the application has been successfully run with Python 3.11 on macOS.
- **Python packages:** Install the dependencies listed in `requirements.txt`.
- **Internet connection:** Needed for the initial package installation and for online nuclear data retrieval. Some bundled or cached data can be used offline.

**Note:** Python 3.12 and 3.13 are recommended for workshop setup, but they are not strict requirements. Python 3.11 has been verified to work on macOS. Compatibility of the complete application on Windows has not yet been verified, so Windows participants should test it before the workshop.

Download Python from the [official Python website](https://www.python.org/downloads/).

## 2. Download the Project

1. On this GitHub repository, select **Code → Download ZIP**.
2. Extract the downloaded ZIP file.
3. If `nuclear_data.zip` is provided separately, download it and extract it into the project directory.
4. Make sure `main.py`, `requirements.txt`, and the extracted `nuclear_data` folder are in the same directory.

The project structure should look like this:

```text
MyGUI/
├── main.py
├── data_service.py
├── proton_planner.py
├── nuclide_chart.py
├── requirements.txt
├── nuclear_data/
└── ... other Python files
```

The directory name may differ depending on how you downloaded the project. Run the commands below **from the folder containing `main.py`**.

## 3. About Python Virtual Environments

A **virtual environment** is a separate Python environment for one project. It allows Nuclear Toolbox to use its own packages without changing the Python packages used by other applications.

- **Create:** `python -m venv .venv` creates a `.venv` folder for the project. The exact command depends on the operating system (see below).
- **Activate:** Activating the environment makes `python` and `pip` refer to the project's environment in the current terminal.
- **Install:** Packages listed in `requirements.txt` are installed inside `.venv`, not globally.
- **Deactivate:** Run `deactivate` to return to the normal terminal environment.

**Important:** You create the environment and install packages **once per computer**. You activate it **again whenever you open a new terminal** to run the application. You do not need to recreate it each time.

The `.venv` folder should **not** be uploaded to GitHub or copied between macOS and Windows. Each participant should create their own environment.

## 4. Installation — macOS

**Step 1.** Open Terminal and navigate to the folder containing `main.py`.

**Step 2.** Check your Python version (Python **3.12 or 3.13 is recommended**; **3.11 also works**):

```bash
python3 --version
```

**Step 3.** Create a virtual environment:

```bash
python3 -m venv .venv
```

If multiple Python versions are installed, check which version `python3` points to. To explicitly use an installed Python 3.11, you can run `python3.11 -m venv .venv` instead.

**Step 4.** Activate the virtual environment:

```bash
source .venv/bin/activate
```

You should see `(.venv)` at the beginning of your terminal prompt.

**Step 5.** Install the required packages:

```bash
python -m pip install -r requirements.txt
```

**Step 6.** Run Nuclear Toolbox:

```bash
python main.py
```

The Nuclear Toolbox GUI should appear.

**Step 7 (optional).** When finished, deactivate the environment:

```bash
deactivate
```

## 5. Installation — Windows (PowerShell)

**Step 1.** Open the project directory in File Explorer.

Right-click inside the folder and select **Open in Terminal** (PowerShell). Make sure the terminal is in the folder containing `main.py`.

**Step 2.** Check your Python version (Python **3.12 or 3.13 is recommended**; **3.11 also works**):

```powershell
py --version
```

**Step 3.** Create a virtual environment:

```powershell
py -m venv .venv
```

If `py` is not recognized, try `python` instead (for both Steps 2 and 3). If several Python versions are installed and you specifically want Python 3.11, use `py -3.11 -m venv .venv` in Step 3.

**Step 4.** Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

You should see `(.venv)` at the beginning of your terminal prompt.

**Step 5.** Install the required packages:

```powershell
python -m pip install -r requirements.txt
```

**Step 6.** Run Nuclear Toolbox:

```powershell
python main.py
```

The Nuclear Toolbox GUI should appear.

**Step 7 (optional).** When finished, deactivate the environment:

```powershell
deactivate
```

**If PowerShell blocks activation:** You can skip Step 4 and use the virtual environment's Python directly, without changing PowerShell security settings:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

## 6. Running the Program Again

You only need to install the packages once. On later days, open a **new terminal in the project directory**, reactivate the virtual environment, and run the application.

**macOS**

```bash
source .venv/bin/activate
python main.py
```

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\Activate.ps1
python main.py
```

Afterward, type `deactivate` if you want to exit the virtual environment. Closing the terminal also ends the activation for that terminal session.

**Alternative (without activation):** You can run the application directly with `.venv/bin/python main.py` on macOS or `.\.venv\Scripts\python.exe main.py` on Windows.

## 7. Troubleshooting

**Python is not recognized**

Install Python from python.org. On Windows, make sure Python or the Python launcher (`py`) is available from the terminal. Restart the terminal after installing Python.

**`ModuleNotFoundError`**

Check that the virtual environment is activated, and run `python -m pip install -r requirements.txt` again. Alternatively, use the virtual environment's Python executable directly as shown above.

**PowerShell says running scripts is disabled**

Use the direct `.\.venv\Scripts\python.exe` commands in Section 5. Activation is convenient but not required.

**Missing nuclear data**

Check that the `nuclear_data` directory has been extracted and is located beside `main.py`. Avoid an extra nested `nuclear_data/nuclear_data/` directory.

**Online nuclear data retrieval fails**

Internet access may be restricted by the remote data server. The bundled default proton activation example can be used without online retrieval if the required data files are present.

## 8. Notes

- The application runs from Python source code. No compilation is required.
- Windows and macOS use the same Python source files.
- The `.venv` directory is created separately on each computer and should not be distributed.
- CERN ROOT is optional and is only needed to compile and run exported ROOT plotting code.
