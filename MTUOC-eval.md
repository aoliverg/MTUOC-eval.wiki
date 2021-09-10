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

# Running MTUOC-eval

MTUOC-eval is distributed in two versions:

* Command line version (MTUOC-eval.py and MTUOC-eval.exe)
* Graphical user interface version (MTUOC-eval-GUI.py and MTUOC-eval-GUI.exe)

## Configuration of MTUOC-eval

Several parameters of the tool can be configured editing the config.yaml file. This file can be edited in any text editor. The default parameters can be useful in most situations, so it's not compulsory to configure the tool. The config.yaml file contains the following information:

```
#For terminal and GUI versions:
Measure:
  bleu: True
  nist: True
  wer: True
  ed: True
  ter: True
#one of True, False
Round:
  rbleu: 4
  rnist: 3
  rwer: 4
  red: 2
  rter: 4
#For GUI version:
Filepath:
  path_in: .
Tokenizers:
  list: ["MTUOC_tokenizer_arg", "MTUOC_tokenizer_ast", "MTUOC_tokenizer_cat", "MTUOC_tokenizer_deu", "MTUOC_tokenizer_eng", "MTUOC_tokenizer_fra", "MTUOC_tokenizer_gal", "MTUOC_tokenizer_gen", "MTUOC_tokenizer_ita", "MTUOC_tokenizer_por", "MTUOC_tokenizer_rus", "MTUOC_tokenizer_spa", "MTUOC_tokenizer_zho_jieba", "MTUOC_tokenizer_zho_pseudo"]
  default: MTUOC_tokenizer_gen
```

## Running the graphical user interface version

To start the GUI version double-click on the MTUOC-eval-GUI.py or MTUOC-eval-GUI.exe from the file browser. The programs can also be started from the terminal. Once started, the following user interface is shown:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-GUI.PNG)

We need to perform the following actions:

* Select the reference translations using the **Select References** button.
* Select the machine translated segments using the button **Select Hypothesis** button.
* Select the tokenizer for the target language using the **T.L. Tokenizer** list.
* Press the button **Calculate** to start the calculation of the metrics.

After the calculation (when the Calculate button is released), go to the 