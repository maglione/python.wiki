## List Comprehension
Utilizando List Comprehension podemos gerar novas listas com dados processados a partir de outro iterável.

```python
numeros = [1, 2, 3, 4, 5, 6]

# Exemplo simples
res = [numero * 10 for numero in numeros]
print(res)

# Usando uma função
def quadrado(numero):
    return numero ** 2
res = [quadrado(numero) for numero in numeros]
print(res)

# Comparação de list compreehension com loop
numeros_dobrados = []
for numero in numeros:
    numeros_dobrados.append(numero *2)
print(numeros_dobrados)
print([numero * 2 for numero in numeros])

# Exemplo com string
nome = 'Daniel Maglione'
print([letra.upper() for letra in nome])

# Exemplo com range
print([numero * 3 for numero in range(21)])

# Exemplo usando CAST de número para string
print(['R$ ' + str(numero) + ',00' for numero in [10, 100, 200, 2000]])

# Usando condicional para encontrar os números pares
print([numero for numero in numeros if numero % 2 == 0])

# Refatorando para usar not, pois 0 em Python é False
print([numero for numero in numeros if not numero % 2])

# Condicional no início
print([numero * 2 if not numero % 2 else numero / 2 for numero in numeros])

```

## Listas Aninhadas (Nested Lists)
Algumas Linguagens de programação (C/Java/PHP) possuem uma estrutura de dados chamadas de arrays:
* Unidimensionais (Arrays / Vetores) equivalentes às listas do Python
* Multidimensionais (Matrizes)

```python
# Equivalente a uma matriz 3x3
listas = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

# Para acessar os dados
print(listas[0][1])

# Iterando com loops em uma lista aninhada
for lista in listas:
    for elemento in lista:
        print(elemento)

# List Comprehension
[[print(elemento) for elemento in lista] for lista in listas]

# Gerando um tabuleiro / matriz 3x3
tabuleiro = [[numero for numero in range(1, 4)] for valor in range(1,4)]
print(tabuleiro)

# Gerando jogadas para o jogo da velha
velha = [['X' if numero % 2 == 0 else 'O' for numero in range(1, 4)] for valor in range(1,4)]
print(velha)

```

## Dictionary Comprehension
```python
# Dict comprehension a partir de um dicionário
dicionario = {'a': 1, 'b': 2, 'c': 3, 'd': 4}
quadrado = {chave: valor ** 2 for chave, valor in dicionario.items()}
print(quadrado)

# Dict comprehension a partir de uma tupla. Chave será o número e valor será o quadrado do número
numeros = tuple(range(1,21))
quadrado = {valor: valor ** 2 for valor in numeros}
print(quadrado)

# Uma lógica de geração um pouco mais sofisticada, gerando dicionário a partir de uma string e uma tupla
chaves = 'abcde'
valores = (1, 2, 3, 4, 5)
mistura = {chaves[i]: valores[i] for i in range(0, len(chaves))}
print(mistura)

numeros = [1, 2, 3, 4, 5, 6]
res = {num: ('par' if num  %2 == 0 else 'impar') for num in numeros}
print(res)

```

## Set Comprehension
```python
# Sintaxe é igual a list comprehension, exceto pelas chaves {}
numeros = {num * 3 for num in range(1, 7)}
print(numeros)

# Transformando o exemplo acima em um dicionário
numeros = {num: num * 3 for num in range(1, 7)}
print(numeros)

# Exemplo com strings, lembrando que em sets não temos ordenação nem repetição de valores
letras = {letra for letra in 'Daniel Maglione'}
print(letras)

```

## Desafio edabit

Recuperar as vogais “censuradas” que foram trocadas na frase original por asteriscos, a partir de uma string de vogais passada no segundo parâmetro da função uncensor.

```python
def uncensor(censored: str, vowels: str) -> str:
    vowels_list = list(vowels)
    return "".join([vowels_list.pop(0) if letter ==
                    '*' else letter for letter in censored])


print(uncensor("Wh*r* d*d my v*w*ls g*?", "eeioeo"))
print(uncensor("abcd", ""))
print(uncensor("*PP*RC*S*", "UEAE"))

```