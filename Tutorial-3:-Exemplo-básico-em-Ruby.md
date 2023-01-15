Bem vindo ao tutorial básico em Ruby. 
O Ruby criado por Yakihito Yamamoto buscava disponibilizar uma linguagem prática, que facilitasse a vida do programador. Conhecida como o melhor amigo do desenvolvedor, Ruby é uma linguagem de programação rápida e fácil que segue convenções de padrões, fácil de incluir mudanças, altamente documentada com uma gigantesca comunidade ativa, altamente documentado, fácil de ler, orientada a testes e open source, ufa. 

Ruby é uma linguagem interpretada, multiparadigma, dinâmica, open source, simples, produtiva, elegante e de fácil leitura e escrita. No Ruby as bibliotecas são nomeadas Gems ou 'gemas' em português e alimentadas pela comunidade, proporcionam um desenvolvimento de busca facilitada pela peça de código buscada pelos desenvolvedores. 

Nesse link está disponível um tutorial em vídeo por Thiago Brito: https://www.youtube.com/watch?v=CN13o1qSuYc

A seguir trabalharemos lições rápidas demonstrando a sintaxe básica de Ruby. Utilizando a máquina virtual que foi ensinado nos tutoriais anteriores, faremos uso Interactive Ruby Shell - IRB, um interpretador de funções ruby dentro do terminal.
com a máquina virtual iniciada e acessada por ssh basta digitar o comando

`irb`

e pressionar enter e pronto. estamos no interpretador de códigos Ruby, dispensando a necessidade de criação, compilação e execução para códigos de teste. Basta digitar e o interpretador executará código Ruby imediatamente.

## Ruby é uma linguagem identada
Portanto, não há uso de chaves '{}' para a delimitação de trechos de código. Estas são feitas, assim como em Python, por meio dos espaçamentos entre as linhas.
## As declarações não finalizam com ';'
O "\n" é considerado como o fim de uma declaração de linha de código.
## Parênteses não são obrigatórios
Na realidade são dispensáveis, mas caso o desenvolvedor deseje, pode utilizar conforme o uso nas outras linguagens.
## Todos os tipos extendem a classe Object
Isso implica que todos os tipos em Ruby são objetos, portanto possuem métodos implementados dentro deles e podem ser instanciados como objetos com o uso da palavra reservada '.new' além de outras implicações como ser possível adicionar vários tipos diferentes na mesma coleção, como String, Integer e etc.
## Constantes são declaradas completamente capitalizadas
Para uma variável ser reconhecida como constante, todas as letras de seu nome devem ser maiúsculas na declaração.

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

## Escrevendo na tela

Possuímos dois comandos: o clássico 

`print "texto"`

e

`puts "texto"`

A diferença entre ambos é que o puts adiciona automaticamente a quebra de linha (\n) ao final do texto, antes do próximo texto a ser exibido.

## Cast
Para transformar variáveis de um tipo em outro para realizar operações sem a necessidade da criação de outra variável há a opção do cast, trata-se de uma conversão temporária, a não ser que haja um salvamento do valor da variável do cast.

```
x = 1
y = 2.3

x = x.to_s
y = y.to_i 

x.class 
z.class

Saídas:
String
Integer
```

## Estruturas Condicionais

if <condição>
 <instruções>
end

### Estrutura Condicional Ternária
Serve com o propósito de encurtar a estrutura de ifs mais simples.

<condição>?(<instruções se verdeira>):(<instruções se falsa>)

### Operadores de Comparação

> >= < <= == != 

### Operadores Aritméticos

+ - * / ** %

## Estruturas de repetição

while <condição> do
 <instruções>
end

### Iterando
<coleção>.each do |<nome qualquer>|
 <instrucoes com a <nome qualquer>
end

## Coleções

### Vetores/Arrays
Como em outras linguagens
`v = [1,"abc", 1.5]`

# Fim
E esse é o básico da sintaxe de Ruby. Para mais aprofundamentos recomendamos a leitura da documentação oficial:
https://www.ruby-lang.org/pt/documentation/


