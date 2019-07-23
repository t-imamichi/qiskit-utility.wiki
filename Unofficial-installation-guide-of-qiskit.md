This is an unofficial installation guide of qiskit as of July 23, 2019.

# Index

- [Introduction](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#introduction)
- [Prerequisites](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#prerequisites)
- [Install](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#python-virtual-environment-management)
- [Upgrade](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#upgrade-qiskit)
- [Configure (credentials, etc.)](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#configure-your-credentials)
- [FAQ](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#faq)


# Introduction

Although there is an [official documentation](https://qiskit.org/documentation/install.html),
I describe the details for those who use the official build of Python rather than Anaconda Python for each platform (Windows, macOS, Ubuntu). I recommend Anaconda users to follow the [the official documentation](https://qiskit.org/documentation/install.html). Note that I do not recommend pyenv because I saw some troubles with Qiskit.

I suppose the following platforms in this guide.
- Windows 10 1809
- macOS High Sierra
- Ubuntu 18.04 or later

# Prerequisites

If you use Google Colaboratory, you need just a browser. See [Qiskit on Google Colab](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#qiskit-on-google-colab). The following instructions are for those who install qiskit locally.

## Windows

- Visual C++ runtime component (one of the following items)
  - [Microsoft Visual C++ Redistributable for Visual Studio 2017](https://go.microsoft.com/fwlink/?LinkId=746572)
  - [Microsoft Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48145)
- Python
  - [Official build](https://www.python.org)
    - [Using Python on Windows](https://docs.python.org/3/using/windows.html)
- (Optional, if you need to build any binary) [Build Tools for Visual Studio 2017](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2017) 

## macOS
- Xcode command line tools
```
$ xcode-select --install
```
- Python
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

You can create a new environment "my_env" as follows. You need to do it only once.
```
(macOS and Ubuntu)
$ python3 -m venv /path/to/my_env  # make an environment

(Windows)
$ python -m venv \path\to\my_env  # make an environment
```

You can activate your environment as follows.
```
(macOS and Ubuntu)
$ source /path/to/my_env/bin/activate  # activate an environment

(Windows)
$ \path\to\my_env\Scripts\activate  # activate an environment
```

I show sample scripts for macOS and Ubuntu in the following sections. Note that Windows users need to change them accordingly.

# Install Qiskit

Note: pip 19.2 has an [issue](https://github.com/pypa/pip/issues/6772).

## 0.11 or later

### Lightweight installation (without qiskit aqua and chemistry)
If you want only the basic functionality of qiskit, you can install the core packages only.
```
$ python3 -m venv /path/to/envs/qiskit
$ source /path/to/envs/qiskit/bin/activate
(qiskit)$ python -m pip install -U "pip!=19.2" wheel setuptools
(qiskit)$ pip install qiskit-terra qiskit-ibmq-provider qiskit-aer notebook matplotlib
```

### Full installation
Since qiskit 0.9, the meta package `qiskit` includes qiskit-aqua and qiskit-chemistry.
Note that the meta package does not always follow the latest qiskit-aqua.
If you need the latest version of everything, see the following steps.
```
$ python3 -m venv /path/to/envs/qiskit
$ source /path/to/envs/qiskit/bin/activate
(qiskit)$ python -m pip install -U "pip!=19.2" wheel setuptools
(qiskit)$ pip install qiskit qiskit-aqua notebook matplotlib 
```

## 0.8 (optional)
```
$ python3 -m venv /path/to/envs/qiskit-0.8
$ source /path/to/envs/qiskit-0.8/bin/activate
(qiskit-0.8)$ python -m pip install -U pip wheel setuptools
(qiskit-0.8)$ pip install --prefer-binary qiskit==0.8.1 qiskit-aqua==0.4.1 notebook matplotlib 
```

## Development version (Github)
See [this section](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#work-with-the-development-version-of-qiskit)


### Additional step for Windows

Qiskit-aqua depends on [CVXOPT](https://cvxopt.org) and its binary for Windows requires a special build of Numpy.
You need to download and install a relevant numpy wheel in the following link.
- https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy

For example, if you use Python 3.6 on Windows, you download "numpy-1.16.4+mkl-cp36-cp36m-win_amd64.whl" and install it as follows.
```
# before you install qiskit
(qiskit)$ pip install numpy-1.16.4+mkl-cp36-cp36m-win_amd64.whl
```


# Upgrade Qiskit
You can upgrade qiskit as follows. Note that I recommend the following steps only for minor version-ups.
```
$ source /path/to/envs/qiskit/bin/activate
(qiskit)$ pip install -U qiskit
(qiskit)$ pip install -U qiskit-aqua  # if you have aqua too
```

If a major version-up is released, I recommend to create a new virtual environment to test the new functionality. It is because the new version may break the compatibility to the previous versions.


# Configure your credentials
Since July 2019, you need to update your credential once. See [the official guide](https://github.com/Qiskit/qiskit-ibmq-provider/#updating-your-ibm-q-experience-credentials).

- Register your token (replace 'MY_API_TOKEN' and 'MY_QCONSOLE_URL' with your token and URL). You run the following script just once. Qiskit generates `qiskitrc` file including your credentials.
```
$ source /path/to/envs/qiskit/bin/activate
(qiskit) $ python
>>> from qiskit import IBMQ
>>> IBMQ.save_account('MY_API_TOKEN')                     # IBM Q Experience users
>>> IBMQ.save_account('MY_API_TOKEN', 'MY_QCONSOLE_URL')  # IBM Q Console users (Q Network or Q Hub members only) 
>>> exit()
```
- Load your accounts when you run your script. You can call IBM Q APIs if you run `IBMQ.load_accounts()`.
  - If you get an error when calling `IBMQ.load_accounts()`, check whether your credentials in `~/.qiskit/qiskitrc` file are correct. If not, remove `qiskitrc` and try `IBMQ.save_account()` with correct ones again.
```
(qiskit) $ python
>>> from qiskit import QuantumCircuit, QuantumRegister, ClassicalRegister, execute
>>> qr = QuantumRegister(2)
>>> cr = ClassicalRegister(2)
>>> qc = QuantumCircuit(qr, cr)
>>> qc.h(qr[0])
>>> qc.cx(qr[0], qr[1])
>>> qc.measure(qr, cr)
>>> print(qc)
         ┌───┐        ┌─┐
q0_0: |0>┤ H ├──■─────┤M├
         └───┘┌─┴─┐┌─┐└╥┘
q0_1: |0>─────┤ X ├┤M├─╫─
              └───┘└╥┘ ║ 
 c0_0: 0 ═══════════╬══╩═
                    ║    
 c0_1: 0 ═══════════╩════

>>> # execute the circuit on a simulator
>>> from qiskit import Aer
>>> Aer.backends()
[<QasmSimulator('qasm_simulator') from AerProvider()>,
 <StatevectorSimulator('statevector_simulator') from AerProvider()>,
 <UnitarySimulator('unitary_simulator') from AerProvider()>]
>>> result = execute(qc, backend=Aer.get_backend('qasm_simulator')).result()
>>> print(result.get_counts())
{'00': 520, '11': 504}
                         
>>> # execute the circuit on a real device
>>> from qiskit import IBMQ
>>> IBMQ.load_accounts()
>>> print(IBMQ.backends())
[<IBMQBackend('ibmqx4') from IBMQ()>,
 <IBMQBackend('ibmqx2') from IBMQ()>,
 <IBMQBackend('ibmq_16_melbourne') from IBMQ()>,
 <IBMQBackend('ibmq_qasm_simulator') from IBMQ()>]
>>> result = execute(qc, backend=IBMQ.get_backend('ibmqx4')).result()
... It may take a long time ...
>>> print(result.get_counts())
{'10': 61, '00': 447, '11': 443, '01': 73}
```
- See the [official documentation](https://qiskit.org/documentation/install.html#access-ibm-q-devices) for the details.


# Try tutorials

- Clone the repository
```
$ git clone https://github.com/Qiskit/qiskit-tutorials.git
```
- Start Jupyter notebook
```
$ cd qiskit-tutorials
$ source /path/envs/qiskit/bin/activate
(qiskit) $ jupyter notebook
```

# Configure Pycharm
If you develop your programs on Pycharm, you need to register your environment to Pycharm.

- File > Settings > Project > Project Interpreter > "Gear" mark > Add > Virtualenv Environment > Existing environment > Interpreter
- Choose "python" in your environment
  - usually located in /path/to/envs/qiskit/bin/python (macOS and Linux), \path\to\envs\qiskit\Scripts\python.exe (Windows)

# Qiskit on Google Colab
If you want to use Qiskit on [Google Colaboratory](https://colab.research.google.com/), you need a workaround for a while. [An issue](https://github.com/Qiskit/qiskit-aer/issues/65) is resolved in qiskit 0.9. The following script installs the up-to-date version of qiskit on Colab.

```
%pip install qiskit
!cp /usr/local/lib/python3.6/site-packages/*.so /usr/local/lib/python3.6/dist-packages/ # for qiskit 0.8
```


# Work with the development version of Qiskit
If you want to contribute to Qiskit, you need to install the development version of Qiskit by cloning the Github repository. The following is an example to install the development version of Qiskit Terra and Aqua in a new environment 'qiskit-dev'.
```
$ git clone git@github.com:(your account)/qiskit-terra.git
$ git clone git@github.com:(your account)/qiskit-aqua.git
$ python3 -m venv /path/to/envs/qiskit-dev
$ source /path/to/envs/qiskit-dev/bin/activate
(qiskit-dev)$ python -m pip install -U pip wheel setuptools
(qiskit-dev)$ pip install cython 
(qiskit-dev)$ cd qiskit-terra
(qiskit-dev)$ git checkout (your Terra branch)
(qiskit-dev)$ pip install -e .
(qiskit-dev)$ cd ../qiskit-aqua
(qiskit-dev)$ git checkout (your Aqua branch)
(qiskit-dev)$ pip install -e .
```

# FAQ
- When installing qiskit, 'Failed to build qiskit' appears as follows. It is an intentional behavior. No problem.
```
$ pip install qiskit
...
Building wheels for collected packages: qiskit
  Building wheel for qiskit (setup.py) ... error
  running bdist_wheel
  
  ----------------------------------------
  Failed building wheel for qiskit
  Running setup.py clean for qiskit
Failed to build qiskit
...
```
See the [release note](https://github.com/Qiskit/qiskit/releases/tag/0.7.3) of qiskit 0.7.3.
> During installation, failing building the qiskit wheel is expected. This is intended.

- `ChangedInMarshmallow3Warning` appears as follows. No problem. This warning will be removed in the upcoming version.
  - Reference: https://github.com/Qiskit/qiskit-terra/issues/1782
```
/.../lib/python3.6/site-packages/marshmallow/schema.py:364: ChangedInMarshmallow3Warning: strict=False is not recommended. In marshmallow 3.0, schemas will always be strict. See https://marshmallow.readthedocs.io/en/latest/upgrading.html#schemas-are-always-strict
  ChangedInMarshmallow3Warning
```