# Introduction

This is an unofficial installation guide of qiskit.
Although there is an [official guide](https://github.com/Qiskit/qiskit/blob/master/doc/install.rst),
I need to describe more details such as prerequisite components for each platform (Windows, macOS, Ubuntu)
and Python virtual environment management.

I suppose the following platforms in this guide.
- Windows 10 1803
- macOS High Sierra
- Ubuntu 18.04, 18.10

# Prerequisites
## Windows

- Visual C++ runtime component (one of the following items)
  - [Microsoft Visual C++ Redistributable for Visual Studio 2017](https://go.microsoft.com/fwlink/?LinkId=746572)
  - [Microsoft Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48145)
- Python (I recommend 3.6 or later)
  - [Official build](https://www.python.org)

## macOS
- Xcode command line tools
```
$ xcode-select --install
```
- Python (I recommend 3.6 or later)
  - [Official build](https://www.python.org)
 
## Ubuntu
- Python3 and libraries
```
$ sudo apt install python3 libpython3-dev python3-venv build-essential
```

# Python virtual environment management
I recommend to use a virtual environment management for Python such as venv and pyenv.
You can switch between environments with different qiskit versions.
I use [venv](https://packaging.python.org/tutorials/installing-packages/#creating-virtual-environments) in this guide.

If Anaconda users install qiskit directly without an environment, an [error](https://github.com/Qiskit/qiskit-terra/issues/1641) may occur with sympy. So, I recommend a virtual environment management to Anaconda users too.

You can create a new environment "my_env" and activate it as follows.
```
(macOS and Ubuntu)
$ python3 -m venv /path/to/my_env
$ source /path/to/my_env/bin/activate

(Windows)
$ python -m venv \path\to\my_env
$ \path\to\my_env\Scripts\activate
```
I show sample scripts for macOS and Ubuntu in the following sections. Note that Windows users need to change them accordingly.

# Qiskit

## 0.6
```
$ python3 -m venv ~/envs/qiskit-0.6
$ source ~/envs/qiskit-0.6/bin/activate
(qiskit-0.6)$ python -m pip install -U pip wheel setuptools
(qiskit-0.6)$ pip install qiskit==0.6.1 qiskit-aqua==0.3.1 notebook 
```

## 0.7
```
$ python3 -m venv ~/envs/qiskit-0.7
$ source ~/envs/qiskit-0.7/bin/activate
(qiskit-0.7)$ python -m pip install -U pip==19.0.1 wheel setuptools
(qiskit-0.7)$ pip install qiskit qiskit-aqua notebook matplotlib 
```

Note that installation of qiskit 0.7.2 has a problem with pip 19.0.2. So, I install pip 19.0.1 in the example. See an [issue](https://github.com/Qiskit/qiskit/issues/78) for the details.

### Additional step for Windows

Qiskit-aqua depends on [CVXOPT](https://cvxopt.org) and its binary for Windows requires a special build of Numpy.
You need to download and install a relevant numpy wheel in the following link.
- https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy

For example, if you use Python 3.7 on Windows, you download "numpy-1.15.4+mkl-cp37-cp37m-win_amd64.whl" and install it as follows.
```
# after you install qiskit
(qiskit-0.6 or qiskit-0.7)$ pip install numpy-1.15.4+mkl-cp37-cp37m-win_amd64.whl
```

### Upgrading 0.6 to 0.7
Upgrading qiskit 0.6 to 0.7 has an issue as reported [here](https://github.com/Qiskit/qiskit-terra/issues/1599).
If you want to upgrade qiskit 0.6 in your environment, I recommend the following commands. Note that `pip install -U qiskit` does not work in this case.
```
$ python3 -m venv ~/envs/your_env
$ source ~/envs/your_env/bin/activate
(your_env)$ python -m pip install -U pip wheel setuptools
(your_env)$ pip install qiskit==0.6.1 qiskit-aqua==0.3.1 notebook 
... use qiskit 0.6.1 ...
(your_env)$ pip uninstall qiskit  # uninstall qiskit==0.6.1
(your_env)$ pip install qiskit    # clean install qiskit==0.7
... use qiskit 0.7 ...
```

# Configure your credentials
Follow the [official guide](https://github.com/Qiskit/qiskit/blob/master/docs/install.rst#configure-your-api-token-and-ibmq-credentials)