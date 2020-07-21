## Tipos de dados Dinâmicos x Estáticos
No tipo de dados Dinâmico o tipo de dado é inferido no momento da execução do código, embora simplifique o ato de programar, o tipo dinâmico pode causar alguns efeitos ou erros inesperados.
Na tipagem estática, os tipos são declarados pelo programador e sua validação ocorre no momento da compilação ou interpretação. Uma variável declarada com um tipo não pode mudar para outro em tempo de execução.

## Duck Typing (Tipagem Pato)
O tipo ou classe de um objeto é menos importante do que os métodos que o definem. Ao invés de checar a classe ou tipo de dado é checada a presença (ou não) de métodos ou atributos específicos.

## Type Hinting
Python é uma linguagem dinâmica, mas implementou a partir da versão 3.5 (PEP 484) os type hints, que permitem indicar o tipo de dado.

```python
def cumprimentar(nome: str) -> str:
    return f'Olá {nome}'


def cabecalho(texto: str, alinhamento: bool = True) -> str:
    if alinhamento:
        return f"{texto.title()}\n{'-' * len(texto)}"
    else:
        return f' {texto.title()} '.center(50, '#')


print(cumprimentar('Daniel'))
print(cabecalho('daniel maglione'))
print(cabecalho('daniel maglione', False))

```

## Checagem de Tipos com MyPy
```bash
# Instalando mypy com o pip
pip install mypy

# Checando com o mypy
python3 -m mypy "/Users/daniel/python/type_hinting.py
```

## Fazendo uso de Annotations
```python
from math import pi


def circunferencia(raio: float) -> float:
    return 2 * pi * raio


raio: float = 10.0

print(circunferencia.__annotations__)
print(circunferencia(raio))
print(__annotations__)

```

##   Tipos em Comentários
É preferível usar annotations, porém quando usar os tipos em comentários não é possível usar também as annotations.
```python
from math import pi


def circunferencia(raio):
    # type: (float) -> float
    return 2 * pi * raio


raio: float = 10.0
print(circunferencia(raio))

```

## Utilizações na prática
Usando o módulo typing
```python
from typing import Dict, List, Tuple, Set

nome: List[str] = ['Daniel', 'Maglione']
versoes: Tuple[int, int, int] = (3, 7, 4)
opcoes: Dict[str, bool] = {'ar': True, 'bancos_couro': True}
valores: Set[int] = {3, 4, 5, 6}

print(nome)
print(versoes)
print(opcoes)
print(valores)
print(__annotations__)

```

Exemplo mais complexo - Cartas
```python
# encoding=utf-8
from typing import List, Tuple, Dict
from random import shuffle

# https://www.alt-codes.net/suit-cards.php
NAIPES: list = '♠ ♥ ♣ ♦'.split()
CARTAS: list = '2 3 4 5 6 7 8 9 10 J Q K A'.split()

CARTA = Tuple[str, str]
BARALHO = List[CARTA]


def criar_baralho(aleatorio: bool = False) -> BARALHO:
    """Cria um baralho com 52 cartas

    Args:
        aleatorio (bool, optional): True embaralha. Defaults to False.

    Returns:
        BARALHO: Lista de todas as cartas do baralho
    """
    baralho: BARALHO = [(naipe, carta) for carta in CARTAS for naipe in NAIPES]
    if aleatorio:
        shuffle(baralho)
    return(baralho)


def distribuir_cartas(baralho: BARALHO) -> Tuple[
        BARALHO, BARALHO, BARALHO, BARALHO
]:
    """Gerencia a mão de cartas de acordo com o baralho gerado

    Args:
        baralho (BARALHO): Baralho completo

    Returns:
        Tuple[BARALHO, BARALHO, BARALHO, BARALHO]: Tupla com baralho dividido
                                                   para 4 jogadores
    """
    return (baralho[0::4], baralho[1::4], baralho[2::4], baralho[3::4])


def jogar() -> None:
    """Mostra as cartas na mão de cada jogador"""
    cartas: BARALHO = criar_baralho(aleatorio=True)
    jogadores: List[str] = 'P1 P2 P3 P4'.split()
    maos: Dict[str, BARALHO] = {j: m for j, m in zip(
        jogadores, distribuir_cartas(cartas))}

    for jogador, cartas in maos.items():
        carta = ' '.join(f"{j}{c}" for (j, c) in cartas)
        print(f'{jogador}: {carta}')


if __name__ == '__main__':
    jogar()

```