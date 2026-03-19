# Tipagem Estática em Python
## Introdução
- Assim como outras linguagens, python possui tipagem estática, mas é opcional aprendê-la, afinal, todos nós sabemos que ela é uma linguagem dinâmica, então, pra que aprender?
### Vantagens
1. Recomendações de Código
> O vscode sabe exatamente o que esperar de uma variável, ou seja, você não vai precisar adivinhar o nome de um método/atributo.  
> Exemplo: _(Nome)_
```py
nome: str = "Daniel";
nome. # replate | com o atalho de autocompletar do vscode
```

2. Previsibilidade
> O código fica mais previsível, ou seja, você tem uma ideia do que esperar de uma variável, função, etc.  
> Exemplo: _(Leitura de Dados em JSON)_
```py
# importa json pra ler dados;
import json; 
# importa Path pra ler o arquivo;
from pathlib import Path; 

# lê o arquivo e armazena os dados em uma variável, com a tipagem de inteiro;
arquivo_pontos = Path("pontos.json");
pontos: int = json.load(arquivo_pontos);

print(pontos);
```

3. Organização
> Ajuda mais a organizar o código  
> Exemplo: _(Função de Soma)_  
> Antes:
```py
def soma(a, b):
    return a + b;
```
> Não se sabe os tipos de `a` e `b`, ou seja, pode ser qualquer coisa, o que pode levar a erros.  
> Depois:
```py
def soma(a: int, b: int) -> int:
    return a + b;
```
> Agora, sabemos que `a` e `b` são inteiros, e que a função retorna um inteiro, o que torna o código mais organizado e fácil de entender.

### Desvantagens
1. Verbosidade
> O código fica mais verboso, ou seja, você precisa escrever mais código para definir os tipos, o que pode ser cansativo e demorado.  
> Exemplo: _(Caixa de Itens)_
```py
from typing import TypedDict;
class Caixa[T](TypedDict):
    nome: str;
    valores: list[T];

def criar_caixa[T](nome: str, valores: list[T]) -> Caixa[T]:
    return {"nome": nome, "valores": valores};
```

2. Flexibilidade
> O código fica menos flexível, ou seja, você precisa definir os tipos, o que pode limitar a forma como você escreve o código, e pode ser difícil de lidar com tipos dinâmicos.  
> Exemplo: _(Função de Soma)_
```py
def soma(a: int, b: int) -> int:
    return a + b;
```
> Agora, a função `soma` só aceita inteiros, o que pode ser um problema se você quiser somar floats, ou até mesmo strings, o que torna o código menos flexível.

[Próximo](./2-tipos-primitivos.md)