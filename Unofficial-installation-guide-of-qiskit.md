# Introduction

This is an unofficial installation guide of qiskit as of Feb 20, 2019.
Although there is an [official guide](https://github.com/Qiskit/qiskit/blob/master/docs/install.rst),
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
(your_env)$ python -m pip install -U pip==19.0.1 wheel setuptools
(your_env)$ pip install qiskit==0.6.1 qiskit-aqua==0.3.1 notebook 
... using qiskit 0.6.1 ...
(your_env)$ pip uninstall qiskit  # uninstall qiskit==0.6.1
(your_env)$ pip install qiskit    # clean install qiskit==0.7
... using qiskit 0.7 ...
```

# Configure your credentials
- Register your token (replace 'MY_API_TOKEN' and 'MY_QCONSOLE_URL' with your token and URL). You run the following script just once. Qiskit generates `qiskitrc` file including your credentials.
```
$ python
>>> from qiskit import IBMQ
>>> IBMQ.save_account('MY_API_TOKEN')                     # IBM Q Experience users
>>> IBMQ.save_account('MY_API_TOKEN', 'MY_QCONSOLE_URL')  # IBM Q Console users (Q Network or Q Hub members only) 
>>> exit()
```
- Load your accounts when you run your script. You can call IBM Q APIs if you run `IBMQ.load_accounts()`.
```
$ python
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
>>> print(execute(qc, backend=IBMQ.get_backend('ibmqx4')).result())
Result(backend_name='ibmqx4', backend_version='1.0.0', date=datetime.datetime(2019, 2, 19, 5, 21, 3, tzinfo=tzutc()), execution_id='1f3a43ac-3406-11e9-87a9-305a3a7b72bd', header=Obj(backend_name='ibmqx4'), job_id='unknown', qobj_id='21b5d1e6-14c5-4506-9a24-d722327f5166',
results=[ExperimentResult(data=ExperimentResultData(counts=Obj(0x0=449, 0x1=64, 0x2=55, 0x3=456)), header=Obj(clbit_labels=[['c0', 0], ['c0', 1]], compiled_circuit_qasm='OPENQASM 2.0;\ninclude "qelib1.inc";\nqreg q[5];\ncreg c0[2];\nu2(0,pi) q[1];\ncx q[1],q[0];\nu2(0,pi) q[1];\nu2(0,pi) q[0];\nbarrier q[0],q[1];\nmeasure q[1] -> c0[1];\nmeasure q[0] -> c0[0];\n', creg_sizes=[['c0', 2]], memory_slots=2, n_qubits=5, name='circuit0', qreg_sizes=[['q', 5]], qubit_labels=[['q', 0], ['q', 1], ['q', 2], ['q', 3], ['q', 4]]), shots=1024, success=True)], status='Successful completion', success=True)

>>> # execute the circuit on a simulator
>>> from qiskit import Aer
>>> Aer.backends()
[<QasmSimulator('qasm_simulator') from AerProvider()>,
 <StatevectorSimulator('statevector_simulator') from AerProvider()>,
 <UnitarySimulator('unitary_simulator') from AerProvider()>]
>>> print(execute(qc, backend=Aer.get_backend('qasm_simulator')).result())                                                              
Result(backend_name='qasm_simulator', backend_version='0.1.1', date=datetime.datetime(2019, 2, 19, 14, 41, 21, 873561), header=Obj(backend_name='qasm_simulator'), job_id='653abcc1-2ca0-4526-b940-1188fb8232a6', metadata={'omp_enabled': False, 'time_taken': 0.006928445}, qobj_id='f19698bf-94ef-4948-a41a-c64f5a828aa9',
results=[ExperimentResult(data=ExperimentResultData(counts=Obj(0x0=501, 0x3=523)), header=Obj(clbit_labels=[['c0', 0], ['c0', 1]], compiled_circuit_qasm='OPENQASM 2.0;\ninclude "qelib1.inc";\nqreg q0[2];\ncreg c0[2];\nh q0[0];\ncx q0[0],q0[1];\nmeasure q0[1] -> c0[1];\nmeasure q0[0] -> c0[0];\n', creg_sizes=[['c0', 2]], memory_slots=2, n_qubits=2, name='circuit0', qreg_sizes=[['q0', 2]], qubit_labels=[['q0', 0], ['q0', 1]]), metadata={'method': 'stabilizer'}, seed=863423785, shots=1024, status='DONE', success=True, time_taken=0.004087698)], status='COMPLETED', success=True, time_taken=0.008646726608276367)
```
- See the [official guide](https://github.com/Qiskit/qiskit/blob/master/docs/install.rst#configure-your-api-token-and-ibmq-credentials) for the details.

# FAQ
- When installing qiskit, 'Failed to build qiskit' appears as follows. It is an intentional behavior. No problem.
```
$ pip install qiskit
...
Building wheels for collected packages: qiskit
  Building wheel for qiskit (setup.py) ... done
  Running setup.py clean for qiskit
Failed to build qiskit
...
```
See the [release note](https://github.com/Qiskit/qiskit/releases/tag/0.7.2) of qiskit 0.7.2.
> During installation, failing building the qiskit wheel is expected. This is intended.

- `ChangedInMarshmallow3Warning` appears as follows. No problem. This warning will be removed in the upcoming version.
  - Reference: https://github.com/Qiskit/qiskit-terra/issues/1782
```
/.../lib/python3.6/site-packages/marshmallow/schema.py:364: ChangedInMarshmallow3Warning: strict=False is not recommended. In marshmallow 3.0, schemas will always be strict. See https://marshmallow.readthedocs.io/en/latest/upgrading.html#schemas-are-always-strict
  ChangedInMarshmallow3Warning
```