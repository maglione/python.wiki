## Leitura de arquivos
Para ler um arquivo utiliza-se a função open() que retornará um _io.TextIOWrapper e este objeto será manipulado para lermos o arquivo.

```python
arquivo = open('texto.txt')
# print(arquivo)
# print(type(arquivo))

# Para ler todo o arquivo usar a função read()
print(arquivo.read())

```

## Seek e Cursors
seek() é utilizada para movimentar o cursor no arquivo.

```python
# Abre o arquivo
arquivo = open('texto.txt')

# Lê o arquivo inteiro para a memória
print(arquivo.read())

# Lê os 100 primeiros caracteres do arquivo para a memória
print(arquivo.read(100))

# Coloca o cursor na posição 0
arquivo.seek(0)
print(arquivo.read())

# Lê apenas uma linha
print(arquivo.readline())

# Lê todo o arquivo e retorna uma lista, com 1 elemento por linha
linhas = arquivo.readlines()
print(len(linhas))
print(linhas)

# Sempre fechar a conexão com o arquivo
if not arquivo.closed:
    arquivo.close()

```

## O comando With
O bloco with cria um contexto onde os recursos utilizados são fechados após o bloco with

```python
# Essa é a forma preferencial de manipular arquivos
with open('texto.txt') as arquivo:
    print(arquivo.readlines())

# Ao final do bloco with o arquivo será fechado automaticamente
print(arquivo.closed)

```

## Escrevendo em arquivos
Ao abrir um arquivo para escrita não será possível realizar a leitura nele, e vice-versa.

```python
# Abrir o arquivo no modo de escrita w
with open('novo.txt', 'w') as arquivo:
    arquivo.write('Linha 1\n')
    arquivo.write('Linha 2\n')
    arquivo.write('Daniel Maglione\n' * 100)

```

## Modos de Arquivos
* ‘r’ - open for reading (default)
‘w’ - open for writing, truncating the file first
‘x’ - open for exclusive creation, failing if the file already exists
‘a’ - open for writing, appending to the end of the file if it exists
‘b’ - binary mode
’t’ - text mode (default)
‘+’ - open for updating (reading and writing)

## StringIO
Utilizado para ler e criar arquivos em memória.

```python
from io import StringIO

mensagem = 'Daniel Maglione\n'

# Cria um arquivo já com a string. Poderia ser vazio também
arquivo = StringIO(mensagem)

# Depois de criado pode ser usado como um arquivo normal
print(arquivo.readlines())

# Inclusive escrevendo
arquivo.write('Mais uma linha\n')

# E manipulando o cursor
arquivo.seek(0)
print(arquivo.readlines())

```

## Sistema de Arquivos - Navegação
Python fornece o módulo os (Operating System) que permite navegar e manipula o sistema de arquivos.

```python
import os

# Retorna o caminho absoluto do diretório corrente
print(os.getcwd())

# Troca o diretório corrente para um nível acima
os.chdir('..')
print(os.getcwd())

# Troca o diretório corrente para /tmp
os.chdir('/tmp')
print(os.getcwd())

# Checar se um diretório é absoluto ou relativo
print(os.path.isabs('/tmp'))

# Checar se um diretório é absoluto ou relativo
print(os.path.isabs('home'))

# Identificar o sistema operacional
print(os.name)

# Mais informações sobre o sistema operacional
print(os.uname())

# Concatenando diretórios - vantagem que ele
# já usa a barra correta dependendo do O.S.
print(os.path.join(os.getcwd(), 'tmp'))

# Obtendo o conteúdo de um diretório
scanner = os.scandir('/Users/daniel/python')
arquivos = list(scan)

# Retorna o nome do arquivo
print(arquivos[0].name)
# Retorna o caminho absoluto do arquivo
print(arquivos[0].path)
# Retorna informações do arquivo
print(arquivos[0].stat())
# Retorna o número do inode do arquivo
print(arquivos[0].inode())
# Retorna True se for um diretório
print(arquivos[0].is_dir())
# Retorna True se for um arquivo
print(arquivos[0].is_file())
# Retorna True se for um link simbólico
print(arquivos[0].is_symlink())

# Sempre fechar o scan de arquivos
scanner.close()

```

## Sistema de Arquivos - Manipulação
```python
import os
import tempfile

# Verificando se um arquivo ou diretório existe
print(os.path.exists('arquivo.txt'))

# Criando arquivo via S.O. - não recomendado
os.mknod('arquivo.txt')

# Criando diretorio
os.mkdir('teste')

# Criando uma árvore de diretório
os.makedirs('teste/teste1/teste2', exist_ok=True)

# Renomear arquivos ou diretórios
os.rename('teste', 'novodir')

# Excluir arquivos
if os.path.exists('filmes2.csv'):
    os.remove('filmes2.csv')

# Excluir diretório
if os.path.exists('teste'):
    os.rmdir('teste')

# Remover uma árvore de diretórios vazios
if os.path.exists('novodir/teste1/teste2'):
    os.removedirs('novodir/teste1/teste2')

# Trabalhando com arquivos temporários usando tempfile
with tempfile.TemporaryDirectory() as tmp:
    print(f'Criado o diretório temporário em {tmp}')
    with open(os.path.join(tmp, 'arquivo_temporario.txt'), 'w') as arquivo:
        arquivo.write('Daniel Maglione\n')

# Outra forma para criação de arquivos temporários
arquivo = tempfile.NamedTemporaryFile()
arquivo.write(b'Daniel Maglione\n')
print(arquivo.name)

```