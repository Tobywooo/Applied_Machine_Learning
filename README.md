# Applied_Machine_Learning
Coursework for 6165 Summer Session 2026

## Getting Started: EDA_Lab_1

These steps set up a local development environment in VS Code so you can run the
`EDA_Lab_1` notebooks against the dataset. Creating an isolated virtual
environment (venv) keeps this lab's dependencies separate from your system
Python and other projects, ensuring reproducible results.

### 1. Load the dataset

Place the `used_cars_data.csv` dataset into the `data/` folder at the root of
this repository:

```
Applied_Machine_Learning/
└── data/
    └── used_cars_data.csv
```

### 2. Move into the lab folder

```powershell
cd EDA_Lab_1
```

### 3. Create a Python virtual environment

```powershell
python -m venv venv
```

### 4. Activate the virtual environment

Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source venv/bin/activate
```

### 5. Install the requirements

```powershell
pip install -r requirements.txt
```

### Using the environment in VS Code

Open the repository in VS Code, then open one of the `EDA_Lab_1` notebooks. In
the top-right kernel selector, choose the interpreter from the `venv` you just
created (`EDA_Lab_1/venv`). VS Code will use this environment to run the
notebook cells, with all the lab dependencies (pandas, numpy, matplotlib,
seaborn, ipykernel) available locally.
