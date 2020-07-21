## Classes
São modelos dos objetos do mundo real representados computacionalmente.

Por convenção classes em Python iniciam com letras maiúsculas e se for nome composto as iniciais devem ser maiúsculas (Pascal Case). As classes internas do Python são feitas em letras minúsculas.

```python
class Lampada:
    pass

class ContaCorrente:
    pass

class Produto:
    pass
```

## Atributos
Representam as características do objeto, pelos atributos representamos computacionalmente os estados de um objeto. Em Python, ficou estabelecido que todos os atributos da classe são públicos. Caso seja necessário criar um atributo privado, colocar duplo underline no início do nome do atributo. Isso é apenas uma convenção, o Python não vai impedir um acesso direto aos atributos privados, eles ficarão disponíveis com `_Nome da classe__Atributo` (Name Mangling).

Em Python divide-se os atributos em 3 tipos:
* Atributos de Instância - São atributos declarados dentro do método construtor, ao criarmos instancias/objetos todas as instâncias terão esses atributos.
* Atributos de Classe - São atributos que são declarados diretamente na classe, fora do construtor. Geralmente já inicializamos um valor e esse valor é compartilhado entre todas as instâncias da classe, todas as instâncias terão o mesmo valor para este atributo. São equivalentes a atributos estáticos de outras linguagens.
* Atributos Dinâmicos - É um atributo de instância que pode ser criado em tempo de execução. O atributo dinâmico será exclusivo da instância que o criou.

```python
# Classe com atributos de instância públicos
class Produto:
    # Atributo de classe
    imposto = 1.05  # 0.05% de imposto
    contador = 0

    def __init__(self, nome, descricao, valor):
        # Atributos de instância
        self.id = Produto.contador + 1
        self.nome = nome
        self.descricao = descricao
        self.valor = (valor * Produto.imposto)
        Produto.contador = self.id


# Classe com atributos sinalizados como privados
class Acesso:
    def __init__(self, email, senha):
        self.__email = email
        self.__senha = senha


p1 = Produto('PS4', 'Playstation 4', 2000.00)
p2 = Produto('XBOX', 'XBox One', 2300.00)
print(Produto.imposto)
print(p1.id)
print(p1.valor)
print(p2.id)
print(p2.valor)

# Criando um atributo dinâmico em tempo de execução - PROCURAR NÃO USAR
p1.peso = '5 kg'
print(p1.peso)
print(p1.__dict__)
print(p2.__dict__)
# p2 - AttributeError: 'Produto' object has no attribute 'peso'
print(p2.peso)
# Também é possível remover atributos dinamicamente
del p2.descricao
print(p2.__dict__)


acesso = Acesso('teste@gmail.com', 'abc123')
# Apenas didático - NÃO USAR dessa forma
print(acesso._Acesso__senha)

```

## Métodos
Representam os comportamentos do objeto, as ações que este objeto pode realizar no sistema. 

O método dunder init  `__init` é um método especial chamado de construtor, sua função é construir o objeto a partir da classe.
Os métodos dunder são conhecidos como “métodos mágicos”.

Dividimos os métodos em 2 grupos:
* Métodos de instância - disponíveis em cada instância.
* Métodos de classe - equivalente a métodos estáticos de outras linguagens. Ficam disponíveis na classe.
* Método estático - método estático que não tem acesso à classe

```python
from passlib.hash import pbkdf2_sha256 as crypt


class Produto:
    contador = 0

    def __init__(self, nome, descricao, valor):
        self.__id = Produto.contador + 1
        self.__nome = nome
        self.__descricao = descricao
        self.__valor = valor

        Produto.contador = self.__id

    def desconto(self, porcentagem):
        """Método de instância - Retorna o valor do produto com desconto"""
        return(self.__valor * (100 - porcentagem)) / 100


class Usuario:
    contador = 0

    @classmethod
    def conta_usuarios(cls):
        """Método de classe - precisa decorar com @classmethod"""
        print(f'Temos {cls.contador} usuários no sistema')

    @staticmethod
    def definicao():
        return 'UXR344'

    def __init__(self, nome, sobrenome, email, senha):
        self.__id = Usuario.contador + 1
        self.__nome = nome
        self.__sobrenome = sobrenome
        self.__email = email
        self.__usuario = self.__gera_usuario()
        self.__senha = crypt.hash(senha, rounds=200000, salt_size=16)
        Usuario.contador = self.__id

    # É possível, mas NÃO É RECOMENDADO nomear um método dessa forma (dunder)
    def __correr__(self, metros):
        print(f'{self.__nome} está correndo {metros} metros')

    # Método privado
    def __gera_usuario(self):
        return self.__email.split('@')[0]

    def nome_completo(self):
        return(f'{self.__nome} {self.__sobrenome}'.title())

    def checa_senha(self, senha):
        if crypt.verify(senha, self.__senha):
            return True
        return False

    def get_hash(self):
        return self.__senha


p1 = Produto('PS4', 'Playstation 4', 2000.00)
print(p1.desconto(10))
# Forma possível mas não usual
print(Produto.desconto(p1, 10))

u1 = Usuario('daniel', 'maglione', 'daniel@maglione.com.br', 'abc123')
print(u1.nome_completo())
print(u1.get_hash())
print(u1.checa_senha('cba321'))
print(u1.checa_senha('abc123'))

u2 = Usuario('foo', 'bar', 'foo@gmail.com', '122345')

print(Usuario.conta_usuarios())

print(u1.__dict__)
print(u2.__dict__)

```

## Objetos
São instâncias da classe. Após o mapeamento do objeto do mundo real para sua representação computacional podemos criar quantos objetos forem necessários. São variáveis do tipo definido na classe.

```python

class Lampada:
    def __init__(self, cor, voltagem, luminosidade):
        self.__cor = cor
        self.__voltagem = voltagem
        self.__luminosidade = luminosidade
        self.__ligada = False

    def checa_lampada(self):
        return self.__ligada

    def ligar_desligar(self):
        self.__ligada = not self.__ligada


class Cliente:
    def __init__(self, nome, cpf):
        self.__nome = nome
        self.__cpf = cpf

    def get_nome(self):
        return self.__nome


class ContaCorrente:
    contador = 4999

    def __init__(self, limite, saldo, cliente):
        self.__numero = ContaCorrente.contador + 1
        self.__limite = limite
        self.__saldo = saldo
        self.__cliente = cliente
        ContaCorrente.contador = self.__numero

    def mostra_cliente(self):
        print(f'O cliente é {self.__cliente.get_nome()}')


class Usuario:
    def __init__(self, nome, sobrenome, email, senha):
        self.__nome = nome
        self.__sobrenome = sobrenome
        self.__email = email
        self.__senha = senha


# Instâncias ou objetos
lamp1 = Lampada('branca', 110, 60)
user1 = Usuario('daniel', 'maglione', 'daniel@maglione.com.br', 'abc123')

# Testando métodos
print(lamp1.checa_lampada())
lamp1.ligar_desligar()
print(lamp1.checa_lampada())

# Objeto dentro de objeto
cli1 = Cliente('Daniel Maglione', '123123123-99')
cc1 = ContaCorrente(5000, 20000, cli1)
cc1.mostra_cliente()

```

## Abstração e Encapsulamento
O grande objetivo da POO é encapsular nosso código dentro de um grupo lógico e hierárquico utilizando classes.
Abstração em POO é o ato de expor apenas os dados relevantes de uma classe escondendo atributos e métodos privados do usuário.

```python
class Conta:
    contador = 400

    def __init__(self, titular, saldo, limite):
        self.__numero = Conta.contador
        self.__titular = titular
        self.__saldo = saldo
        self.__limite = limite
        Conta.contador += 1

    def extrato(self):
        print(
            f'Saldo de {self.__saldo} do titular {self.__titular} com limite de {self.__limite}')

    def depositar(self, valor):
        self.__saldo += abs(valor)

    def sacar(self, valor):
        if valor <= self.__saldo + self.__limite:
            self.__saldo -= abs(valor)
        else:
            print('Saldo insuficiente')


conta1 = Conta('Daniel', 150.00, 1500.00)
print(conta1.__dict__)
conta1.extrato()
conta1.depositar(150.00)
conta1.extrato()
conta1.sacar(200.00)
conta1.extrato()
conta1.sacar(1600.00)
conta1.extrato()

```

## Herança e Polimorfismo
Herança permite reaproveitar código através da extensão de classes. A partir de uma classe existente entendemos outra classe que passa a herdar atributos e métodos da classe herdada.

**Pergunta:** Existe alguma entidade genérica o suficiente para encapsular os atributos e métodos comuns às outras entidades?

```python
class Pessoa:
    """Pessoa é a classe base - Super Classe - referenciar por super()"""

    def __init__(self, nome, sobrenome, cpf):
        self.__nome = nome
        self.__sobrenome = sobrenome
        self.__cpf = cpf

    def nome_completo(self):
        return f'{self.__nome} {self.__sobrenome}'.title()


class Cliente(Pessoa):
    """Cliente herda de pessoa"""

    def __init__(self, nome, sobrenome, cpf, renda):
        super().__init__(nome, sobrenome, cpf)
        self.__renda = renda


class Funcionario(Pessoa):
    """Funcionário herda de pessoa"""

    def __init__(self, nome, sobrenome, cpf, matricula):
        super().__init__(nome, sobrenome, cpf)
        self.__matricula = matricula

    def nome_completo(self):
        """Method Override"""
        return f'Olá funcionário {super().nome_completo()} - sua matrícula é {self.__matricula}'


cliente1 = Cliente('daniel', 'maglione', '123.456.789-00', 10000.00)
funcionario1 = Funcionario('daniel', 'maglione', '123.456.789-00', '22333')

print(cliente1.__dict__)
print(funcionario1.__dict__)
print(cliente1.nome_completo())
print(funcionario1.nome_completo())

```

## Propriedades
Código original emulando getters e setters - não é o melhor para Python
```python
class Conta:
    contador = 0

    def __init__(self, titular, saldo, limite):
        self.__numero = Conta.contador + 1
        self.__titular = titular
        self.__saldo = saldo
        self.__limite = limite
        Conta.contador += 1

    def get_numero(self):
        return self.__numero

    def get_titular(self):
        return self.__titular

    def get_saldo(self):
        return self.__saldo

    def get_limite(self):
        return self.__limite

    def set_limite(self, limite):
        self.__limite = limite

    def extrato(self):
        return f'Saldo de {self.__saldo} do cliente {self.__titular}'

    def depositar(self, valor):
        self.__saldo += valor

    def sacar(self, valor):
        self.__saldo -= valor

    def transferir(self, valor, destino):
        self.sacar(valor)
        destino.depositar(valor)


conta1 = Conta('Daniel', 3000, 5000)
conta2 = Conta('Ana Clara', 2000, 4000)

print(conta1.extrato())
print(conta2.extrato())
print(conta1.get_saldo() + conta2.get_saldo())
conta2.set_limite(5000)

```

Refatorado para uso de Properties

```python
class Conta:
    contador = 0

    def __init__(self, titular, saldo, limite):
        self.__numero = Conta.contador + 1
        self.__titular = titular
        self.__saldo = saldo
        self.__limite = limite
        Conta.contador += 1

    @property
    def titular(self):
        return self.__titular

    @property
    def saldo(self):
        return self.__saldo

    @property
    def limite(self):
        return self.__limite

    @limite.setter
    def limite(self, novo_limite):
        self.__limite = novo_limite

    def extrato(self):
        return f'Saldo de {self.__saldo} do cliente {self.__titular} - limite {self.__limite}'

    def depositar(self, valor):
        self.__saldo += valor

    def sacar(self, valor):
        self.__saldo -= valor

    def transferir(self, valor, destino):
        self.sacar(valor)
        destino.depositar(valor)

    @property
    def saldo_limite(self):
        return self.__saldo + self.__limite


conta1 = Conta('Daniel', 3000, 5000)
conta2 = Conta('Ana Clara', 2000, 4000)

print(conta1.extrato())
print(conta2.extrato())
print(conta1.saldo + conta2.saldo)
conta2.limite = 5000
print(conta2.extrato())
print(conta1.saldo_limite)

```

## Herança Múltipla
Herança múltipla é a capacidade de uma classe herdar de múltiplas classes, fazendo com que a subclasse herde todos os atributos e métodos de todas as classes herdadas. Pode ser feita por multiderivação direta ou indireta.

```python
class Base1:
    pass


class Base2:
    pass


class Base3:
    pass


class MultiDerivadaDireta(Base1, Base2, Base3):
    pass


class Base1Ind:
    pass


class Base2Ind(Base1Ind):
    pass


class Base3Ind(Base2Ind):
    pass


class MultiDerivadaIndireta(Base3Ind):
    pass

```

Exemplo real:

```python
class Animal:
    def __init__(self, nome):
        self.__nome = nome

    def cumprimentar(self):
        return f'Eu sou {self.__nome}'


class Aquatico(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def nadar(self):
        return f'{self._Animal__nome} está nadando'

    def cumprimentar(self):
        return f'Eu sou {self._Animal__nome} do mar.'


class Terrestre(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def andar(self):
        return f'{self._Animal__nome} está andando'

    def cumprimentar(self):
        return f'Eu sou {self._Animal__nome} da terra.'


class Pinguim(Terrestre, Aquatico):
    def __init__(self, nome):
        super().__init__(nome)


baleia = Aquatico('Willie')
print(baleia.nadar())
print(baleia.cumprimentar())

tatu = Terrestre('Xim')
print(tatu.andar())
print(tatu.cumprimentar())

tux = Pinguim('Tux')
print(tux.nadar())
print(tux.andar())
# Method Resolution Order - MRO
print(tux.cumprimentar())

print(f'Tux é instância de Pinguim? {isinstance(tux, Pinguim)}')
print(f'Tux é instância de Aquatico? {isinstance(tux, Aquatico)}')
print(f'Tux é instância de Terrestre? {isinstance(tux, Terrestre)}')
print(f'Tux é instância de Animal? {isinstance(tux, Animal)}')
print(f'Tux é instância de object? {isinstance(tux, object)}')

```

## MRO - Method Resolution Order
É a ordem de execução dos métodos que determina qual dos métodos será executado no caso de uma herança múltipla com método comum em ambas as classes.

```python
class Animal:
    def __init__(self, nome):
        self.__nome = nome

    def cumprimentar(self):
        return f'Eu sou {self.__nome}'


class Aquatico(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def cumprimentar(self):
        return f'Eu sou {self._Animal__nome} do mar.'


class Terrestre(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def cumprimentar(self):
        return f'Eu sou {self._Animal__nome} da terra.'


class Pinguim(Terrestre, Aquatico):
    def __init__(self, nome):
        super().__init__(nome)


# Três formas de determinar a MRO
print(Pinguim.__mro__)
print(Pinguim.mro())
help(Pinguim)

```

## Polimorfismo
Objetos que podem se comportar de modos diferentes, dependendo da utilização. Quando re-implementamos um método da super classe nas sub classes estamos alterando o comportamento do objeto através da sobrescrita de métodos (metido overriding).

```python
class Animal:
    def __init__(self, nome):
        self.__nome = nome

    def falar(self):
        raise NotImplementedError(
            'A classe filha precisa implementar este método')

    def comer(self):
        print(f'{self.__nome} está comendo...')


class Cachorro(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def falar(self):
        print(f'{self._Animal__nome} fala au au')


class Gato(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def falar(self):
        print(f'{self._Animal__nome} fala miau')


class Rato(Animal):
    def __init__(self, nome):
        super().__init__(nome)

    def falar(self):
        print(f'{self._Animal__nome} fala algo...')


felix = Gato('Felix')
felix.comer()
felix.falar()

pluto = Cachorro('Pluto')
pluto.comer()
pluto.falar()

mickey = Rato('Mickey')
mickey.comer()
mickey.falar()

```

## Métodos Mágicos
São todos os métodos que utilizam dunder (double underscore), exemplo `__init__()`

```python
class Livro:
    def __init__(self, titulo, autor, paginas):
        self.titulo = titulo
        self.autor = autor
        self.paginas = paginas

    # __repr__ = Representação do objeto
    def __repr__(self):
        return f'__repr__: {self.titulo} escrito por {self.autor}'

    # __str__ = Serialização do objeto para string
    # tem preferência sobre o __repr__
    def __str__(self):
        return f'__str__: {self.titulo} escrito por {self.autor}'

    # Define o tamanho do objeto, nesse caso será o número de páginas
    def __len__(self):
        return self.paginas

    # Ação no caso de exclusão do objeto
    def __del__(self):
        print('Um objeto do tipo livro foi excluído')

    # Sobrecarga de operador adição (+)
    def __add__(self, other):
        return f'{self.titulo} + {other.titulo}'

    # Sobrecarga de operador multiplicação (*)
    def __mul__(self, other):
        if isinstance(other, int):
            return self.paginas * other
        else:
            print('Impossivel multiplicar')


livro1 = Livro('Python Rocks', 'Geek University', 400)
livro2 = Livro('Inteligência Artificial com Python', 'Geek University', 350)

print(livro1)
print(livro2)
print(len(livro1))
print(livro1 + livro2)
print(livro1 * 10)
print(livro1 * livro2)

```