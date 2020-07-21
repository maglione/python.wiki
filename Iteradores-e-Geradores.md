## Entendendo Iterators e Iterables
* Iterator -> Um objeto que pode ser iterado, retornando um elemento por vez quando uma função next() é chamada;
* Iterable -> Um objeto que irá retornar um iterator quando a função iter() for chamada.

```python
# Lista é um iterable
numeros = [1, 2, 3, 4, 5, 6]

# it1 transforma em um iterator
it1 = iter(numeros)

# Sendo possível usar a função next
print(next(it1))

```

## Criando um Loop
```python
def meu_for(iteravel):
    it = iter(iteravel)
    while True:
        try:
            print(next(it))
        except StopIteration:
            break

meu_for('Daniel')

```

## Iterator customizado
```python
class Contador:
    menor = 0
    maior = 0

    def __init__(self, menor, maior):
        self.menor = menor
        self.maior = maior

    def __iter__(self):
        return(self)

    def __next__(self):
        if self.menor < self.maior:
            numero = self.menor
            self.menor = self.menor + 1
            return numero
        raise StopIteration


con = Contador(1, 4)
it = iter(con)
print(next(it))
print(next(it))
print(next(it))

for n in Contador(1, 61):
    print(n)

```

## Geradores
Geradores (Generators) são Iterators. Mas nem todo Iterator é um Generator.

**Outras Informações:**
* Generators podem ser criador com funções geradoras;
* Funções geradoras utilizam a palavra reservada yield;
* Generators podem ser criados com Expressões Geradoras.

```python
# Exemplo Generator Function - Retorna um generator
def conta_ate(valor_maximo):
    contador = 1
    while contador <= valor_maximo:
        yield contador
        contador = contador + 1


gen = conta_ate(5)
print(type(gen))
print(next(gen))
print(next(gen))

```

## Uso de memória com Generators
```python
# Função comum para geração de Fibonacci - usa 450 MB para 100.000 itens
def fib_lista(max):
    nums = []
    a, b = 0, 1
    while len(nums) < max:
        nums.append(b)
        a, b = b, a + b
    return nums


# Fibonacci usando gerador - usa 3 MB para 100.000 itens
def fib_gen(max):
    a, b, contador = 0, 1, 0
    while contador < max:
        a, b = b, a + b
        yield a
        contador = contador + 1


for n in fib_gen(100000):
    print(n)

```

## Velocidade com Expressões Geradoras
```python
import time

gen_inicio = time.time()
print(sum(num for num in range(10000000)))  # 100 milhões
gen_tempo = time.time() - gen_inicio

list_inicio = time.time()
print(sum([num for num in range(10000000)]))  # 100 milhões
list_tempo = time.time() - list_inicio

print(f'Generator Expression levou {gen_tempo}')
print(f'List Comprehension levou {list_tempo}')

# Generator Expression levou 0.679161548614502
# List Comprehension levou 0.9341306686401367

```