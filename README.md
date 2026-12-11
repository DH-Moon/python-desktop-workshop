# python-desktop-workshop
Building Desktop Applications with Python (PySide6)

<img width="1129" height="850" alt="com_cap" src="https://github.com/user-attachments/assets/5cbb9760-0f11-4060-9bba-3e209e86bee4" />

# Nuclear Toolbox — Installation Guide

Nuclear Toolbox is a desktop GUI application developed using Python and PySide6 for nuclear physics and nuclear data analysis.
The application supports both **Windows and macOS**.

## 1. Requirements and Recommended Environment

- **Operating system:** macOS or Windows 10/11 (64-bit).
- **Python:** **3.12 or 3.13 (recommended)**.
- **Compatibility note:** Python **3.11 also works**; the application has been successfully run with Python 3.11 on macOS.
- **Python packages:** Install the dependencies listed in `requirements.txt`.
- **Internet connection:** Needed for the initial package installation and for online nuclear data retrieval. Some bundled or cached data can be used offline.

**Note:** Python 3.12 and 3.13 are recommended for workshop setup, but they are not strict requirements. The application has also been successfully run with Python 3.11 on macOS. Windows installation and virtual-environment setup have been tested; individual features may still depend on the local network and system configuration.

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

**Step 1. Install Python (if needed).** Download a Python 3.12 or 3.13 installer from [python.org](https://www.python.org/downloads/windows/).

- In the traditional Windows installer, **check `Add python.exe to PATH`** (sometimes shown as `Add Python to PATH`) before clicking **Install Now**. **Recommended, not mandatory:** this makes `python` accessible directly from a terminal. The `py` launcher can work even when `python` is not on PATH.
- If Python is already installed and `py --version` works, you do not need to reinstall it just to enable PATH.
- If you install Python now, **close and reopen PowerShell** before checking the commands.

**Step 2.** Open the project directory in File Explorer.

Right-click inside the folder and select **Open in Terminal** (PowerShell). Make sure the terminal is in the folder containing `main.py`.

**Step 3.** Check your Python version (**3.12 or 3.13 recommended**; **3.11 has also been verified on macOS**):

```powershell
py --version
```

You can also check whether the PATH option is working:

```powershell
python --version
```

If `py` is not recognized but `python` works, use `python` in the next step. If neither command works, confirm that Python is installed, reopen PowerShell, and review the PATH setting.

**Step 4.** Create a virtual environment:

```powershell
py -m venv .venv
```

If you used `python --version` instead of `py --version`, use `python -m venv .venv`. When multiple Python versions are installed, `py -3.12 -m venv .venv` selects Python 3.12 explicitly (if installed).

**Step 5.** Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

You should see `(.venv)` at the beginning of your terminal prompt.

**If PowerShell reports that running scripts is disabled:** You can enable activation scripts for your Windows user account by running the following command in PowerShell:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

If a confirmation prompt appears, enter **`Y`** and press **Enter**. Then retry:

```powershell
.\.venv\Scripts\Activate.ps1
```

This changes the execution policy **for your Windows user account** (not for all users) and persists across terminal sessions. `RemoteSigned` permits local scripts while requiring appropriate signatures for scripts downloaded from the internet. **Use this option only if permitted by your organization's IT policy.** If a company-managed computer enforces a stricter Group Policy, the change may not take effect.

**Alternative — no execution-policy change required:** You do **not** need to activate the virtual environment to install packages or run this application. Skip activation and use:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

**Step 6.** Install the required packages:

```powershell
python -m pip install -r requirements.txt
```

**Step 7.** Run Nuclear Toolbox:

```powershell
python main.py
```

The Nuclear Toolbox GUI should appear.

**Step 8 (optional).** When finished, deactivate the environment:

```powershell
deactivate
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

Install Python from python.org. On Windows, selecting **Add python.exe to PATH** in the traditional installer is recommended for terminal use. Open a **new** PowerShell window, then try `py --version` and `python --version`. If `py` works, you can still create the virtual environment with `py -m venv .venv` even if `python` is not on PATH.

**`ModuleNotFoundError`**

Check that the virtual environment is activated, and run `python -m pip install -r requirements.txt` again. Alternatively, use the virtual environment's Python executable directly as shown above.

**PowerShell says running scripts is disabled**

See **Section 5, Step 5**. You can either run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` (if allowed by your IT policy), confirm with `Y` when prompted, and activate again; **or** avoid changing the policy by using `.\.venv\Scripts\python.exe` directly. Activation is convenient but not required.

**Missing nuclear data**

Check that the `nuclear_data` directory has been extracted and is located beside `main.py`. Avoid an extra nested `nuclear_data/nuclear_data/` directory.

**Online nuclear data retrieval fails**

Internet access may be restricted by the remote data server. The bundled default proton activation example can be used without online retrieval if the required data files are present.

## 8. Notes

- The application runs from Python source code. No compilation is required.
- Windows and macOS use the same Python source files.
- The `.venv` directory is created separately on each computer and should not be distributed.
- CERN ROOT is optional and is only needed to compile and run exported ROOT plotting code.

## References

- [Python documentation — Using Python on Windows (Python 3.13)](https://docs.python.org/3.13/using/windows.html)
- [Python documentation — `venv`](https://docs.python.org/3/library/venv.html)
- [Microsoft Learn — PowerShell execution policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)

## Nuclear Data Sources and Acknowledgements

This software was developed for non-commercial research and educational purposes.

The Nuclear Data Viewer utilizes experimental and evaluated nuclear reaction data from publicly available nuclear data libraries.

### 1. EXFOR (IAEA Nuclear Data Services)

Experimental nuclear reaction data are provided by the EXFOR database, maintained by the International Network of Nuclear Reaction Data Centres (NRDC) under the auspices of the International Atomic Energy Agency (IAEA).

- Website: https://www-nds.iaea.org/exfor/
- Reference: N. Otuka et al., "Towards a More Complete and Accurate Experimental Nuclear Reaction Data Library (EXFOR)," *Nuclear Data Sheets* **120**, 272–276 (2014).
- DOI: https://doi.org/10.1016/j.nds.2014.07.065

### 2. TENDL (TALYS-based Evaluated Nuclear Data Library)

Evaluated nuclear reaction data are obtained from the TENDL library, developed using the TALYS nuclear model code system.

- Website: https://tendl.imperial.ac.uk/
- Reference: A.J. Koning et al., "TENDL: Complete Nuclear Data Library for Innovative Nuclear Science and Technology," *Nuclear Data Sheets* **155**, 1–55 (2019).
- DOI: https://doi.org/10.1016/j.nds.2019.01.002

### Disclaimer

This is an independently developed software project.

Users should verify the accuracy and applicability of nuclear data and calculation results before using them for scientific research.
