## Lambdas
Lambdas ou Expressões Lambdas são funções sem nome.

```python
# Exemplo simples de como definir e usar um lambda
calc = lambda num: 3 * num + 1
print(calc(15))

# Exemplo com múltiplos parametros
nome_completo = lambda nome, sobrenome: nome.strip().title() + ' ' + sobrenome.strip().title()
print(nome_completo('daniel  ', 'maglione'))

# Exemplo sem parâmetro de entrada
amar = lambda: 'Como não amar Python?'
print(amar())

# Ordenar autores por sobrenome
autores = [
    'Isaac Asimov',
    'Ray Bradbury',
    'Robert Heinlein',
    'Artur C. Clarke',
    'Frank Herbert',
    'Orson Scott Card',
    'Douglas Adams',
    'H. G. Wells',
    'Leigh Brackett'
]
print(autores)
autores.sort(key=lambda sobrenome: sobrenome.split(' ')[-1].casefold())
print(autores)

# Função Quadrática - f(x) = a * x ** 2 + b * x + c
def geradora_funcao_quadratica(a, b, c):
    """Retorna a função f(x) = a * x ** 2 + b * x + c

    Args:
        a ([int]): [Valor a]
        b ([int]): [Valor b]
        c ([int]): [Valor c]
    """
    return lambda x: a * x ** 2 + b * x + c
print(geradora_funcao_quadratica(2, 3, -5)(0))
print(geradora_funcao_quadratica(2, 3, -5)(1))
print(geradora_funcao_quadratica(2, 3, -5)(2))

```

## Map
Com map fazemos mapeamento de valores para função. **Importante:** após utilizar a função map() depois da primeira utilização do resultado ele vai zerar.

```python
import math

def area(r):
    """Calcula a área de um circulo com raio r

    Args:
        r (float): Raio do círculo
    """
    return math.pi * (r ** 2)

print(area(2.0))
print(area(5.3))

# Calculo de múltiplos raios
raios = [2, 5, 7.1, 0.3, 10, 44]

# Forma comum
areas = []
for r in raios:
    areas.append(area(r))
print(areas)

# Map é uma funçãp que recebe dois parâmetros: o primeiro é uma função, o segundo um iterável. Retorna um map object
areas2 = map(area, raios)
print(type(areas2))
print(list(areas2))

# Forma mais usual é usar map com lambda, em uma linha só
print(list(map(lambda r: math.pi * (r ** 2), raios)))

# Cidade, Temperatura(Celsius)
cidades = [
    ('Berlim', 29),
    ('Cairo', 36),
    ('Buenos Aires', 19),
    ('Los Angeles', 26),
    ('Tokio', 27),
    ('Nova York', 28),
    ('Londres', 12)]
# Necessário exibir as temperaturas em Farenheint
print(list(map(lambda dado: (dado[0], (9/5) * dado[1] + 32), cidades)))

```

## Filter
Filter serve para filtrar dados de uma determinada coleção.

```python
# Biblioteca para trabalhar com dados estatísticos
import statistics

# Dados coletados de algum sensor
dados = [1.3, 2.7, 0.8, 4.1, 4.3, -0.1]

# Calculando a média dos dados utilizando a função mean()
media = statistics.mean(dados)

# filter() recebe dois parâmetros, uma função e um iterável
print(list(filter(lambda valor: valor > media, dados)))

# Eliminar dados vazios
paises = ['', 'Argentina', '', 'Brasil', 'Chile', '', 'Colombia', '', '', 'Equador']
print(paises)
print(list(filter(None, paises)))

# Filtrar usuários inativos no Tweeter
usuarios = [
    {'username': 'daniel', 'tweets': ['Eu adoro bolos', 'Eu adoro pizzas']},
    {'username': 'carla', 'tweets': ['Eu amo meu gato']},
    {'username': 'jeff', 'tweets': []},
    {'username': 'bob123', 'tweets': []},
    {'username': 'doggo', 'tweets': ['Eu gosto de cachorros', 'Vou sair hoje']},
    {'username': 'gal', 'tweets': []},
]
print(list(filter(lambda usuario: len(usuario['tweets']) == 0, usuarios)))
print(list(filter(lambda usuario: not usuario['tweets'], usuarios)))

# Combinar filter() e map() - criar uma lista contendo 'Sua instrutora é {nome}'
# desde que o nome da instrutira tenha menos de 5 caracteres
nomes = ['Vanessa', 'Ana', 'Maria', 'Paty']
print(list(map(lambda nome: f'Sua instrutora é {nome}', 
               filter(lambda nome: len(nome) < 5, nomes))))

```

## Reduce
Imagine que você tem uma coleção de dados:
`dados = [a1, a2, a3, ..., aN]`

E você tem uma função que recebe dois parâmetros: 
`def funcao(x, y): return x * y`

A função reduce() funciona da seguinte forma:
```python
res1 = f(a1, a2) # Aplica a função nos dois primeiros elementos da coleção e guarda o resultado 
res2 = f(res1, a3) # Aplica a função passando o resultado do passo1 mais o terceiro elemento e guarda o resultado
res3 = f(res2, a4) # Aplica a função passando o resultado do passo2 mais o quarto elemento e guarda o resultado
# Isso é repetido até o final
```

Ou seja, em cada passo ela aplica a função passando como primeiro argumento o resultado da aplicação anterior. No final, reduce() irá retornar o resultado final. Alternativamente poderíamos pensar na função reduce() como:
```python
funcao(funcao(funcao(funcao(a1, a2), a3), a4, ...), aN)
```

> Observação: Utilize a função reduce() se você realmente precisa dela. Em todo caso, 99% das vezes um loop for é mais legível.  

```python
# A partir do Python 3+ a função reduce() não é mais uma função integrada
# Temos que importar do módulo functools
from functools import reduce

# Multiplicar todos os números de uma lista
dados = list(range(1,20))

# reduce() exige obrigatóriamente uma função com dois parâmetros
print(reduce(lambda num1, num2: num1 * num2, dados))

# Equivalente em loop
res = 1
for num in dados:
    res = res * num
print(res)

```

## Any e All
* All -> função booleana que retorna True se TODOS os elementos do iterável são verdadeiros ou se o iterável está;
* Any -> função booleana que retorna True se QUALQUER elemento do iterável for verdadeiro. Se o iterável estiver vazio retorna False.

```python
# Retorna False pois o 0 é False
print(all([0, 1, 2, 3, 4]))

# Retorna True
print(all([1, 2, 3, 4]))

# Retorna True pois a lista está vazia
print(all([]))

# Usando list comprehension - todos os nomes começam com "C"?
nomes = ['Carlos', 'Camila', 'Carla', 'Cristiane']
print(all([nome[0] == 'C' for nome in nomes]))

# Retorna True
print(any([0, 1, 2, 3, 4]))

# Retorna False
print(any([0, '', False, []]))

# Usando list comprehension - algum dos nomes começa com "C"?
nomes = ['Daniel', 'Ana Clara', 'Cristiane']
print(any([nome[0] == 'C' for nome in nomes]))

```

## Generators
Generators são muito mais performáticos do que comprehensions. Ele retorna um objeto generator que após a primeira leitura é apagado.

```python
import sys

# Generator - A sintaxe é muito parecida com list comprehension
nomes = ['Daniel', 'Ana Clara', 'Cristiane']
res = (nome[0] == 'C' for nome in nomes)
print(type(res))

# Iterando em um generator
gen = (x * 10 for x in range(1000))
for num in gen:
    print(num)

# Lista de números com List Comprehension
list_comp = sys.getsizeof([x * 10 for x in range(1000)])

# Lista de números com Set Comprehension
set_comp = sys.getsizeof({x * 10 for x in range(1000)})

# Lista de números com Dictionary Comprehension
dic_comp = sys.getsizeof({x: x * 10 for x in range(1000)})

# Lista de números com Generator
gen = sys.getsizeof(x * 10 for x in range(1000))

print(f'Uso de memória: List: {list_comp}, Set: {set_comp}, Dict: {dic_comp}, Generator: {gen}')

```

## Sorted
Apesar do nome, não confundir com a função sort() que só funciona em listas. Podemos usar sorted() para ordenar qualquer iterável, o retorno é em formato de lista.

```python
# Ao contrário do sort(), sorted mantém a lista original
lista = [4, 8, 2, 3, 9]
print(sorted(lista))

# Também funciona para tupla
lista = (4, 8, 2, 3, 9)
print(sorted(lista))

# Até para string
nome = 'Daniel Maglione'
print(sorted(nome))

# Reverso
lista = {4, 8, 2, 3, 9}
print(sorted(lista, reverse=True))

# Exemplo mais complexo
usuarios = [
    {'username': 'daniel', 'tweets': ['Eu adoro bolos', 'Eu adoro pizzas']},
    {'username': 'carla', 'tweets': ['Eu amo meu gato']},
    {'username': 'jeff', 'tweets': []},
    {'username': 'bob123', 'tweets': []},
    {'username': 'doggo', 'tweets': ['Eu gosto de cachorros', 'Vou sair hoje']},
    {'username': 'gal', 'tweets': []},
]
print(sorted(usuarios, key=lambda usuario: usuario['username'], reverse=True))

# Mais um exemplo
musicas = [
    {"titulo": "Thunderstruck", "tocou": 3},
    {"titulo": "Dead Skin Mask", "tocou": 2},
    {"titulo": "Back in Black", "tocou": 4},
    {"titulo": "Too old to rock", "tocou": 32}
]
# Ordena da menos tocada para a mais tocada
print(sorted(musicas, key=lambda musica: musica['tocou']))
# Ordena da mais tocada para a menos tocada
print(sorted(musicas, key=lambda musica: musica['tocou'], reverse=True))

```

## Min e Max
max() -> retorna o maior valor em um iterável ou o maior de dois ou mais elementos.
min()  -> retorna o menor valor em um iterável ou o maior de dois ou mais elementos.

```python
# Passando lista
lista = [1, 8, 4, 99, 34, 129]
print(max(lista))

# Passando dicionário
dicionario = {'a': 1, 'b': 8, 'c': 4, 'd': 99, 'e': 34, 'f': 129}
print(max(dicionario.values()))

# Passando N variáveis ou constantes
val1 = 42
val2 = 23
print(max(val1, val2, 99))

# Passando caracteres
print(max('a', 'b'))

# Pode-se usar lambda para por exemplo retornar o nome mais extenso
nomes = ['Ana', 'Daniel', 'Jefferson', 'Augusto']
print(max(nomes, key=lambda nome: len(nome)))
print(min(nomes, key=lambda nome: len(nome)))

# Música mais tocada
musicas = [
    {"titulo": "Thunderstruck", "tocou": 3},
    {"titulo": "Dead Skin Mask", "tocou": 2},
    {"titulo": "Back in Black", "tocou": 4},
    {"titulo": "Too old to rock", "tocou": 32}
]
print(max(musicas, key=lambda musica: musica['tocou'])['titulo'])

# Desafio, sem usar max(), min() e lambda()
tocou = 0
titulo = ''
for musica in musicas:
    if musica['tocou'] > tocou:
        tocou = musica['tocou']
        titulo = musica['titulo']
print(titulo)

```

## Reversed
Reverte o iterável. Equivalente a função reverse() das listas, mas funciona com qualquer iterável.

```python
lista = list(range(1,10))

# Retorna um list_reverseiterator. Dados são destruídos após a leitura
res = reversed(lista)
print(type(res))
print(tuple(res))

# É possível Iterar sobre o reversed
for letra in reversed('Daniel Maglione'):
    print(letra, end='')

```

## Len, Abs, Sum e Round
len() -> retorna o número de itens de um iterável
abs() -> retorna o valor absoluto de um número, sem sinal
sum() -> retorna a soma dos valores de um iterável, pode receber um valor inicial (default = 0)
round() -> retorna um número arredondado para N dígitos de precisão após a casa decimal. Se a precisão não for informada retorna o inteiro mais próximo da entrada.

```python
import math

# Len
print(len('Daniel Maglione'))
print('Daniel Maglione'.__len__())

# Abs
print(abs(-4.5))

# Sum
print(sum(range(1, 10)))

# Retornará apenas o inteiro
print(round(math.pi))

# Retornará números reais com a precisão informada
print(round(math.pi, 2))
print(round(math.pi, 5))
print(round(math.pi, 10))

```

## Zip
Cria um iterável do tipo Zip Object que agrega elemento de cada um dos iteráveis passados como entrada em pares.

```python
lista1 = [1, 2, 3]
lista2 = [4, 5, 6]

zip1 = zip(lista1, lista2, 'abc')
print(type(zip1))
print(list(zip1))

zip1 = zip(lista1, lista2)
print(dict(zip1))

# Exemplo mais complexo - Prova de nota mais alta de cada aluno
alunos = ['daniel', 'ana', 'aline']
prova1 = [80, 91, 78]
prova2 = [98, 89, 53]
print(list(zip(alunos, prova1, prova2)))
final = {dado[0]: max(dado[1], dado[2]) for dado in zip(alunos, prova1, prova2)}
print(final)
final2 = dict(zip(alunos, map(lambda nota: max(nota), zip(prova1, prova2))))
print(final2)

```