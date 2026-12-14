# VS Code setup for RouteTS on ETTh1

## 1. Python and VS Code extensions

Python 3.13.6 is already available on this computer. PyTorch supports Python 3.10 through 3.14 on Windows, so this interpreter works for the project.

Install these Microsoft VS Code extensions:

- Python (ms-python.python)
- Pylance (ms-python.vscode-pylance)
- Jupyter (ms-toolsai.jupyter)

VS Code will recommend them when you open this folder.

## 2. Open the project

Choose **File > Open Folder** and select the folder containing ETTh1.csv.

## 3. Create the project environment

Open **Terminal > New Terminal** and run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If PowerShell blocks activation, do not change the computer's execution policy. Use .\.venv\Scripts\python.exe instead of python in the install commands below.

## 4. Install PyTorch and the other packages

For a CPU setup, install the CPU build of PyTorch inside the activated environment:

```powershell
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
```

Then install the remaining project requirements:

```powershell
python -m pip install -r requirements.txt
```

CUDA is optional. The notebook will use a detected compatible NVIDIA GPU, or fall back to CPU.

## 5. Select the environment and run the notebook

1. Press **Ctrl+Shift+P** and choose **Python: Select Interpreter**.
2. Choose the interpreter path containing .venv.
3. Open RouteTS_ETTh1.ipynb and select the same .venv in its kernel picker.
4. Run the cells from top to bottom.

To confirm package availability:

```powershell
python -c "import torch, numpy, pandas, matplotlib, ipykernel; print(torch.__version__); print(torch.cuda.is_available())"
```

## Libraries used

PyTorch implements RouteTS and training; NumPy and pandas prepare the CSV; Matplotlib plots results; the VS Code Jupyter extension provides notebook support, and ipykernel provides the Python kernel.

Keras/TensorFlow and Dask are not needed for this PyTorch model and 17,420-row dataset.
