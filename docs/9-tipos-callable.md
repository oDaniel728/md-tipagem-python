# Tipagem Estática em Python
## Tipos `Callable`

- O módulo `typing` também fornece suporte para tipos `Callable`, que permitem especificar tipos de funções e métodos. Isso é útil para garantir que as funções sejam usadas de maneira consistente e para evitar erros de tipo. Por exemplo:
```py
from typing import Callable

def operacao(
    func: Callable[[int, int], int],
    a: int,
    b: int
) -> int:
    return func(a, b);
```
> A função `operacao` aceita um parâmetro `func` do tipo `Callable[[int, int], int]`, o que significa que ele deve ser uma função que aceita dois parâmetros do tipo `int` e retorna um valor do tipo `int`, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `operacao` espera um parâmetro `func` que deve ser uma função que aceita dois parâmetros do tipo `int` e retorna um valor do tipo `int`, o que torna o código mais legível e a evitar erros de tipo.
---
```py
def somar(a: int, b: int) -> int:
    return a + b;

resultado = operacao(somar, 3, 5);
print(resultado);  # Saída: 8
```