## Funções de Maior Grandeza
Higher Order Functions - HOF

Quando uma linguagem de programação suporta HOF podemos ter funções que retornam outras funções. Também podemos passar funções como argumentos para outras funções e até criar variáveis do tipo de funções nos programas.

```python
def somar(a, b):
    return a + b


def subtrair(a, b):
    return a - b


def multiplicar(a, b):
    return a * b


def dividir(a, b):
    return a / b


def calcular(num1, num2, funcao):
    return funcao(num1, num2)


print(calcular(4, 3, somar))
print(calcular(4, 3, subtrair))
print(calcular(4, 3, multiplicar))
print(calcular(4, 3, dividir))

```

Em Python podemos ter funções dentro de funções, que são conhecidas por Nested Functions ou também Inner Functions.

```python
from random import choice


def cumprimento(pessoa):
    def humor():
        return choice(('E aí', 'Suma daqui', 'Gosto muito de você'))
    return humor() + ' ' + pessoa


print(cumprimento('Daniel Maglione'))

```

Retornando funções de outras funções

```python
from random import choice


def faz_me_rir():
    def rir():
        return choice(('hahahahaa', 'kkkkkkk', 'hehehehee'))
    return rir


rindo = faz_me_rir()
print(rindo())

```

## O que são Decorators
* Decorators são funções;
* Envolvem outras funções e aprimoram seus comportamentos;
* Também são exemplos de High Order Functions;
* Tem uma sintaxe própria, usando “@“ (Syntact Sugar)

```python
# Decorator como função - sintaxe não recomendada
def seja_educado(funcao):
    def sendo():
        print('Foi um prazer conhecer você!')
        funcao()
        print('Tenha um ótimo dia!')
    return sendo


def saudacao():
    print('Seja bem vindo')


def raiva():
    print('Eu te odeio!')


teste = seja_educado(saudacao)
raiva_educada = seja_educado(raiva)
# raiva_educada()


# Com syntatic sugar - Decorator function
def seja_educado_mesmo(funcao):
    def sendo_mesmo():
        print('Foi um prazer conhecer você!')
        funcao()
        print('Tenha um excelente dia')
    return sendo_mesmo

# Decorator
@seja_educado_mesmo
def apresentando():
    print('Meu nome é Pedro')


@seja_educado_mesmo
def dormir():
    print('Eu quero dormir')


apresentando()
dormir()

```

## Decoradores com diferentes assinaturas
* Lembrete: a assinatura de uma função é representada pelo seu retorno, nome e parâmetros de entrada.
* Decorator Pattern - utilizar *args e **kwargs

```python
# coding=utf-8

def gritar(function):
    def aumentar(*args, **kwargs):
        return function(*args, **kwargs).upper()
    return aumentar


@gritar
def saudacao(nome):
    return f'Olá eu sou o {nome}'


@gritar
def ordenar(principal, acompanhamento):
    return f'Eu gostaria de {principal} acompanhado de {acompanhamento}, por favor'


print(saudacao('Daniel'))
print(ordenar('Hamburger', 'Batata Frita'))

# Pode-se usar parametros nomeados
print(ordenar(acompanhamento='Vinho', principal='Pizza'))

```

Decorator com argumentos

```python
# coding=utf-8

def gritar(function):
    def aumentar(*args, **kwargs):
        return function(*args, **kwargs).upper()
    return aumentar


@gritar
def saudacao(nome):
    return f'Olá eu sou o {nome}'


@gritar
def ordenar(principal, acompanhamento):
    return f'Eu gostaria de {principal} acompanhado de {acompanhamento}, por favor'


print(saudacao('Daniel'))
print(ordenar('Hamburger', 'Batata Frita'))
# Pode-se usar parametros nomeados
print(ordenar(acompanhamento='Vinho', principal='Pizza'))


def verifica_primeiro_argumento(valor):
    def interna(funcao):
        def outra(*args, **kwargs):
            if args and args[0] != valor:
                return f'Valor incorreto. Primeiro argumento deve ser {valor}'
            return funcao(*args, **kwargs)
        return outra
    return interna


@verifica_primeiro_argumento('Pizza')
def comida_favorita(*args):
    print(args)


@verifica_primeiro_argumento(10)
def soma_dez(num1, num2):
    return num1 + num2


print(comida_favorita('Hamburger', 'Macarrão'))
print(comida_favorita('Pizza', 'Hamburger', 'Macarrão'))
print(soma_dez(2, 3))
print(soma_dez(10, 2))

```

## Preservando Metadata com Wraps
* Metadados são dados intrínsecos em arquivos
* Wraps são funções que envolvem elementos com diversas finalidades

### Problema:
```python
def ver_log(funcao):
    def logar(*args, **kwargs):
        """Eu sou uma funcao (logar) dentro de outra"""
        print(f'Você está chamando {funcao.__name__}')
        print(f'Documentação: {funcao.__doc__}')
        return funcao(*args, **kwargs)
    return logar


@ver_log
def soma(a, b):
    """Soma dois números"""
    return a + b


# O problema - vai exibir o nome e documentação da função decoradora
print(soma.__name__)
print(soma.__doc__)

```

### Resolução do Problema:
```python
from functools import wraps


def ver_log(funcao):
    @wraps(funcao)
    def logar(*args, **kwargs):
        """Eu sou uma funcao (logar) dentro de outra"""
        print(f'Você está chamando {funcao.__name__}')
        print(f'Documentação: {funcao.__doc__}')
        return funcao(*args, **kwargs)
    return logar


@ver_log
def soma(a, b):
    """Soma dois números"""
    return a + b


# Usando o wraps o problema é sanado
print(soma.__name__)
print(soma.__doc__)

```

## Forçando tipo de dados com decorator
```python
def forca_tipo(*tipos):
    def decorador(funcao):
        def converte(*args, **kwargs):
            novo_args = []
            for(valor, tipo) in zip(args, tipos):
                novo_args.append(tipo(valor))
            return funcao(*novo_args, **kwargs)
        return converte
    return decorador


@forca_tipo(str, int)
def repete_msg(msg, vezes):
    print(type(msg))
    print(type(vezes))
    for vez in range(vezes):
        print(msg)


@forca_tipo(float, float)
def dividir(a, b):
    print(type(a))
    print(type(b))
    print(a / b)


repete_msg('Daniel', '5')
dividir('100', '5')

```