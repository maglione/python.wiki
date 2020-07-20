# Python - Estruturas Lógicas e Condicionais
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