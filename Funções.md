Funções são pequenos trechos de código que realizam tarefas específicas. Pode ou não receber entradas de dados e retornar uma saída de dados.

### Padrões
* Nome da função -> sempre com letras minúsculas, e se for composto, separado por underline (Snake Case);
* Parâmetros de entrada -> opcionais, tendo mais de um separar por vírgula. Podem ser opcionais ou não;

### Observações
* Em Python quando uma função não retorna valor o retorno será None

```python
from random import random

# Variável global, disponível em todas as funções
saudacao = 'Olá!'

def diz_oi():
    global saudacao
    print(saudacao)

def joga_moeda():
    valor = random()
    if valor > 0.5:
        return 'Cara'
    return'Coroa'

# Função com parâmetros obrigatórios
def soma(num1, num2):
    return(num1 + num2)

# Função com parâmetros default. Sempre devem ser os últimos
def nome_completo(first = 'Foo', last = 'Bar'):
    return f'Seu nome completo é {first} {last}'

# Podemos ter uma função declarada dentro de outra, nesse caso o escopo da função de dentro é local da função
def fora():
    contador = 0
    
    def dentro():
        # Necessário para utilizar a variável declarada na função "pai"
        nonlocal contador
        contador = contador + 1
        return contador
    
    return dentro()

# É possível atribuir uma função a uma variável (não recomendado)
somar = soma

print(diz_oi())
print(somar(8, 8))
print(joga_moeda())

# Chamando com ambos os parâmetros
print(nome_completo('Ana Clara', 'Maglione'))
# Passando com um parâmetro faltando
print(nome_completo('Daniel'))
# Passando com Argumentos Nomeados - Keyword Arguments
print(nome_completo(last='Vancetto', first='Daniel'))

print(fora())

```

## Documentando Funções com DocStrings
```python


def diz_oi():
    """Uma função simples que retorna a string 'Oi!'"""
    return 'Oi!'

def exponencial(numero, potencia = 2):
    """Retorna a potência de um número

    Args:
        numero (int): Número que desejamos gerar o exponencial
        potencia (int, optional): Potência para elevar. Defaults to 2.
    """
    return numero ** potencia
    

# Podemos ter acesso a documentação de uma função Python utilizando a propriedade especial __doc__
print(diz_oi.__doc__)

```

## Entendendo o *args
O *args é um parâmetro como outro qualquer, pode ter qualquer nome desde que comece com asterisco. Por convenção usa-se sempre *args. Esse parâmetro coloca os valores extras informados na entrada em uma tupla (imutável).

```python
# Definição de função que aceita vários números e retorna a soma deles
def soma_numeros(*args):
    return sum(args)

print(soma_numeros(1, 2, 3, 4, 5, 6))

numeros = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
# * serve para desempacotar a coleção e passar como argumentos individuais
print(soma_numeros(*numeros))

```

## Entendendo o **kwargs
O **kwargs é um parâmetro como outro qualquer, pode ter qualquer nome desde que comece com duplo asterisco. Por convenção usa-se sempre **kwargs.  Esse parâmetro exige que utilizemos parâmetros nomeados e transformará esses parâmetros em um dicionário.

```python
def cores_favoritas(**kwargs):
    for pessoa, cor in kwargs.items():
        print(f'A cor favorita de {pessoa.title()} é {cor}')

# Chama a função passando os parâmetros nomeados
cores_favoritas(
    marcos = 'verde',
    julia = 'amarelo',
    fernanda = 'azul',
    vanessa = 'branco'
)

# **kwargs torna o parâmetro não obrigatório
cores_favoritas()

```

## Ordem dos parâmetros de funções
1. Parâmetros obrigatórios
2. *args
3. Parâmetros default (não obrigatórios)
4. **kwargs

```python
def minha_funcao(idade, nome, *args, solteiro = False, **kwargs):
    print(f'{nome.title()} tem {idade} anos')
    print(args)
    if solteiro:
        print('Solteiro')
    else:
        print('Casado')
    print(kwargs)

minha_funcao(8, 'Julia')
minha_funcao(18, 'Felicity', 4, 5, 3, solteiro=True)
minha_funcao(34, 'Felipe', eu='Não', voce='Vai')
minha_funcao(19, 'Carla', 9, 4, 3, java=False, python=True)

```