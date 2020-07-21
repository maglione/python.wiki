## Erros mais comuns
* **SyntaxError** - Quando existe algum erro de sintaxe no código;
* **NameError** - Quando uma variável ou função não está definida;
* **TypeError** - Quando uma função/operação/ação é aplicada a um tipo errado;
* **IndexError** - Quando acessamos um elemento em uma lista ou tipo indexado usando um índice inválido;
* **ValueError** - Quando uma função ou operação integrada (built-in) recebe um argumento com tipo correto mas valor inapropriado;
* **KeyError** - Quando tentamos acessar um dicionário com uma chave que não existe;
* **AttributeError** - Quando uma variável não tem um atributo ou função;
* **IdentationError** - Quando não respeitamos a identação do Python.

## Levantando erros na aplicação
A geração de exceções na aplicação é feita através da palavra reservada raise, que possibilita a criação de exceções e mensagens de erro na aplicação. Raise finaliza a função, nada é executado após um raise não tratado.

```python
# Gera uma exceção simples
raise ValueError('Valor Incorreto')

# Exemplo mais real
def colore(texto, cor):
    cores = ('verde', 'amarelo', 'azul', 'branco')
    if type(texto) is not str:
        raise TypeError('Texto precisa ser uma string')
    if type(cor) is not str:
        raise TypeError('Cor precisa ser uma string')
    if cor not in cores:
        raise ValueError(f'A cor precisa ser uma entre: {cores}')
    print(f'O texto {texto} será impresso na cor {cor}')

```

## Debugando e tratando erros
Usamos o bloco try/except para tratar erros prevenindo a interrupção do programa por conta desses erros.

```python
# Tratamento genérico de erro:
# Tente executar a função geek (que não existe).
#  Em caso de erro imprimir mensagem.
try:
    geek()
except:
    print('Deu algum problema')

# Tratamento do específico de um TypeError
try:
    len(5) # TypeError pois não dá existe len em um int
except TypeError as err:
    print(f'Você está utilizando len() em um tipo incorreto {err}')

# Tratamento de múltiplos tipos de erro
try:
    len(5)
except NameError as errName:
    print(f'Ocorreu NameError: {errName}')
except TypeError as errType:
    print(f'Ocorreu TypeError: {errType}')
except:
    print('Ocorreu um erro diferente.')

# Tratamento de erro em função
def pega_valor(dicionario, chave):
    try:
        return dicionario[chave]
    except KeyError as err:
        return None
    except TypeError as err:
        return None    
dic = {'nome': 'Daniel'}
print(pega_valor(dic, 'nomeX'))

```

## Try / Except / Else / Finally
Dica de quando e onde tratar código:
* Entrada de dados deve ser tratada;
* Conexões com bancos de dados;
* Conexões com serviços externos.

```python
# Tratando entrada de dados do usuário
# Else só é executado se não ocorrer erro
# Finally sempre é executado - usado para fechar conexões ou desalocar recursos
try:
    num = int(input('Informe um número: '))
except ValueError as err:
    print('Valor Inválido')
else:
    print(f'Você digitou {num}')
finally:
    print('Esse bloco sempre será executado')

# Pode-se passar uma tupla para o Except tratar vários tipos de erro
def dividir(a, b):
    try:
        return int(a) / int(b)
    except (ValueError, ZeroDivisionError) as err:
        return f'Ocorreu o seguinte erro: {err}'
num1 = input('Informe o primeiro número: ')
num2 = input('Informe o segundo número: ')
print(dividir(num1, num2))

```

## Debugando código com PDB
PDB -> Python Debugger
Para usar o PDB precisamos importar a biblioteca pdf e utilizar a função set_trace(), ou no Python 3.7+ usar a função breakpoint()

Comandos básicos do PDB
* l -> listar onde estamos no código
* n -> próxima linha
* p -> imprime variável
* c -> continua a execução

```python
# Melhor utilizar esse formato pois o Debug só vai ser utilizado durante o desenvolvimento
# para entrada em produção basta comentar uma linha
import pdb; pdb.set_trace()
nome = 'Daniel'
sobrenome = 'Maglione'
nome_completo = nome + ' ' + sobrenome
curso = 'Programação em Python'
final = nome_completo + ' realizando o curso ' + curso
print(final)

# A partir do Python 3.7 não é necessário mais importar pdb
# o comando de debug foi incorporado como integrado, chamado breakpoint
breakpoint()
nome = 'Daniel'
sobrenome = 'Maglione'
nome_completo = nome + ' ' + sobrenome
curso = 'Programação em Python'
final = nome_completo + ' realizando o curso ' + curso
print(final)

```