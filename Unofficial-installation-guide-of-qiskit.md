# Index

- [Introduction](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#introduction)
- [Prerequisites](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#prerequisites)
- [Virtual env](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#python-virtual-environment-management)
- [Install](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#install-qiskit)
- [Upgrade](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#upgrade-qiskit)
- [Configure (credentials, etc.)](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#configure-your-credentials)
- [FAQ](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#faq)


# Introduction

This is an unofficial installation guide of qiskit as of Mar 20, 2019.
Although there is an [official documentation](https://qiskit.org/documentation/install.html),
I describe the details for those who use the official build of Python rather than Anaconda Python for each platform (Windows, macOS, Ubuntu). I recommend Anaconda users to follow the [the official documentation](https://qiskit.org/documentation/install.html). Note that I do not recommend pyenv because I saw some troubles with Qiskit.

I suppose the following platforms in this guide.
- Windows 10 1803, 1809
- macOS High Sierra
- Ubuntu 18.04, 18.10

# Prerequisites

If you use Google Colaboratory, you need just a browser. See [Qiskit on Google Colab](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#qiskit-on-google-colab). The following instructions are for those who install qiskit locally.

## Windows

- Visual C++ runtime component (one of the following items)
  - [Microsoft Visual C++ Redistributable for Visual Studio 2017](https://go.microsoft.com/fwlink/?LinkId=746572)
  - [Microsoft Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-US/download/details.aspx?id=48145)
- Python (I recommend 3.6)
  - [Official build](https://www.python.org)
  - There is a [issue](https://github.com/Qiskit/qiskit-aer/issues/80) around Aer with Python 3.7
- (Optional, if you need to build any binary) [Build Tools for Visual Studio 2017](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2017) 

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

## 0.7 or later
```
$ python3 -m venv /path/to/envs/qiskit
$ source /path/to/envs/qiskit/bin/activate
(qiskit)$ python -m pip install -U pip wheel setuptools
(qiskit)$ pip install --prefer-binary qiskit qiskit-aqua notebook matplotlib 
```

Note that installation of qiskit 0.7.2 has a problem with pip 19.0.2. See an [issue](https://github.com/Qiskit/qiskit/issues/78) if you have a trouble with them.


## 0.6 (optional)
```
$ python3 -m venv /path/to/envs/qiskit-0.6
$ source /path/to/envs/qiskit-0.6/bin/activate
(qiskit-0.6)$ python -m pip install -U pip wheel setuptools
(qiskit-0.6)$ pip install --prefer-binary qiskit==0.6.1 qiskit-aqua==0.3.1 notebook 
```

## Development version (Github)
See [this section](https://github.com/t-imamichi/qiskit-utility/wiki/Unofficial-installation-guide-of-qiskit#work-with-the-development-version-of-qiskit)


### Additional step for Windows

Qiskit-aqua depends on [CVXOPT](https://cvxopt.org) and its binary for Windows requires a special build of Numpy.
You need to download and install a relevant numpy wheel in the following link.
- https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy

For example, if you use Python 3.6 on Windows, you download "numpy-1.15.4+mkl-cp36-cp36m-win_amd64.whl" and install it as follows.
```
# before you install qiskit
(qiskit)$ pip install numpy-1.15.4+mkl-cp36-cp36m-win_amd64.whl
```


# Upgrade Qiskit
```
$ source /path/to/envs/qiskit/bin/activate
(qiskit)$ pip install -U --prefer-binary qiskit qiskit-aqua
```


# Configure your credentials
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
                         
>>> # execute the circuit on a real device
>>> from qiskit IBMQ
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

>>> # execute the circuit on a simulator
>>> from qiskit import Aer
>>> Aer.backends()
[<QasmSimulator('qasm_simulator') from AerProvider()>,
 <StatevectorSimulator('statevector_simulator') from AerProvider()>,
 <UnitarySimulator('unitary_simulator') from AerProvider()>]
>>> result = execute(qc, backend=Aer.get_backend('qasm_simulator')).result()
>>> print(result.get_counts())
{'00': 520, '11': 504}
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
If you want to use Qiskit on [Google Colaboratory](https://colab.research.google.com/), you need a workaround for a while. [An issue](https://github.com/Qiskit/qiskit-aer/issues/65) will be resolved in the upcoming version. The following script installs the up-to-date version of qiskit on Colab.

```
!pip install -U qiskit qiskit-aqua
!cp /usr/local/lib/python3.6/site-packages/*.so /usr/local/lib/python3.6/dist-packages/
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

## Upgrading 0.6 to 0.7
Upgrading qiskit 0.6 to 0.7 has an issue as reported [here](https://github.com/Qiskit/qiskit-terra/issues/1599).
If you want to upgrade qiskit 0.6 in your environment, I recommend the following commands. Note that `pip install -U qiskit` does not work in this case.
```
$ python3 -m venv /path/to/envs/your_env
$ source /path/to/envs/your_env/bin/activate
(your_env)$ python -m pip install -U pip wheel setuptools
(your_env)$ pip install qiskit==0.6.1 qiskit-aqua==0.3.1 notebook 
... using qiskit 0.6.1 ...
(your_env)$ pip uninstall qiskit  # uninstall qiskit==0.6.1
(your_env)$ pip install qiskit    # clean install qiskit==0.7
... using qiskit 0.7 ...
```