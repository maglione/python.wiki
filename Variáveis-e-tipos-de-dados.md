# Python - Variáveis e Tipos de Dados
## Tipo numérico
```python
x = 1000000
# Notação de milhares - Python 3.x
y = 1_000_000
print(type(y))
```

### Operadores
* + : soma
* - : subtração
* * : multiplicação
* / : divisão
* // : divisão inteira
* % : módulo
* ** : pontência
* += : incrementa
* -= : decrementa
* *= : x = x * y OU x *= y

## Tipo float (real, decimal)
```python
valor = 1.88
print(type(valor))
# Conversão para int através de cast (perde-se precisão)
valor_int = int(valor)
# Números complexos
complexo = 10+5j
print(type(complexo))
```

## Tipo booleano
```python
# True e False precisam ter as primeiras letras em maiúsculo
verdadeiro = True
falso = False
```

### Operadores
* not 
* or
* and

### Operadores bitwise
>> : bitwise left shift
<< : bitwise rightshift
& : bitwise and
^ : bitwise xor
| : bitwise or
~ : bitwise not

## Tipo String
Todos os strings são um array de caracteres.
```python
string1 = 'String'
string2 = "String"
string3 = '''String'''
string4 = """String"""

# Multiplas linhas
string_ml1 = 'Daniel\nMaglione'
string_ml2 = """Daniel
Maglione"""

# Tratando como array
nome = "Daniel Maglione"
print(nome[0:6]) # Slice de string
print(nome.split()[0]) # String quebrada em arrays - separador espaço
print(nome[::-1]) # Inversão da string - Comece do primeiro elemento, vá até o último elemento e inverta.

```

## Escopo de variáveis
Python é uma linguagem de tipagem dinâmica - não é necessário especificar o tipo da variável no momento da sua declaração, o tipo é inferido no momento da atribuição do valor.

1. Variáveis globais - são reconhecidas em todo o programa
2. Variáveis locais - são reconhecidas apenas no bloco onde foram declaradas

```python
# Para declarar variáveis em Python
# nome_da_variavel = valor_da_variavel
numero = 42 # Variavel global
print(numero)

if numero > 10:
    novo = numero + 10 # Essa variavel é local do bloco if
    print(novo)
    print(numero)

```

****

# Estruturas Lógicas e Condicionais
## if / elif / else
```python
# : representam o início do bloco, que deve estar identado preferencialmente com 4 espacos
if idade < 18:
    print('Menor de idade')
elif idade == 18:
    print('Tem 18 anos')
else:
    print('Maior de idade')


```

## and / or / not / is
```python
"""
Operador unário:
    - not
Operadores binários:
    - and, or, is
"""

ativo = True
logado = True

if not ativo:
    print('Você precisa ativar sua conta')
elif ativo and logado:
    print('Bem vindo usuário!')
else:
    print('Você precisa logar.')

```

## Ordem de avaliação de operadores

| Operadores               | Descrição                                  |
|--------------------------|--------------------------------------------|
| (), [], {}, ''           | tupla, lista, dicionário, string           |
| x.attr, x[], x[i:j], f() | atributo, índice, slide, chamada de função |
| +x, -x, ~x               | negação unária, inversão bitwise           |
| **                       | exponenciação                              |
| *, /, %                  | multiplicação, divisão, módulo             |
| +, -                     | adição, subtração                          |
| <<, >>                   | shift bitwise                              |
| &                        | and (bitwise)                              |
| ^                        | xor (bitwise)                              |
| \|                       | or (bitwise)                               |
| <, <=, >=, >, ==, !=     | operadores de comparação                   |
| is, is not, in, not in   | operadores de comparação (continuação)     |
| not                      | not (booleano)                             |
| and                      | and (booleano)                             |
| or                       | or (booleano)                              |
| lambda                   | expressão lambda                           |

#tecnologia/cursos/python