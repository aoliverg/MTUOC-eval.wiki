# Prerequisites

MTUOC-eval is developed in Python 3 and it's distributed as Python code and as Windows executable. To run the Python version you need to have a Python 3 interpreter in your system. If you use Linux or Mac, you probably have the interpreted installed. The interpreter can be freely downloaded from [https://www.python.org/downloads/](https://www.python.org/downloads/). Install a version 3 suitable for your operating system.If you use Windows you can directly use the Windows executable versions of the programs.

The Python version need the following prerequisites:

```
jieba
nltk
numpy
PyYAML
```

You can install the prerequisites with the following command:

```
pip install jieba nltk numpy PyYAML
```

or

```
sudo pip3 install jieba nltk numpy PyYAML
```

To calculate the TER metric, MTUOC-eval uses [tercom](https://github.com/jhclark/tercom) so you need to have the JRE (Java runtime environment) installed on your system.

