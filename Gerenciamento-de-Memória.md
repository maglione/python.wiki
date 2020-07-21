## Alocação e Gerencia de Memória em Python
* Métodos e variáveis são criadas na memória stack;
* Os objetos e instâncias são criadas na memória heap;
* Um novo slack é criado durante a invocação de uma função ou método;
* Stacks são destruídas sempre que uma função ou método retorna valor;
* Garbage Collector é um mecanismo para limpar dead objects.

### Comparando Python com Java e C

|                    | Python                                                   | Java / C                                                                              |
|--------------------|----------------------------------------------------------|---------------------------------------------------------------------------------------|
| Declaração         | x=10                                                     | int x = 10;                                                                           |
| Declaração de tipo | Não necessário. Dinamicamente tipado.                    | Obrigatório. Estaticamente tipado.                                                    |
| O que é 10?        | Um objeto criado na memória heap.                        | Um dado primitivo armazenado em 4 bytes em Java ou 2 bytes em C.                      |
| O que x contém?    | Referência para o Objeto 10.                             | Local de memória onde 10 está armazenado.                                             |
| x = x + 1          | x é referenciado para um novo objeto com valor 11.       | x continua apontando para o mesmo local de memória onde o valor foi alterado para 11. |
| x = 10 e y = 10    | As variáveis x e y são referenciadas para o mesmo objeto | x e y são duas variáveis apontando para locais diferentes da memória.                 |

## GIL - Python Global Interpreter Lock
O Python Global Interpreter Lock, ou simplesmente GIL, é um mutex (ou lock) que permite que apenas uma thread tome conta do interpretador Python. 
Isso significa que somente uma thread pode estar em um estado de execução em qualquer ponto do tempo. 
O impacto do GIL não é comumente visível para desenvolvedores que executam programas single-thread, mas pode ser uma dor de cabeça para programas que precisam de tempo de resposta em códigos multi-thread. 
Desde que o GIL permite apenas uma thread a ser executada, mesmo em computadores multi-threads com arquitetura que permite utilizar mais de um CPU ou core, o GIL tem ganhado reputação como um recurso “indecente” do Python. 
Como o gerenciamento de memória utiliza reference couting é necessário um mecanismo de proteção para um fenômeno chamado “race conditions”, onde duas threads aumentam ou diminuem seu valor simultaneamente. 
O GIL aplica na regra de execução de qualquer código Python o single lock prevenindo qualquer deadlock, o que por outro lado transforma qualquer código Python em single-thread. 

Exemplo single thread
```python
import time
from threading import Thread

CONTADOR = 50000000


def contagem_regressiva(n):
    while n > 0:
        n -= 1


inicio = time.time()
contagem_regressiva(CONTADOR)
fim = time.time()

# Retornou 3.5s
print(f'Tempo em segundos: {fim - inicio}')

```

Exemplo duas threads
```python
import time
from threading import Thread

CONTADOR = 50000000


def contagem_regressiva(n):
    while n > 0:
        n -= 1


t1 = Thread(target=contagem_regressiva, args=(CONTADOR//2,))
t2 = Thread(target=contagem_regressiva, args=(CONTADOR//2,))

inicio = time.time()
t1.start()
t2.start()
t1.join()
t2.join()
fim = time.time()

# Retornou 3.3s
print(f'Tempo em segundos: {fim - inicio}')

```

Exemplo dois processos - nesse caso cada processo Python ganha seu próprio interpretador Python e espaço em memória. Desta forma o GIL não será problema. 
```python
import time
from multiprocessing import Pool

CONTADOR = 50000000


def contagem_regressiva(n):
    while n > 0:
        n -= 1


if __name__ == '__main__':
    pool = Pool(processes=2)
    inicio = time.time()
    r1 = pool.apply_async(contagem_regressiva, [CONTADOR // 2])
    r2 = pool.apply_async(contagem_regressiva, [CONTADOR // 2])
    pool.close()
    pool.join()
    fim = time.time()
    # Retornou 1.6s
    print(f'Tempo em segundos: {fim - inicio}')

```

Python possui múltiplas implementações dentre as principais: CPython, Jython, IronPython e PyPy, escritos em C, Java, C# e Python respectivamente. GIL só existe na implementação original (CPython). Então se seu programa estiver rodando em outra implementação, você não terá o problema que o GIL traz. 