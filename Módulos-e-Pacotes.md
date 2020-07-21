Módulos são arquivos Python com funções reutilizáveis pelos programas.
Existem duas formas de se utilizar um módulo ou função deste.
* Importando todo o módulo, nesse caso todas as funções, atributos, classes e propriedades que estiverem disponíveis no módulo ficarão disponíveis em memória para utilização - **não recomendado**.
`import random`
* Caso se saiba as funções necessárias, usar a forma abaixo que é mais eficiente - **recomendado**.
`from random import shuffle`

## Módulo Random
É um módulo integrado do Python, não é necessário instalar, apenas usar. Possui várias funções para geração de números pseudo-aleatórios.

```python
# random() -> Gera um número pseudo-aleatório entre 0 e 1
from random import random
print(random())

# uniform() -> Gera um número pseudo-aleatório entre os valores estabelecidos
from random import uniform
print(uniform(1,7)) # 7 nunca será incluído

# randint() -> Gera um número inteiro pseudo-aleatório entre os valores estabelecidos
from random import randint
print(randint(1,6)) # Emula um dado - 6 será incluído

# choice() -> Mostra um valor aleatório entre um iterável
from random import choice
jogadas = ['pedra', 'papel', 'tesoura']
print(choice(jogadas))

# shuffle() -> Embaralha dados de um iterável
from random import shuffle
lista = list(range(0, 10))
print(lista)
shuffle(lista)
print(lista)

```

## Módulos Built-in
São módulos integrados que já vem instalados com o Python.

[Python Module Index — Python 3.7.8rc1 documentation](https://docs.python.org/3.7/py-modindex.html)

```python
# Utilizando alias (apelidos) para módulos
import random as rdm
print(rdm.random())

# Importar todas as funções de um módulo
from random import *
print(random())

# Utilizando alias (apelidos) para funções
from random import randint as ri, random as rdm
print(ri(1, 5))
print(rdm())

# Pode-se utilizar uma tupla para colocar múltiplos imports e melhorar a legibilidade
from random import (
    random,
    randint,
    shuffle,
    choice,
    uniform
)
print(random())
print(randint(1,7))

```

## Módulos customizados
Módulos Python são arquivos Python, portanto todos os arquivos criados são módulos Python prontos para serem utilizados.

```python
from funcoes import (
    diz_oi,
    somar,
    joga_moeda,
    nome_completo
)

print(diz_oi())
print(somar(8, 8))
print(joga_moeda())
print(nome_completo('Ana Clara', 'Maglione'))

```

## Instalando e utilizando módulos externos
Utilizamos o gerenciador de pacotes Python chamado pip - Python Installer Packages. Lista de pacotes disponíveis em https://pypi.org.

`pip install colorama python-pdf`

```python
import pydf
from colorama import (
    Fore,
    Back,
    Style
)

print(Fore.RED + 'Daniel Maglione')
print(Fore.BLUE + 'Daniel Maglione')
print(Back.BLUE + Fore.WHITE + 'Daniel Maglione')
print(Back.RESET + Fore.RESET)

pdf = pydf.generate_pdf(
    '<h1>Daniel Maglione</h1><p>Esse é um teste de geração de PDF')

with open('teste.pdf', 'wb') as f:
    f.write(pdf)

```

## Pacotes
Pacote é um diretório contendo uma coleção de módulos.
Nas versões 2.x do Python era necessário um arquivo chamado __init__.py.
Nas versões 3.x não é mais obrigatório o arquivo, mas ainda é utilizado para manter compatibilidade.

```python
from PACOTE import MODULO1, MODULO2
from PACOTE.SUBPACOTE import MODULO3

MODULO1.funcao()
MODULO2.funcao()
MODULO3.funcao()
``` 

## Dunder Main e Dunder Name
Dunder = double under

São utilizados para criar funções, atributos, propriedades utilizando double under para não gerar conflito com os nomes desses elementos na programação. Se executarmos um módulo Python diretamente na linha de comando, internamente será atribuído à variável `___name___` o valor `___main___` indicando que este módulo é o módulo de execução principal.

```python
def soma(num1, num2):
    return num1 + num2

# Só executará se o programa for chamado diretamente, não se for importado.
if __name__ == '__main__':
    print(soma(3, 4)
```