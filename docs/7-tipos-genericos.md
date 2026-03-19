# Tipagem Estática em Python
## Tipos Genéricos

- O módulo `typing` também fornece suporte para tipos genéricos, que permitem criar tipos personalizados que podem ser usados com diferentes tipos de dados. Isso é útil para criar estruturas de dados flexíveis e reutilizáveis. Por exemplo:
```py
from typing import TypeVar, Generic;
T = TypeVar('T');
class Caixa(Generic[T]):
    def __init__(self, valor: T) -> None:
        self.valor = valor;
```
> A classe `Caixa` é um tipo genérico que pode ser usado com diferentes tipos de dados, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a classe `Caixa` é um tipo genérico que pode ser usado com diferentes tipos de dados, o que torna o código mais legível e a evitar erros de tipo.

- `TypeVar` é uma função que cria um tipo genérico, que pode ser usado para criar tipos personalizados que podem ser usados com diferentes tipos de dados. Ele é útil para criar estruturas de dados flexíveis e reutilizáveis, o que torna o código mais organizado e fácil de entender.

- `Generic` é uma classe base que pode ser usada para criar tipos genéricos personalizados. Ele é útil para definir a estrutura de um tipo genérico e os tipos de dados que ele pode aceitar, o que torna o código mais organizado e fácil de entender.

## Truques
- A partir do Python 3.12 foi introduzida a sintaxe de tipos genéricos usando colchetes, o que torna a sintaxe mais concisa(isso vale pra funções também). Por exemplo:
```py
class Caixa[T]():
    def __init__(self, valor: T) -> None:
        self.valor = valor;
```
> A classe `Caixa` é um tipo genérico que pode ser usado com diferentes tipos de dados, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a classe `Caixa` é um tipo genérico que pode ser usado com diferentes tipos de dados, o que torna o código mais legível e a evitar erros de tipo.

```py
def somar[T: int | float](a: T, b: T) -> T:
    return a + b;
```
> A função `somar` é uma função genérica que pode ser usada com diferentes tipos de dados, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `somar` é uma função genérica que pode ser usada com diferentes tipos de dados, o que torna o código mais legível e a evitar erros de tipo.

[Próximo](./8-tipos-literais.md)