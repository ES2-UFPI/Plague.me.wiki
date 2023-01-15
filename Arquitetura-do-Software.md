# Visão geral
O Plague.me utilizará Ruby on Rails em seu desenvolvimento. Um framework opinativo e repleto de convenções sobre configuração, funciona com uma implementação do padrão de arquitetura MVC, refletido em sua organização de pastas de aplicação, funcionalidades e sugestões que servem de guia para como o desenvolvedor deve trabalhar, respeitando os princípios SOLID e medidas básicas de segurança. 

O padrão de arquitetura MVC (Model, View e Controller) se divide da seguinte forma:
- Model: a camada lógica da aplicação que é responsável por gerenciar os dados;
- View: a camada visual, responsável apenas por exibir os dados;
- Controller: essa camada recebe as solicitações do cliente, consulta no model o que está sendo pedido e envia para o view o resultado, é basicamente uma camada intermediária. 

![](https://github.com/ES2-UFPI/Plague.me/blob/e353c8f5eac1d0d7d62c2e650bc2dadef1a07385/imagem_2023-01-15_161422733.png)

Destoando do padrão comum, para garantir critérios de segurança e confiabilidade, todo contato do módulo View com o Database é intermediado por ambos *Controller* e *Model*. Superficialmente, esse formato, se respeitado, já evita a construção de muitas vulnerabilidades de aplicações como *SQL Injections*, permitindo uma escrita de código mais sóbria e organizada.

# Detalhamento dos módulos
## Modelo (Lógica da aplicação)
Em uma configuração padrão, um modelo em Rails é mapeado para uma tabela em um banco de dados e para um arquivo Ruby.

## Visualização (Camada de apresentação)
O Sass é o template CSS padrão para Rails desde a versão 3.1.

## Controlador (Camada de controle)
Um controlador é um componente do lado do servidor do Rails que responde a solicitações externas do servidor da Web para o aplicativo, determinando qual arquivo de exibição renderizar. O controlador também pode ter que consultar um ou mais modelos para obter informações e passá-las para a visualização.

# Diagrama de implantação

# Definição Tecnológica
As tecnologias utilizadas no projeto são como segue:
|              | Tecnologia     |
| ------------ | -------------- |
| Front-end    | SASS/Bootstrap |
| Persistência | PostgreSQL     |
| Comunicação  | HTTP           |
| Deploy       | Heroku         |

O Plagueme é uma aplicação web desenvolvida com o auxílio do Ruby on Rails, um framework livre escrito em Ruby que permite a otimização no desenvolvimento de sites orientados a banco de dados, que é o caso da nossa aplicação. O *front-end* será implementado utilizando [SASS](https://sass-lang.com) e [Bootstrap](https://getbootstrap.com). O *back-end* será responsável por realizar a comunicação entre o banco de dados [PostgreSQL](https://www.postgresql.org), que realizará a persistência de dados, e o site web. A comunicação será feita por meio de requisições HTTP, por se adequar melhor ao framework e ser de fácil envio e baixo custo. O deploy será feito na plataforma de nuvem [Heroku](https://www.heroku.com).

<!-- COMENTADO.
![](https://cdn.discordapp.com/attachments/1043696116820095138/1061814043758833754/image.png)

Cada equipe deverá documentar o projeto de sua solução de SW na wiki do seu repositório GitHub.  Esse projeto, que será resumido através da definição arquitetural do sistema, deverá contemplar no mínimo os seguintes pontos:

Visão geral: organização top-down, contemplando a divisão em módulos/sub-sistemas, bem como regras de comunicação entre esses módulos. Adicionalmente, também deve ser documentado o uso de bibliotecas e outros módulos de terceiros, bem como possíveis comunicações com outro sistemas. Padrões arquiteturais podem ser utilizados como referência. Nesse caso, mencionar o padrão adotado e descrever como foi adaptado.
Detalhamento dos módulos: descrição e definição das funcionalidade providas por cada módulo. De forma a melhor ilustrar as funcionalidades de tais módulos, devem ser apresentanda suas classes através de diagramas (classe, sequência, atividades, etc). Esse detalhamento não precisa ser feito p/ todas as funcionalidades providas em cada módulo, mas é interessante ser realizado p/ as principais/críticas ou aquelas que requerem um melhor detalhamento p/ sua compreensão. Cenários em que foram utilizados padrões de projeto (como Singleton, Facade, Factory, etc.), devem ser identificados. Lembrando que o uso de padrões de projeto é obrigatório. Pelo menos 2.
Diagrama de implantação: detalhamento de como cada parte do sistema deverá ser mapeada fisicamente de forma a atender requisitos funcionais e não funcionais da aplicação. Além de um diagrama, uma descrição textual pode ser interessante p/ o adequado entendimento.
Definição Tecnológica: deve informar e motivar tecnologias/frameworks a serem adotadas no desenvolvimento da aplicação.  Exemplo: linguagem de programação, frameworks (react, flutter, ionic, vue, django, etc), banco de dados, etc.
 

Não será exigido nenhuma formatação específica p/ o documento, porém essa documentação na wiki deverá contemplar todos os pontos detalhados anteriormente.

 

Responder essa atividade com o link para a definição arquitetural na wiki do projeto.

 

Seguem alguns exemplos:

https://github.com/ES2-UFPI/Grupo6/wiki/Arquitetura:--Detalhamento-dos-M%C3%B3dulos (diagrama de implantação está ruim, mas o restante está ok)
https://github.com/ES2-UFPI/MiAuDocao/wiki/Arquitetura-do-Software (Detalhamento dos módulos está ruim, mas o restante está ok)
-->