# Tipagem Estática em Python
## Dicionários Tipados
- O módulo `typing` também fornece suporte para dicionários tipados, que permitem especificar os tipos das chaves e dos valores em um dicionário. Isso é útil para garantir que os dicionários sejam usados de maneira consistente e para evitar erros de tipo. Por exemplo:
```py
from typing import TypedDict;

class Pessoa(TypedDict):
    nome: str;
    idade: int;
    email: str;
```
> A classe `Pessoa` é um `TypedDict` que define um dicionário com chaves `nome`, `idade` e `email`, onde `nome` é uma string, `idade` é um inteiro e `email` é uma string, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que um dicionário do tipo `Pessoa` deve conter as chaves `nome`, `idade` e `email`, onde `nome` é uma string, `idade` é um inteiro e `email` é uma string, o que torna o código mais legível e a evitar erros de tipo.

- `TypedDict` é uma classe base que pode ser usada para criar dicionários tipados personalizados. Ele é útil para definir a estrutura de um dicionário e os tipos das chaves e dos valores, o que torna o código mais organizado e fácil de entender.

- Podemos usar o exemplo anterior pra usar no banco de dados:
```py
# ... #
banco_de_dados: list[Pessoa] = [];
```
> `banco_de_dados` é uma lista de dicionários do tipo `Pessoa`, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que `banco_de_dados` é uma lista de dicionários do tipo `Pessoa`, o que torna o código mais legível e a evitar erros de tipo.

[Próximo](./7-tipos-genericos.md)