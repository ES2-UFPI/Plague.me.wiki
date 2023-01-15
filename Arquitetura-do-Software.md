# Visão geral
A arquitetura de um software define a forma como um sistema trabalha e como os novos módulos podem ser construídos, e de forma intuitiva. Em paralelo com a arquitetura tradicional, quando vemos a planta de uma construção, pode-se supor que tipo de edifício está sendo projetado.
Uma boa arquitetura garante um desenvolvimento eficiente e escalável no futuro. Apesar de transparente aos usuários, para os desenvolvedores a arquitetura do software define como será organizada a linha de produção dos componentes da aplicação.


O Ruby on Rails, framework que será utilizado no desenvolvimento da aplicação Plagueme, como um framework opinativo e repleto de convenções sobre configuração funciona com uma implementação do padrão de arquitetura MVC, refletido em sua organização de pastas de aplicação, funcionalidades e sugestões que servem de guia para como o desenvolvedor deve trabalhar, respeitando os princípios SOLID e medidas básicas de segurança.  

![](https://github.com/ES2-UFPI/Plague.me/blob/e353c8f5eac1d0d7d62c2e650bc2dadef1a07385/imagem_2023-01-15_161422733.png)

Destoando do padrão comum, para garantir critérios de segurança e confiabilidade, todo contato do módulo View com o Database é intermediado por ambos Controller e Model. Superficialmente, esse formato, se respeitado, já evita a construção de muitas vulnerabilidades de aplicações como SQLs Injections e permite uma escrita de código mais sóbria e organizada.

# Detalhamento dos módulos
## Padrões arquiteturais
# Diagrama de implantação

# Definição Tecnológica
