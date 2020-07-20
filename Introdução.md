# Python - Introdução
## PEP - Python Enhancement Proposals
Easter egg - Zen of Python
```python
import this
```

### PEP8 = Style Guide for Python Code
* PascalCase para nomes de classes - EssaClasse;
* Nomes em minúsculo, separado por underline para funções ou variáveis;
* Utilize 4 espaços para identação;
* Linhas em branco:
	* Separar funções e definições de classe com duas linhas em branco;
	* Métodos dentro de uma classe devem ser separados com uma única linha em branco;
* Imports devem ser sempre feitos em linhas separadas;
* Imports devem ser colocados no topo do arquivo, logo depois de quaisquer comentários ou docstrings e antes de constantes ou variáveis globais;
* Não usar espaços desnecessários em expressões e instruções, não usar def soma ( S );
* Termine sempre uma instrução com uma nova linha.

```python
"""
Bloco de comentários
"""

# Comentário simples
import sys
import os
from types import (
    StringType,
    ListType
)

class Calculadora:
    pass

class CalculadoraCientifica:
    pass

def soma():
    pass

def soma_dois():
    pass

numero = 4

numero_impar = 3

# Finalizar com uma linha em branco

```

### VSCode - Enable linters
To enable linters other than the default PyLint, open the Command Palette (⇧⌘P) and select the **Python: Select Linter** command. This command adds “python.linting.<linter>Enabled”: true to your settings, where <linter> is the name of the chosen linter.

## Dir e Help
* dir -> apresenta todos os atributos/propriedades e funções/métodos disponíveis para determinado tipo de dado ou variável.
* help -> apresenta a documentação/como utilizar os atributos/propriedades e funções/métodos disponíveis para determinado tipo de dado ou variável.

```python
help("daniel maglione".maketrans)
dir("Daniel")
```

## Recebendo dados do usuário
```python
nome = input("Qual seu nome? ")

idade = input("Olá {0}. Qual sua idade? ".format(nome))

# Print versão 2.x+
print("%s tem %s anos" % (nome, idade))
# Print versão 3.x+
print("{0} tem {1} anos".format(nome, idade))
# Print versão 3.6+ - f-Strings
print(f'{nome} tem {idade} anos, nasceu em {2020 - int(idade)}')

```

#tecnologia/cursos/python