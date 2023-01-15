Bem vindo ao tutorial básico em Ruby. 
O Ruby criado por Yakihito Yamamoto buscava disponibilizar uma linguagem prática, que facilitasse a vida do programador. Conhecida como o melhor amigo do desenvolvedor, Ruby é uma linguagem de programação rápida e fácil que segue convenções de padrões, fácil de incluir mudanças, altamente documentada com uma gigantesca comunidade ativa, altamente documentado, fácil de ler, orientada a testes e open source, ufa. 

Ruby é uma linguagem interpretada, multiparadigma, dinâmica, open source, simples, produtiva, elegante e de fácil leitura e escrita. No Ruby as bibliotecas são nomeadas Gems ou 'gemas' em português e alimentadas pela comunidade, proporcionam um desenvolvimento de busca facilitada pela peça de código buscada pelos desenvolvedores. 

A seguir trabalharemos lições rápidas demonstrando a sintaxe básica de Ruby. Utilizando a máquina virtual que foi ensinado nos tutoriais anteriores, faremos uso Interactive Ruby Shell - IRB, um interpretador de funções ruby dentro do terminal.
com a máquina virtual iniciada e acessada por ssh basta digitar o comando

`irb`

e pressionar enter e pronto. estamos no interpretador de códigos Ruby, dispensando a necessidade de criação, compilação e execução para códigos de teste. Basta digitar e o interpretador executará código Ruby imediatamente.

## Declarando Variáveis
Como Python, Ruby é uma linguagem fortemente e dinâmicamente tipada. Dessa forma não é necessário declaração de tipo de variável. 

ex:
```
x = 1
y = 2.3
z = "Ruby é top"
```
### Verificando o tipo de uma variável
Basta utilizar o método .class presente em todas as variáveis.
ex:
```
x.class 
z.class

Saídas:
Integer
String
```

