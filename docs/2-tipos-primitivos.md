# Tipagem Estática em Python
## Tipos Primitivos

- Tipos Primitivos são os tipos de dados mais básicos e fundamentais em uma linguagem de programação. Eles são usados para representar valores simples, como números, texto, booleanos, etc. Em Python, os tipos primitivos mais comuns são:
1. `int` (inteiro): Representa números inteiros, como 1, 2, 3, etc.
2. `float` (ponto flutuante): Representa números decimais, como 3.14, 2.718, etc.
3. `str` (string): Representa texto, como "Olá", "Python", etc.
4. `bool` (booleano): Representa valores de verdade, como `True` e `False`.
> Outros tipos:
> - `None` (sem valor): Representa a ausência de valor ou um valor nulo.
> - `complex` (número complexo): Representa números complexos, como 1 + 2j, etc.

### Variáveis tipadas
- Em Python, você pode declarar variáveis com tipos específicos usando a sintaxe de anotação de tipo. Isso ajuda a tornar o código mais legível e a evitar erros de tipo. Por exemplo:
```py
nome: str = "Daniel";
idade: int = 30;
altura: float = 1.75;
eh_estudante: bool = True;
```

### Funções tipadas
- Você também pode declarar funções com tipos de parâmetros e tipos de retorno usando a sintaxe de anotação de tipo. Isso ajuda a garantir que as funções sejam usadas corretamente e a evitar erros de tipo. Por exemplo:
```py
def saudacao(nome: str) -> str:
    return f"Olá, {nome}!";
```
> Agora, sabemos que a função `saudacao` espera um parâmetro do tipo `str` e retorna um valor do tipo `str`, o que torna o código mais organizado e fácil de entender.

[Próximo](./3-tipos-compostos.md)