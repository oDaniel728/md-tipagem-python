# Tipagem Estática em Python
## Tipos Customizados

- Tipos Customizados são tipos de dados, mas guardados em variáveis.

Onde:
```py
var: T = value;
```
Agora será:
```py
var = T;
```
> Sendo `T` o tipo de dado, e `var` a variável que guarda esse tipo de dado.

## Exemplos
```py
Vector2i = tuple[int, int];
```
> `Vector2i` é uma variável que guarda o tipo `tuple[int, int]`, ou seja, um tipo de dado que representa uma tupla de dois inteiros, como `(10, 20)`, etc.
```py
posicao: Vector2i = (10, 20);
```
> `posicao` é uma variável do tipo `Vector2i`, ou seja, uma tupla de dois inteiros, e é inicializada com o valor `(10, 20)`, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que `posicao` é uma tupla de dois inteiros, o que torna o código mais legível e a evitar erros de tipo.  
> `Vector2i` é um tipo customizado, ou seja, um tipo de dado que é definido por uma variável, e pode ser usado para representar um tipo de dado específico, como uma tupla de dois inteiros, etc.
---
```py
Vector3f = tuple[float, float, float];
```
> `Vector3f` é uma variável que guarda o tipo `tuple[float, float, float]`, ou seja, um tipo de dado que representa uma tupla de três floats, como `(1.0, 2.0, 3.0)`, etc.
```py
posicao: Vector3f = (1.0, 2.0, 3.0);
```
> `posicao` é uma variável do tipo `Vector3f`, ou seja, uma tupla de três floats, e é inicializada com o valor `(1.0, 2.0, 3.0)`, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que `posicao` é uma tupla de três floats, o que torna o código mais legível e a evitar erros de tipo.  
> `Vector3f` é um tipo customizado, ou seja, um tipo de dado que é definido por uma variável, e pode ser usado para representar um tipo de dado específico, como uma tupla de três floats, etc.
---
```py
def criar_vector2i(x: int, y: int) -> Vector2i:
    return (x, y);
```
> `criar_vector2i` é uma função que recebe dois parâmetros do tipo `int`, e retorna um valor do tipo `Vector2i`, ou seja, uma tupla de dois inteiros, o que torna o código mais organizado e fácil de entender.  
> Agora, sabemos que a função `criar_vector2i` espera dois parâmetros do tipo `int` e retorna um valor do tipo `Vector2i`, o que torna o código mais legível e a evitar erros de tipo.  
> `Vector2i` é um tipo customizado, ou seja, um tipo de dado que é definido por uma variável, e pode ser usado para representar um tipo de dado específico, como uma tupla de dois inteiros, etc.

[Próximo](./5-typing.md)