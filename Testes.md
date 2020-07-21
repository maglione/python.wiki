## Motivadores para testes
* Reduzir BUGs (problemas) no código existente;
* Testes garantem que novos recursos da aplicação não quebrem recursos antigos;
* Testes garantem que bugs que foram corrigidos anteriormente continuam corrigidos;
* Testes garantem que refatorações não tragam novos BUGs.

### TDD - Test Driven Development (Desenvolvimento Guiado por Testes)
* Você escreve o teste primeiro;
* Então você escreve o código mínimo suficiente para fazer o teste passar;
* Refatora o código para realizar a funcionalidade e testa novamente;
* Assim que o teste passar o recurso é considerado completo.

## Assertions
Em Python usamos a palavra reservada `assert` para realizar afirmações realizadas nos testes. Se a expressão for verdadeira retorna None e caso seja falsa levanta um erro do tipo `AssertionError`.

> **Atenção:**  Se um programa Python for executado com -O os Assertions não serão avaliados, portanto não devem ser utilizados como parte do código.  

```python
def soma_numeros_positivos(a, b):
    assert a > 0 and b > 0, 'Os números precisam ser positivos'
    return a + b


def comer_fast_food(comida):
    assert comida in [
        'pizza',
        'sorvete',
        'hamburger',
        'batata frita'
    ], 'A comida não é Fast Food'
    return f'Estou comendo {comida}'


print(soma_numeros_positivos(4, 6))
# print(soma_numeros_positivos(4, -6))

print(comer_fast_food('batata frita'))
# print(comer_fast_food('Brocolis'))

```

## Doctests
São testes que colocamos na docstring das funções / métodos Python. Para rodar executar o comando abaixo:

```bash
python3 -m doctest -v "programa.py"
```

```python
def soma(a, b):
    """Soma A com B

    >>> soma(1, 2)
    3
    >>> soma(10, 10)
    20

    Args:
        a (int): Primeiro número
        b (int): Segundo número
    """
    return a + b

# Aplicando o TDD
def duplicar(valores):
    """Duplica os valores em uma lista

    >>> duplicar([1, 2, 3, 4])
    [2, 4, 6, 8]

    >>> duplicar([])
    []

    >>> duplicar(['a', 'b', 'c'])
    ['aa', 'bb', 'cc']

    >>> duplicar([True, None])
    Traceback (most recent call last):
        ...
    TypeError: unsupported operand type(s) for *: 'int' and 'NoneType'

    Args:
        valores (lista): Valor
    """
    return[2 * elemento for elemento in valores]

```

## Módulo UnitTest
Módulo para realização de testes unitários. É a forma de se testar unidades individuais de código fonte, que podem ser funções, métodos, classes, módulos etc. Para criar nossos testes criamos classes que herdam de `unittest.TestCase` fazendo uso de todos os assertivas presentes no módulo. Para rodar os testes executamos `unittest.main()`

> Por convenção todos os testes em um test case devem ter seu nome iniciado por `test_`  

### Métodos
```
MÉTODO                        CHECA QUE
----------------------------------------------------
assertEqual(a, b)             a == b
assertNotEqual(a, b)          a != b
assertTrue(x)                 x é verdadeiro
assertFalse(x)                x é falso
assertIs(a, b)                a é b
assertIsNot(a, b)             a não é b
assetIfNone(x)                x é None
assertIsNotNone(x)            x não é None
assertIn(a, b)                a está em b
assertNotIn(a, b)             a não está em b
assertIsInstance(a, b)        a é instância de b
assertNotIsInstance(a, b)     a não é instância de b
```

### Exemplo

unitario.py
```python
def comer(comida, eh_saudavel):
    if eh_saudavel:
        return f'Estou comendo {comida} porque quero ser saudável'
    else:
        return f'Estou comendo {comida} porque a gente só vive uma vez'


def dormir(num_horas):
    if num_horas < 6:
        return 'Estou dormindo pouco'
    elif num_horas > 8:
        return 'Estou dormindo muito'
    return 'Estou dormindo o suficiente'

```

unitarioTests.py
```python
import unittest

from unitario import comer, dormir


class UnitarioTests(unittest.TestCase):

    def test_comer_saudavel(self):
        """Testando o retorno com comida saudável"""
        self.assertEqual(
            comer('quiabo', True),
            'Estou comendo quiabo porque quero ser saudável'
        )

    def test_comer_fastfood(self):
        """Testando o retorno com comida Fast Food"""
        self.assertEqual(
            comer('pizza', eh_saudavel=False),
            'Estou comendo pizza porque a gente só vive uma vez'
        )

    def test_dormir_suficiente(self):
        """Testando o retorno dormindo o suficiente"""
        self.assertEqual(
            dormir(8),
            'Estou dormindo o suficiente'
        )

    def test_dormir_pouco(self):
        """Testando o retorno dormindo pouco"""
        self.assertEqual(
            dormir(4),
            'Estou dormindo pouco'
        )

    def test_dormir_muito(self):
        """Testando o retorno dormindo muito"""
        self.assertEqual(
            dormir(12),
            'Estou dormindo muito'
        )


if __name__ == '__main__':
    unittest.main()

```

## Antes e após Hooks
Hooks são os testes, para executar algo antes e após os testes temos dois métodos, `setUp()`que é executado antes de cada método de testes, útil para criarmos instâncias de objetos e outros dados. O método `tearDown()` é executado ao final de cada método de teste. É útil para excluir dados ou fechar conexões com bancos de dados.

Robo.py
```python
class Robo:

    def __init__(self, nome, bateria=100, habilidades=[]):
        self.__nome = nome
        self.__bateria = bateria
        self.__habilidades = habilidades

    @property
    def nome(self):
        return self.__nome

    @property
    def bateria(self):
        return self.__bateria

    @property
    def habilidades(self):
        return self.__habilidades

    def carregar(self):
        self.__bateria = 100

    def dizer_nome(self):
        if self.__bateria > 0:
            self.__bateria -= 1
            return f'BEEP BOOP BEEP BOOP, EU SOU {self.__nome.upper()}'
        return 'Bateria fraca. Por favor recarregue e tente novamente.'

    def aprender_habilidade(self, nova_habilidade, custo):
        if self.__bateria >= custo:
            self.__bateria -= custo
            self.__habilidades.append(nova_habilidade)
            return f'UAU! EU APRENDI {nova_habilidade.upper()}'
        return 'Bateria insuficiente. Por favor recarregue e tente novamente.'

```

RoboTests.py
```python
import unittest

from Robo import Robo


class RoboTests(unittest.TestCase):

    def setUp(self):
        """Provisionando objeto robô"""
        self.megaman = Robo('Mega Man', bateria=50)
        print('Executando setUp()')

    def test_carregar(self):
        """Testando se o carregamento do robô está funcionando"""
        self.megaman.carregar()
        self.assertEqual(self.megaman.bateria, 100)

    def test_dizer_nome(self):
        """Testando se o robô sabe dizer o nome"""
        self.assertEqual(self.megaman.dizer_nome(),
                         'BEEP BOOP BEEP BOOP, EU SOU MEGA MAN')
        self.assertEqual(self.megaman.bateria, 49,
                         'A bateria deveria ter descarregado para 49')

    def test_aprender_habilidade(self):
        """Testando se o robô aprende nova habilidade"""
        self.megaman.aprender_habilidade('Programar CPU', 10)
        self.assertIn('Programar CPU', self.megaman.habilidades)
        self.assertEqual(self.megaman.bateria, 40,
                         'A bateria deveria ter descarregado para 40')

    def test_aprender_habilidade_sembateria(self):
        """Testando se o robô avisa não ter bateria para aprender"""
        self.assertEqual(self.megaman.aprender_habilidade(
            'Falar Inglês', 60), 'Bateria insuficiente. Por favor recarregue e tente novamente.')

    def tearDown(self):
        del(self.megaman)
        print('Executando tearDown()')


if __name__ == '__main__':
    unittest.main()

```