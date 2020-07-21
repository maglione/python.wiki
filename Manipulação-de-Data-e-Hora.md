Python tem um módulo built-in para trabalhar com data e hora chamado datetime.

```python
import datetime

# Retorna a data e hora corrente
print(datetime.datetime.now())

# Retorna a representação da data e hora corrente
print(repr(datetime.datetime.now()))

# Usando replace() para fazer ajustes na data / hora
inicio = datetime.datetime.now()
inicio = inicio.replace(hour=16, minute=0, second=0, microsecond=0)
print(inicio)

# Criar uma data / hora
evento = datetime.datetime(2019, 1, 1, 0)
print(evento)
print(type(evento))

# Converter string em data / hora
nascimento = '01/07/2017'
nascimento = datetime.datetime.strptime(nascimento, '%d/%m/%Y')
print(nascimento)

# Pegando elementos da data / hora
evento = datetime.datetime.now()
print(evento.year)
print(evento.month)
print(evento.day)
print(evento.hour)
print(evento.minute)
print(evento.second)
print(evento.microsecond)

```

## Deltas de data e hora
```python
import datetime

data_hoje = datetime.datetime.now()
aniversario = datetime.datetime(2021, 7, 1, 0)
tempo_para_evento = aniversario - data_hoje

print(type(tempo_para_evento))
print(repr(tempo_para_evento))
print(tempo_para_evento)
print(f'Faltam {tempo_para_evento.days} dias para o aniversário da Clarinha')

data_compra = datetime.datetime.now()
regra_boleto = datetime.timedelta(days=3)
vencimento = data_compra + regra_boleto
print(f'Compra = {data_compra} / Vencimento boleto = {vencimento}')

```

## Métodos de Data e Hora
```python
import datetime
import timeit
import functools


def teste(n):
    soma = 0
    for num in range(n * 200):
        soma = soma + num ** num + 4
    return soma


# Now permite especificar o timezone
hoje = datetime.datetime.now()
print(hoje)
print(type(hoje))
print(repr(hoje))

# Today apenas horário local
hoje = datetime.datetime.today()
print(hoje)
print(type(hoje))
print(repr(hoje))

# Próxima meia noite (datetime.time() sem parametro retornará hora zerada)
manutencao = datetime.datetime.combine(
    datetime.datetime.now() + datetime.timedelta(days=1),
    datetime.time()
)
print(manutencao)

# Dia da semana
# 0 = segunda-feira
# 1 = terça-feira
# 2 = quarta-feira
# 3 = quinta-feira
# 4 = sexta-feira
# 5 = sábado
# 6 = domingo
print(manutencao.weekday())

# Formatando o timestamp
hoje = datetime.datetime.today()
print(hoje.strftime('%d/%m/%Y'))
print(hoje.strftime('%d de %B de %Y'))

# Parser de data
nascimento = '01/07/2017'
nascimento = datetime.datetime.strptime(nascimento, '%d/%m/%Y')
print(nascimento)

# Somente a hora
print(datetime.time(12, 30, 0))

# Tempo de execução do código com timeit

# Loop for
tempo = timeit.timeit('"-".join(str(n) for n in range(100))', number=10000)
print(f'Loop for = {tempo}')

# List Comprehension
tempo = timeit.timeit('"-".join([str(n) for n in range(100)])', number=10000)
print(f'List Comprehension = {tempo}')

# Map
tempo = timeit.timeit('"-".join(map(str, range(100)))', number=10000)
print(f'Map = {tempo}')

# Medindo tempo de uma função com functools
print(teste(5))
print(timeit.timeit(functools.partial(teste, 2), number=1000))

```