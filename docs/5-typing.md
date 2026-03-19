# Tipos Estáticos em Python
## `typing`
- O módulo `typing` é um módulo da biblioteca padrão do Python que fornece suporte para tipagem estática. Ele inclui uma variedade de tipos e classes que podem ser usados para declarar tipos de variáveis, funções, etc. Ele é usado principalmente para fornecer dicas de tipo para ferramentas de análise estática, como linters e IDEs, mas também pode ser usado em tempo de execução para verificar tipos.

### Tipos Principais
1. `typing.Any`: Representa qualquer tipo, ou seja, pode ser usado para indicar que uma variável pode ser de qualquer tipo.
2. `typing.Union`: Representa uma união de tipos, ou seja, pode ser usado para indicar que uma variável pode ser de um tipo ou de outro.
3. `typing.Optional`: Representa um tipo opcional, ou seja, pode ser usado para indicar que uma variável pode ser de um tipo ou `None`.

### `typing.Any`
- O tipo `Any` é um tipo especial que representa qualquer tipo, ou seja, pode ser usado para indicar que uma variável pode ser de qualquer tipo. Ele é útil quando você não sabe o tipo de uma variável ou quando você quer permitir que uma variável seja de qualquer tipo. Por exemplo:
```py
from typing import Any;
JSONDict = dict[str, Any];
```
> `JSONDict` é um tipo customizado que representa um dicionário onde as chaves são strings e os valores podem ser de qualquer tipo, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que `JSONDict` é um dicionário onde as chaves são strings e os valores podem ser de qualquer tipo, o que torna o código mais legível e a evitar erros de tipo.  

### `typing.Union`
- O tipo `Union` é um tipo especial que representa uma união de tipos, ou seja, pode ser usado para indicar que uma variável pode ser de um tipo ou de outro. Ele é útil quando você quer permitir que uma variável seja de mais de um tipo. Por exemplo:
```py
from typing import Union;
def processar_dado(dado: Union[int, str]) -> None:
    if isinstance(dado, int):
        print(f"O dado é um inteiro: {dado}");
    elif isinstance(dado, str):
        print(f"O dado é uma string: {dado}");
```
> A função `processar_dado` aceita um parâmetro do tipo `Union[int, str]`, ou seja, um valor que pode ser um inteiro ou uma string, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `processar_dado` espera um parâmetro que pode ser um inteiro ou uma string, o que torna o código mais legível e a evitar erros de tipo.

### `typing.Optional`
- O tipo `Optional` é um tipo especial que representa um tipo opcional, ou seja, pode ser usado para indicar que uma variável pode ser de um tipo ou `None`. Ele é útil quando você quer permitir que uma variável seja de um tipo ou que ela possa não ter um valor. Por exemplo:
```py
from typing import Optional;
def processar_dado(dado: Optional[int]) -> None:    
    if dado is not None:
        print(f"O dado é um inteiro: {dado}");
    else:
        print("O dado é None");
```
> A função `processar_dado` aceita um parâmetro do tipo `Optional[int]`, ou seja, um valor que pode ser um inteiro ou `None`, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `processar_dado` espera um parâmetro que pode ser um inteiro ou `None`, o que torna o código mais legível e a evitar erros de tipo.

## Truques
- `Union` está disponível como `|` a partir do Python 3.10, o que torna a sintaxe mais concisa. Por exemplo:
```py
def processar_dado(dado: int | str) -> None:
    if isinstance(dado, int):
        print(f"O dado é um inteiro: {dado}");
    elif isinstance(dado, str):
        print(f"O dado é uma string: {dado}");
```
> A função `processar_dado` aceita um parâmetro do tipo `int | str`, ou seja, um valor que pode ser um inteiro ou uma string, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `processar_dado` espera um parâmetro que pode ser um inteiro ou uma string, o que torna o código mais legível e a evitar erros de tipo.
---
- `Optional` está disponível como `| None` a partir do Python 3.10, o que torna a sintaxe mais concisa. Por exemplo:
```py
def processar_dado(dado: int | None) -> None:    
    if dado is not None:
        print(f"O dado é um inteiro: {dado}");
    else:
        print("O dado é None");
```
> A função `processar_dado` aceita um parâmetro do tipo `int | None`, ou seja, um valor que pode ser um inteiro ou `None`, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `processar_dado` espera um parâmetro que pode ser um inteiro ou `None`, o que torna o código mais legível e a evitar erros de tipo.

[Próximo](./6-dicionarios-tipados.md)