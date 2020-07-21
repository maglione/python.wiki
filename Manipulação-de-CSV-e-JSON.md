## Lendo arquivos CSV
A linguagem Python possui duas formas diferentes para leitura de CSV:
* reader -> permite a iteração sobre as linhas do arquivo CSV como listas;
* DictReader -> permite que iteremos sobre as linhas do arquivo CSV como OrderedDicts;

```python
from csv import reader
from csv import DictReader

# Usando reader
with open('lutadores.csv') as arquivo:
    leitor_csv = reader(arquivo, delimiter=',')
    # Pula o cabeçalho
    next(leitor_csv)
    for linha in leitor_csv:
        print(f'{linha[0]} nasceu em {linha[1]} e mede {linha[2]} cm')

# Usando DictReader
with open('lutadores.csv') as arquivo:
    leitor_csv = DictReader(arquivo, delimiter=',')
    for linha in leitor_csv:
        print(
            f"{linha['Nome']} nasceu em {linha['País']} e mede {linha['Altura (em cm)']} cm")

```

## Escrevendo arquivos CSV

```python
from csv import writer
from csv import DictWriter

filmes = (
    ('De volta para o futuro', 'Ficcão', 120),
    ('Batman', 'Aventura', 130),
    ('Titanic', 'Drama', 150),
)

# Usando writer
with open('filmes.csv', 'w') as arquivo:
    escritor_csv = writer(arquivo, delimiter=';')
    escritor_csv.writerow(['Título', 'Gênero', 'Duração'])
    for filme in filmes:
        escritor_csv.writerow(filme)

# Usando DictWriter
with open('filmes2.csv', 'w') as arquivo:
    cabecalho = ['Título', 'Gênero', 'Duração']
    escritor_csv = DictWriter(arquivo, delimiter=';', fieldnames=cabecalho)
    escritor_csv.writeheader()
    for filme in filmes:
        escritor_csv.writerow(
            {'Título': filme[0],
             'Gênero': filme[1],
             'Duração': filme[2]}
        )

```

## Conhecendo o Pickle
A função do Pickle é serializar e deserializar um objeto Python em formato binário.

```python
import pickle


class Animal:
    def __init__(self, nome):
        self.__nome = nome

    def comer(self):
        print(f'{self.__nome} está comendo...')


class Gato(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def mia(self):
        print(f'{self._Animal__nome} está miando...')


class Cachorro(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def late(self):
        print(f'{self._Animal__nome} está latindo...')


felix = Gato('Felix')
pluto = Cachorro('Pluto')

# Serializa e grava objetos no arquivo
with open('animais.pickle', 'wb') as arquivo:
    pickle.dump((felix, pluto), arquivo)

# Deserializa objetos do arquivo
with open('animais.pickle', 'rb') as arquivo:
    gato, cachorro = pickle.load(arquivo)
    print(type(gato))
    print(type(cachorro))
    gato.mia()
    cachorro.late()

```

## Trabalhando com JSON e Pickle

```python
import json
import jsonpickle


class Gato:
    def __init__(self, nome, raca):
        self.__nome = nome
        self.__raca = raca

    @property
    def nome(self):
        return self.__nome

    @property
    def raca(self):
        return self.__raca


# Formata uma estrutura no formato JSON
ret = json.dumps(
    ['produto', {'Playstation 4': ('2 TB', 'Novo', '110V', 2340.00)}]
)
print(type(ret))
print(ret)

# Transformando um objeto em JSON
felix = Gato('Felix', 'Vira-Lata')
ret = json.dumps(felix.__dict__)
print(ret)

# Transformando um objeto em JSON usando jsonpickle
ret = jsonpickle.encode(felix)
print(ret)

```