## Listas
Listas em Python funcionam como vetores/matrizes (arrays) em outras linguagens, com a diferença de serem DINÂMICOS e também podemos colocar QUALQUER tipo de dados. São representadas por colchetes []. São mutáveis, podem mudar constantemente.

```python
lista1 = [1, 99, 4, 27, 15, 22, 3, 1, 44, 42, 27]

lista2 = ['D', 'a', 'n', 'i', 'e', 'l', ' ', 'M', 'a', 'g', 'l', 'i', 'o', 'n', 'e']

lista3 = []

lista4 = list(range(11))

lista5 = list('Daniel Maglione')

# Pegar elementos por índice
print(lista1[1])
print(lista1[-2])

# Checar se determinado valor está na lista
if 8 in lista4:
    print('Encontrei o número 8')
else:
    print('Não encontrei o número 8')

if 'e' in lista5:
    print('Encontrei a letra e')

# Ordenar uma lista
lista1.sort()
print(lista1)

# Contar o número de ocorrências de um valor em uma lista
print(lista1.count(1))
print(lista5.count('e'))

# Adicionar elementos em listas - função append - 1 elemento por vez (elemento pode ser outra lista)
lista1.append(42)
lista1.append([1, 2, 3])
print(lista1)
if [1, 2, 3] in lista1:
    print('Encontrei a lista')

# Adicionar vários elementos em listas - função extend
lista1.extend([123, 44, 67])
print(lista1)

# Adicionar elemento na lista informando a posição do elemento
lista1.insert(2, 'Valor')
print(lista1)

# Juntar duas listas
lista6 = lista1 + lista2
print(lista6)

# Inverter a lista
lista6.reverse()
print(lista6)
print(lista6[::-1]) # Usando slice

# Copiar uma lista
lista6 = lista2.copy()
print(lista6)

# Tamanho da lista
print(len(lista6))

# Remover o último elemento - retorna o elemento removido
print(lista6.pop())
print(lista6)

# Remover um elemento pelo índice - se índice não existir haverá um IndexError
lista6.pop(6)
print(lista6)

# Limpar a lista
lista6.clear()
print(lista6)

# Repetir uma lista usando operador de multiplicação
lista6 = lista2 * 3
print(lista6)

# Converter uma string para lista
curso = 'Programacão em Python: Essencial'
curso = curso.split()
print(curso)
teste = 'ElementoA,ElementoB,ElementoC'
teste = teste.split(',')
print(teste)

# Converter lista em string
teste = ';'.join(teste)
print(teste)

# Iterando sobre listas - for
for elemento in lista2:
    print(elemento)

# Iterando sobre listas - while
cores = ['vermelho', 'verde', 'azul', 'preto', 'branco', 'azul']
indice = 0
while indice < len(cores):
    print(f"Cor: {cores[indice]}")
    indice = indice + 1

# Alimentar uma lista com while
carrinho = []
produto = ''
while produto != 'sair':
    produto = input('Adicione um produto ou digite "sair" para sair: ')
    if produto != 'sair':
        carrinho.append(produto)
print(carrinho)

# Enumerar a lista
print(list(enumerate(cores)))

# Encontrar o índice a partir do valor - retornará o primeiro elemento encontrado no caso de múltiplos
azul = cores.index('azul')
print(f'cores[{azul}] = {cores[azul]}')
# Encontrar a partir de um certo ponto da lista
azul2 = cores.index('azul', azul + 1)
print(f'cores[{azul2}] = {cores[azul2]}')

# Operações com slice - começa em 1 até o final
print(cores[1:])
# Operações com slice - começa no primeiro elemento até índice 2 (não inclui o 2)
print(cores[:2])
# Operações com slice - intervalo entre índice 1 e 4
print(cores[1:4])
# Pode ser negativo, pensando na roda o elemento -4 é 2=>azul
print(cores[0:-1])
# Especificando o passo, de 2 em 2 elementos
print(cores[::2])
# Especificando o passo, pode ser negativo
print(cores[::-1])

# Invertendo valores (forma melhor é o reverse)
nomes = ['Daniel', 'Maglione']
nomes[0], nomes[1] = nomes[1], nomes[0]
print(nomes)

# Fazendo somas, valor máximo, mínimo e tamanho
lista = [1, 2, 3, 4, 5, 6]
print(lista)
print(sum(lista))
print(max(lista))
print(min(lista))
print(len(lista))

# Convertendo em tupla
tupla = tuple(lista)
print(tupla)

# Desempacotando a lista - tem que ser número exato de elementos, caso contrário ValueError
lista = [1, 2, 3]
num1, num2, num3 = lista
print(f'num1 = {num1} | num2 = {num2} | num3 = {num3}')

# Copiando uma lista para outra (Shallow Copy e Deep Copy)
lista = [1, 2, 3]
print(lista)
nova = lista.copy() # Deep copy, nesse caso alteração na lista nova não altera a lista original
nova = lista # Shallow Copy, é como se fosse um ponteiro, alteração na nova lista altera a lista original
print(nova)
nova.append(4)
print(lista)
print(nova)

```

## Tuplas
Tuplas são bastante parecidas com listas. As diferenças básicas são:

1. Tuplas são representadas por parênteses ()  
2. As tuplas são imutáveis. Isso significa que ao criar uma tupla ela não muda. Toda operação em uma dupla gera uma nova tupla. 
3. You can’t add elements to a tuple. Tuples have no append or extend method.
4. You can’t remove elements from a tuple. Tuples have no remove or pop method.
5. You can find elements in a tuple, since this doesn’t change the tuple.
6. You can also use the in operator to check if an element exists in the tuple.

**Dicas:**
* Devemos utilizar duplas sempre que não precisarmos modificar os dados contidos em uma coleção;
* **Tuples are faster than lists.** If you’re defining a constant set of values and all you’re ever going to do with it is iterate through it, use a tuple instead of a list.
* It makes your code safer if you “write-protect” data that does not need to be changed. Using a tuple instead of a list is like having an implied assert statement that this data is constant, and that special thought (and a specific function) is required to override that.
* Some tuples can be used as dictionary keys (specifically, tuples that contain immutable values like strings, numbers, and other tuples). Lists can never be used as dictionary keys, because lists are not immutable.

**Cuidados:**
1. Tuplas são representadas por parênteses mas podem ser criadas sem explicitar o parênteses;
```python
tupla1 = (1, 2, 3)
tupla2 = 1, 2, 3
```
2. Tuplas com 1 elemento, exige a vírgula. A vírgula define uma tupla.
```python
tupla3 = (4)  # Isso não é uma tupla
tupla4 = (4,) # Isso é uma tupla
tupla5 = 5,   # Isso também é uma tupla
```

```python
# Acesso a elementos é igual em listas
tupla = ('Daniel', 'Maglione')
print(tupla[0])

# Desempacotamento de tuplas
nome, sobrenome = tupla
print(tupla)
print(nome)
print(sobrenome)

# Sum, max, min e len funcionam normalmente
tupla2 = (1, 2, 3, 4, 5, 6)
print(sum(tupla2))
print(min(tupla2))
print(max(tupla2))
print(len(tupla2))

# Concatenação de tuplas
tupla3 = tupla + tupla2
print(tupla3)

# Converter lista em tupla
lista = ['Teste', 'Conversao']
tupla4 = tuple(lista)
print(tupla4)

# Verificar se elemento está na tupla
print(3 in tupla2)

# Iterando sobre uma tupla
for n in tupla2:
    print(n)
for indice, valor in enumerate(tupla2):
    print(f'Indice[{indice}] => {valor}')

# Contagem de elementos em tupla    
tupla5 = tuple('Daniel Maglione')
print(tupla5.count('a'))

# Buscar o índice de um elemento
print(tupla.index('Maglione'))

# Slicing também segue a regra das listas
# tupla[inicio:fim:passo]
print(tupla5[4:8])

```

## Dicionários
Em algumas linguagens de programação os dicionários Python são conhecidos como mapas ou hashes. São coleções do tipo chave/valor. Dicionários são representados por chaves {}. Tanto chave quanto valor podem ter qualquer tipo. As chaves precisam ser únicas.

```python
# Forma mais comum para criar um dicionário
paises = {
    'br': 'Brasil',
    'us': 'Estados Unidos',
    'py': 'Paraguai'
}
print(paises)
print(type(paises))

# Outra forma de criar, menos comum
paises = dict(
    br = 'Brasil',
    us = 'Estados Unidos',
    py = 'Paraguai'
)
print(paises)
print(type(paises))

# Acesso via chave - também utilizar colchetes.
# Se a chave não existir retornará um KeyError
print(paises['br'])

# Acesso via get - forma recomendada
# Caso não existir retornará None, que é um "tipo sem tipo"
print(paises.get('br'))
print(paises.get('ru'))

# None pode ser utilizado para criar uma variavel sem Tipo até que seu tipo seja definido posteriormente
numeros = None
print(type(numeros))

# Usar get permite esse tipo de construção sem precisar tratar erro
# Tipo None é considerado como False
pais = paises.get('br')
if pais:
    print(f'Encontrei o país {pais}')
else:
    print('Não encontrei o país')

# Definindo um valor padrão para o get
pais = paises.get('br', 'Não encontrado')
print(pais)

# Procurando por chaves em um dicionário
print('br' in paises)
print('ru' in paises)
print('Brasil' in paises) # Não encontrará pois não é chave

# Dicionários podem ter qualquer tipo de dados, mesmo na chave.
# No exemplo abaixo a chave é uma tupla, que é uma boa chave pois é imutável
localidades = {
    (35.6895, 39.6917): 'Escritório em Tókio',
    (40.7128, 74.0060): 'Escritório em Nova York',
    (37.7749, 122.4194): 'Escritório em São Paulo'
}
print(localidades)
print(type(localidades))

# Adicionar elementos em um dicionário
receita = {
    'jan': 100,
    'fev': 120,
    'mar': 300
}
print(receita)
print(type(receita))
receita['abr'] = 350
print(receita)
novo_dado = {'mai': 500}
receita.update(novo_dado)
print(receita)
receita['mai'] = 550
print(receita)

# Remover dados de um dicionário
elemento = receita.pop('mar')
print(elemento)
print(receita)
del receita['fev']
print(receita)

# Criando através do fromkeys. Um iterável + valor de todas as chaves
usuario = {}.fromkeys(['nome', 'pontos', 'email', 'profile'], None)
print(usuario)
outro = {}.fromkeys(range(1, 11), None)
print(outro)

# Iterar sobre dicionários
for chave in receita:
    print(f'Chave: {chave} => {receita[chave]}')

# Obter as chaves
print(receita.keys())
print(receita.values())

# Maneira recomendada de iterar sobre dicionários
for chave in receita.keys():
    print(f'Chave: {chave} => {receita[chave]}')

# Soma, mínimo, máximo e quantidade
print(sum(receita.values()))
print(min(receita.values()))
print(max(receita.values()))
print(len(receita.values()))

```

## Conjuntos - Sets
Conjuntos em qualquer linguagem de programação estamos fazendo referência a Teoria dos Conjuntos da matemática. Os conjuntos em Python são chamados Sets. Da mesma forma que na matemática, conjuntos não possuem valores duplicados, não são ordenados e não são indexados (acessíveis via índice). São bons para se utilizar quando precisamos armazenar elementos mas não nos importamos com a ordenação deles. Também são referenciados por chaves {}, a diferença é que não terão chaves.

```python
# Definindo um conjunto - as repetições não serão adicionadas
s = set({1, 2, 3, 4, 5, 5, 6, 7, 2, 3})
print(s)
print(type(s))

# Forma mais comum de definir um conjunto
s = {1, 2, 3, 4, 5, 5, 6, 7, 2, 3}
print(s)
print(type(s))

# Conversão de string para set
s = set('Daniel Maglione')
print(s)
print(type(s))

if 'a' in s:
    print('Existe o valor "a" no set')

# Tipos mistos são aceitos
s = { 'a', 1, 'Daniel', False, None}
print(s)

# Caso de uso, "desduplicar" uma lista
cidades = ['Belo Horizonte', 'São Paulo', 'Campo Grande', 'Cuiabá', 'São Paulo', 'Campo Grande', 'Cuiabá']
print(cidades)
print(set(cidades))
print(len(set(cidades)))

# Adicionar elemento - duplicidade não gera erro, apenas é ignorada
s.add('Daniel')
s.add('Maglione')
print(s)

# Remover elemento, se elemento não existir retornará um KeyError
s.remove('Daniel')
print(s)

# Remover elemento - discard não retorna erro caso o elemento não exista
s.discard('Maglione')
s.discard(22)
print(s)

# Cópia - Deep Copy
novo = s.copy()
novo.add('Teste')
print(s)
print(novo)

# Cópia - Shallow Copy - altera o original
novo = s
novo.add('Teste')
print(s)
print(novo)

# Métodos matemáticos de teoria dos conjuntos
estudantes_python = {
    'Marcos',
    'Patricia',
    'Ellen',
    'Pedro',
    'Julia',
    'Guilherme'
}
estudantes_java = {
    'Fernando',
    'Gustavo',
    'Julia',
    'Ana',
    'Patricia'
}
print(estudantes_python)
print(estudantes_java)

# Estudantes unicos nos dois conjuntos
unicos1 = estudantes_python.union(estudantes_java)
print(unicos1)
unicos2 = estudantes_python | estudantes_java
print(unicos2)

# Estudantes que estão em ambos os cursos - Intersection
ambos1 = estudantes_python.intersection(estudantes_java)
print(ambos1)
ambos2 = estudantes_python & estudantes_java
print(ambos2)

# Estudantes que estão apenas no curso de Python
only_python = estudantes_python.difference(estudantes_java)
print(only_python)
only_java = estudantes_java.difference(estudantes_python)
print(only_java)

# Soma, valor máximo, mínimo, tamanho
s = {1, 2, 3, 4, 5, 6}
print(sum(s))
print(max(s))
print(min(s))
print(len(s))

```

## Módulo Collections - Counter
Collections -> High-performance Container Datatypes

Módulo Counter é um contador, recebe um iterável e cria um objeto do tipo Collections Counter que é parecido com um dicionário, contendo como chave o elemento da lista passada como parâmetro e como valor a quantidade de ocorrências desse elemento.

```python
from collections import Counter

# Podemos usar qualquer iterável, nesse caso é uma lista
lista = [1, 1, 1, 2, 2, 2, 3, 3, 3, 3, 4, 4, 4, 1, 2, 3, 1, 1, 5, 33, 66, 34, 54, 45, 45]

# Utilizando o Counter
res = Counter(lista)
print(type(res))
print(res)

# Teste com string
res = Counter('Daniel Maglione')
print(type(res))
print(res)

# Procurando palavras que mais aparecem em um texto
texto = """
Tóquio, oficialmente Metrópole de Tóquio, é a capital do país e de uma das 47 
prefeituras do Japão. Situa-se em Honshu, a maior ilha do arquipélago. Em 2015, 
Tóquio possuía mais de 13.4 milhões de habitantes, cerca de 11% da população do 
país, e a Região Metropolitana de Tóquio possui mais de 37 milhões de habitantes, 
o que torna a aglomeração de Tóquio, independentemente de como se define, como a 
área urbana mais populosa do mundo. Um de seus monumentos mais famosos é a Torre 
de Tóquio. Foi fundada em 1457, com o nome de Edo ou Yedo. Tornou-se a capital do 
Império em 1868 com a atual designação. Sofreu grande destruição duas vezes; uma 
em 1923, quando foi atingida por um terremoto; e outra em 1944 e 1945, quando 
bombardeios americanos destruíram grande parte da cidade, sendo que no total foi 
destruída 51% de sua área e mortas mais de 80 mil pessoas.
"""
palavras = texto.casefold().split()
res=Counter(palavras)
print(res)
print(res.most_common(10))

```

## Módulo Collections - Default Dict
Ao criar um dicionário utilizando o Default Dict, informamos um valor default, podendo utilizar um lambda para isso. Esse valor será utilizado sempre que não houver um valor definido. Caso tentemos acessar uma chave que não existe, essa chave será criada e o valor default será atribuído.

```python
from collections import defaultdict

dicionario = defaultdict(lambda: 0)

dicionario['nome'] = 'Daniel Maglione'

print(dicionario)

print(dicionario['outro'])

print(dicionario)

```

## Módulo Collections - Ordered Dict
Em um dicionário comum a ordem de inserção dos elementos não é garantida, no Ordered Dict ela é garantida.

```python
from collections import OrderedDict

dicionario = OrderedDict({
    'x': 1,
    'a': 2,
    'h': 3,
    'b': 4
})
print(dicionario)

for chave, valor in dicionario.items():
    print(f'chave = {chave} | valor = {valor}')

# Diferença entre Dict e Ordered Dict
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 2, 'a': 1}
print(dict1 == dict2) # Retorna True

odict1 = OrderedDict({'a': 1, 'b': 2})
odict2 = OrderedDict({'b': 2, 'a': 1})
print(odict1 == odict2) # Retorna True

```

## Módulo Collections - Named Tuple
Tupla nomeada -> São tuplas diferenciadas onde especificamos um nome para a mesma e também parâmetros.

```python
from collections import namedtuple

# Forma 1 - Declaração da namedtuple
cachorro = namedtuple('cachorro', 'idade raca nome')

# Forma 2 - Declaração da namedtuple
cachorro = namedtuple('cachorro', 'idade, raca, nome')

# Forma 3 - Preferencial - Declaração da namedtuple
cachorro = namedtuple('cachorro', ['idade', 'raca', 'nome'])

#Utilizacao da tupla
ray = cachorro(idade = 2, raca = 'Chow-Chow', nome = 'Ray')

print(ray)

print(ray[0]) # Idade
print(ray[1]) # Raça
print(ray[2]) # Nome

print(ray.idade)
print(ray.raca)
print(ray.nome)

``` 

## Módulo Collections - Deque
Podemos dizer que o duque é uma lista de alta performance com capacidade de operações no início da lista.

```python
from collections import deque

# Criando deques
deq = deque('anie')
print(deq)

# Adicionando elementos no deque
deq.append('l')
print(deq)
deq.appendleft('D')
print(deq)

# Removendo elementos
print(deq.pop())
print(deq)
print(deq.popleft())
print(deq)

```