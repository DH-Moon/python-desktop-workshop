# python-desktop-workshop
Building Desktop Applications with Python (PySide6)

# Nuclear Toolbox — Installation Guide

Nuclear Toolbox is a desktop GUI application developed using Python and PySide6 for nuclear physics and nuclear data analysis.
The application supports both **Windows and macOS**.

## 1. Requirements

- Windows 10/11 (64-bit) or macOS
- Python 3.12 or 3.13 (64-bit)
- Internet connection for installation and online nuclear data retrieval

Download Python from the [official Python website](https://www.python.org/downloads/).

## 2. Download the Project

1. Download the workshop files from this GitHub repository.
2. Extract the downloaded ZIP file.
3. If `nuclear_data.zip` is provided separately, extract it into the project directory.
4. Make sure `main.py`, `requirements.txt`, and the `nuclear_data` folder are in the same directory.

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

## 3. Installation — macOS

**Step 1.** Open Terminal and navigate to the project directory.

**Step 2.** Check your Python version:

```bash
python3 --version
```

**Step 3.** Create a virtual environment:

```bash
python3 -m venv .venv
```

**Step 4.** Install the required packages:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

**Step 5.** Run Nuclear Toolbox:

```bash
.venv/bin/python main.py
```

The Nuclear Toolbox GUI should appear.

## 4. Installation — Windows

**Step 1.** Open the project directory in File Explorer.

Right-click inside the folder and select **Open in Terminal** (PowerShell).

**Step 2.** Check your Python version:

```powershell
py --version
```

**Step 3.** Create a virtual environment:

```powershell
py -m venv .venv
```

If `py` is not recognized, try `python` instead.

**Step 4.** Install the required packages:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Step 5.** Run Nuclear Toolbox:

```powershell
.\.venv\Scripts\python.exe main.py
```

The Nuclear Toolbox GUI should appear.

## 5. Running the Program Again

You only need to install the required packages once.

For subsequent runs, open a terminal in the project directory and execute:

**macOS**

```bash
.venv/bin/python main.py
```

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\python.exe main.py
```

## 6. Troubleshooting

**Python is not recognized**

Install Python from python.org. On Windows, ensure that Python is available from the terminal.

**ModuleNotFoundError**

Make sure the required packages were installed into the project's virtual environment using `requirements.txt`.

**Missing nuclear data**

Check that the `nuclear_data` directory has been extracted and is located beside `main.py`.

**Online nuclear data retrieval fails**

Internet access may be restricted by the remote data server. The bundled default proton activation example can be used without online retrieval.

## 7. Notes

- The application runs from Python source code. No compilation is required.
- Windows and macOS use the same Python source files.
- The `.venv` directory is created separately on each computer.
- CERN ROOT is optional and is only needed to compile and run exported ROOT plotting code.
