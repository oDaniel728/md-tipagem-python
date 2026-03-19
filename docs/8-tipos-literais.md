# Tipagem Estática em Python
## Tipos literais

- O módulo `typing` também fornece suporte para tipos literais, que permitem especificar valores literais específicos como tipos. Isso é útil para garantir que as variáveis sejam usadas de maneira consistente e para evitar erros de tipo. Por exemplo:
```py
from typing import Literal

cor = Literal['vermelho', 'verde', 'azul'];

```
> A variável `cor` é do tipo `Literal['vermelho', 'verde', 'azul']`, o que significa que ela só pode assumir os valores literais 'vermelho', 'verde' ou 'azul', o que torna o código mais organizado e fácil de entender. (Isso é util pra manter previsibilidade no código, afinal, a IDE recomenda os valores literais disponíveis nas condições por exemplo).

- `Literal` é uma função que cria um tipo literal, que pode ser usado para especificar valores literais específicos como tipos. Ele é útil para garantir que as variáveis sejam usadas de maneira consistente e para evitar erros de tipo, o que torna o código mais organizado e fácil de entender.

## Exemplos
```py
Cor = Literal['vermelho', 'verde', 'azul'];
def pintar(cor: Cor) -> None:
    print(f"Pintando de {cor}");
```
> A função `pintar` aceita um parâmetro do tipo `Cor`, ou seja, um valor que pode ser 'vermelho', 'verde' ou 'azul', o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `pintar` espera um parâmetro que pode ser 'vermelho', 'verde' ou 'azul', o que torna o código mais legível e a evitar erros de tipo.
---
```py
Logico = bool | Literal["true", "false"] | int;
def processar_logico(valor: Logico) -> None:
    if isinstance(valor, bool):
        print(f"O valor é um booleano: {valor}");
    elif isinstance(valor, int):
        print(f"O valor é um inteiro: {valor}");
    elif valor in ("true", "false"):
        print(f"O valor é uma string literal: {valor}");
```
> A função `processar_logico` aceita um parâmetro do tipo `Logico`, ou seja, um valor que pode ser um booleano, um inteiro ou uma string literal 'true' ou 'false', o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `processar_logico` espera um parâmetro que pode ser um booleano, um inteiro ou uma string literal 'true' ou 'false', o que torna o código mais legível e a evitar erros de tipo.

[Próximo](./9-tipos-callable.md)