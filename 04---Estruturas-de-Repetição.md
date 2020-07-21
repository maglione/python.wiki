# Python 04 - Estruturas de Repetição
## Loop for
Estrutura do loop:
```python
for item in iteravel:
    pass
```

Exemplos de iteráveis:
* Strings: `nome = Daniel`
* Listas: `lista = [1, 2, 3, 4]`
* Range: `números = range(1,10)`

```python
nome = 'Daniel'
lista = [1, 2, 3, 4, 5]
numeros = range(1, 10)

# Iterando em uma string
for letra in nome:
    print(letra)

# Iterando em uma lista
for numero in lista:
    print(numero)

# Iterando em um range
for numero in range(1, 10):
    print(numero)

# Iterando em um enumerate
# ((0, 'D'), (1, 'a'), (2, 'n'), (3, 'i'), (4, 'e'), (5, 'l'))
for indice, letra in enumerate(nome):
    print(f'Índice {indice} = {letra}')

# Caso queira "descartar" o índice pode usar o underline
# Imprimindo sem pular linha
for _, letra in enumerate(nome):
    print(letra, end='')

# Imprimindo Emojis :-)
for num in range(1, 11):
    print('\U0001F60D' * num)

```

## Ranges
São funções que geram sequencias numéricas com possibilidades de customização.

```python
nome = 'Daniel'
lista = [1, 2, 3, 4, 5]
numeros = range(1, 10)

# Iterando em uma string
for letra in nome:
    print(letra)

# Iterando em uma lista
for numero in lista:
    print(numero)

# Iterando em um range
for numero in range(1, 10):
    print(numero)

# Iterando em um enumerate
# ((0, 'D'), (1, 'a'), (2, 'n'), (3, 'i'), (4, 'e'), (5, 'l'))
for indice, letra in enumerate(nome):
    print(f'Índice {indice} = {letra}')

# Caso queira "descartar" o índice pode usar o underline
# Imprimindo sem pular linha
for _, letra in enumerate(nome):
    print(letra, end='')

# Imprimindo Emojis :-)
for num in range(1, 11):
    print('\U0001F60D' * num)

# Primeira forma: range(valor_de_parada)
# Gera uma lista iniciando em 0 e indo até o valor imediatamente
# anterior ao valor de parada.
for num in range(11):
    print(num)

# Segunda forma: range(valor_inicial, valor_de_parada)
# Gera uma lista a partir do valor inicial
for num in range(2, 11):
    print(num)

# Terceira forma: range(valor_inicial, valor_de_parada, passo)
# Gera uma lista incrementando a sequencia com o valor do passo
for num in range(0, 21, 2):
    print(num)

# Quarta forma: range(valor_inicial, valor_parada, -passo)
# Faz de forma inversa, para isso passo tem que ser negativo
for num in range(10, 0, -1):
    print(num)

```

## Loop while
Estrutura do loop:
```python
while expressão_booleana
    pass
```

O bloco do while será repetido enquanto a expressão booleana for verdadeira. Expressão booleana é uma expressão cujo resultado seja True (verdadeiro) ou False (falso). É muito importante atentar para criar a condição de parada, evitando loops infinitos.

```python
numero = 1
while numero < 10:
    print(numero)
    numero += 1

resposta = ''
while resposta != 'sim':
    resposta = input('Deseja parar o programa? ')

```

## Saindo de loops com break
O break é o comando para sair de um loop de maneira projetada.

```python
for numero in range(1, 11):
    if numero == 6:
        break
    else:
        print(numero)

while True:
    comando = input('Digite "sair" para sair: ')
    if comando == 'sair':
        break

```