# Prerequisites

MTUOC-eval is developed in Python 3 and it's distributed as Python code and as Windows executable. To run the Python version you need to have a Python 3 interpreter in your system. If you use Linux or Mac, you probably have the interpreted installed. The interpreter can be freely downloaded from [https://www.python.org/downloads/](https://www.python.org/downloads/). Install a version 3 suitable for your operating system.If you use Windows you can directly use the Windows executable versions of the programs. The windows version can be downloaded from: [http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip](http://lpg.uoc.edu/MTUOC/MTUOC-eval-2.0-win.zip).

The Python version need the following prerequisites:

```
XlsxWriter
nltk
jieba
numpy
PyYAML
```

You can install the prerequisites with the following command:

```
pip install XlsxWriter nltk jieba numpy PyYAML
```

or

```
sudo pip3 XlsxWriter nltk jieba numpy PyYAML
```

You can also use de provided requirements.txt file:

```
sudo pip3 install -r requirements.txt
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

After the calculation (when the Calculate button is released), go to the tab **Results**:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-eval-GUI-3.PNG)

The results can be copied to the clipboard using the button **Copy to clipboard**.

## Running the command line version

To run and get the help of the command line version you should write in the terminal:

```
python3 MTUOC-eval.py -h
```

or (in Windows):

```
MTUOC-eval.exe -h
```

The help of the program is shown:

```
MTUOC script for automatic machine translation evaluation. Available measures: BLEU, NIST, WER

optional arguments:
  -h, --help            show this help message and exit
  --tokenizer TOKENIZER
                        The tokenizer to be used.
  --refs REFS           The file with the reference segments. Multiple references per segment can be used. They should
                        be separated by a tabulator
  --hyp HYP             The target language.
  --BLEU                Calculate BLEU.
  --NIST                Calculate NIST.
  --WER                 Calculate WER.
  --ED                  Calculate Edit Distant percent.
  --TER                 Calculate TER (using termcom).
```

If we don't indicate any measure, all of them will be calculated:

```
python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py
BLEU:      0.4181
NIST:      8.381
WER:       0.4393
%EdDist:   36.98
TER:       0.4134
```

If we want to get only BLEU and TER we can write:

```
python3 MTUOC-eval.py --refs eval.es --hyp eval.en-Marian.es --tokenizer MTUOC_tokenizer_spa.py --BLEU --WER
BLEU:      0.4181
WER:       0.4393
```

