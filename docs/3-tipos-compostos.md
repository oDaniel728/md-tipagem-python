# Tipagem Estática em Python
## Tipos Compostos
- Tipos Compostos são tipos de dados que podem conter outros tipos de dados, ou seja, eles são formados por outros tipos. Em Python, os tipos compostos mais comuns são:
1. `list` (lista): Representa uma coleção ordenada de elementos, que podem ser de tipos diferentes, como `[1, "Olá", True]`.
2. `tuple` (tupla): Representa uma coleção ordenada de elementos, que podem ser de tipos diferentes, mas é imutável, ou seja, não pode ser alterada depois de criada, como `(1, "Olá", True)`.
3. `dict` (dicionário): Representa uma coleção de pares chave-valor, onde cada chave é única, como `{"nome": "Daniel", "idade": 30}`.
4. `set` (conjunto): Representa uma coleção de elementos únicos e não ordenados, como `{1, 2, 3}`.
> Outros tipos compostos:
> - `frozenset` (conjunto congelado): Representa um conjunto imutável, ou seja, não pode ser alterado depois de criado.
> - `bytes` (bytes): Representa uma sequência de bytes, usada para armazenar dados binários, como arquivos, imagens, etc.

> Não vou ensinar como usar essas classes/tipos, pois o foco do documento é a tipagem, então, vou ensinar como usar a tipagem com esses tipos compostos, ou seja, como declarar variáveis e funções com esses tipos compostos usando a sintaxe de anotação de tipo.

### `list[T]`
- A `list` é um tipo composto que representa uma coleção ordenada de elementos, que podem ser de tipos diferentes. Ela é mutável, ou seja, pode ser alterada depois de criada. Por exemplo:
```py
numeros: list[int] = [1, 2, 3, 4, 5];
nomes: list[str] = ["Alice", "Bob", "Charlie"];
```
> `list[T]` é uma anotação de tipo que indica que a lista contém elementos do tipo `T`, onde `T` pode ser qualquer tipo, como `int`, `str`, etc. Isso ajuda a tornar o código mais legível e a evitar erros de tipo.  
> `list[str]` lista de strings.  
> `list[int]` lista de inteiros. etc.  

### `tuple[T1, T2, ...]`
- A `tuple` é um tipo composto que representa uma coleção ordenada e contada de elementos, que podem ser de tipos diferentes, mas é imutável, ou seja, não pode ser alterada depois de criada. Por exemplo:
```py
pessoa: tuple[str, int] = ("Daniel", 30);
posicao: tuple[int, int] = (10, 20);
pessoas: list[tuple[str, int]] = [
    ("Alice", 25),
    ("Bob", 28),
    ("Charlie", 22)
];
```
> `tuple[T1, T2, ...]` é uma anotação de tipo que indica que a tupla contém elementos dos tipos `T1`, `T2`, etc., onde cada `T` pode ser qualquer tipo, como `str`, `int`, etc. Isso ajuda a tornar o código mais legível e a evitar erros de tipo.  
> `tuple[str, int]` tupla de string e inteiro. etc.  
> `tuple[str, ...]` tupla de string ilimitado etc.

### `dict[K, V]`
- O `dict` é um tipo composto que representa uma coleção de pares chave-valor, onde cada chave é única. Ele é mutável, ou seja, pode ser alterado depois de criado. Por exemplo:
```py
pessoa: dict[str, int] = {
    "nome": "Daniel", 
    "idade": 30
};
posicoes: dict[str, tuple[int, int]] = {
    "Alice": (10, 20),
    "Bob": (30, 40),
    "Charlie": (50, 60)
};
```
> `dict[K, V]` é uma anotação de tipo que indica que o dicionário contém chaves do tipo `K` e valores do tipo `V`, onde `K` e `V` podem ser qualquer tipo, como `str`, `int`, etc. Isso ajuda a tornar o código mais legível e a evitar erros de tipo.  
> `dict[str, int]` dicionário de string e inteiro. etc.

### `set[T]`
- O `set` é um tipo composto que representa uma coleção de elementos únicos e não ordenados. Ele é mutável, ou seja, pode ser alterado depois de criado. Por exemplo:
```py
numeros: set[int] = {1, 2, 3, 4, 5};
nomes: set[str] = {"Alice", "Bob", "Charlie"};
```
> `set[T]` é uma anotação de tipo que indica que o conjunto contém elementos do tipo `T`, onde `T` pode ser qualquer tipo, como `int`, `str`, etc. Isso ajuda a tornar o código mais legível e a evitar erros de tipo.

## Exemplos
```py
idades: dict[str, int] = {};
def adicionar(nome: str, idade: int) -> None:
    idades[nome] = idade;
```
> O exemplo acima mostra como usar a tipagem com um dicionário, onde `idades` é um dicionário que mapeia nomes (strings) para idades (inteiros), e a função `adicionar` recebe um nome e uma idade, e adiciona essa informação ao dicionário `idades`.

[Próximo](./4-tipos-genericos.md)