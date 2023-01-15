# Introdução
Primeiro programa em Ruby on Rails. O grupo opta por utilizar **Vagrant** e **VirtualBox** para padronizar e versionar o desenvolvimento entre as diferentes máquinas dos integrantes.

Vídeo tutorial:
https://youtu.be/iYFsaT1XRB8

# O que é o Ruby on Rails?
O Ruby on Rails é um framework full-stack de desenvolvimento web opinativo, oferecendo ferramentas e suporte para desenvolvedores e sua comunidade desenvolverem aplicações web RESTful otimizadas e responsivas no padrão MVC. 

# Configurando o ambiente
## Pré-requisitos
O ambiente virtual disponibilizado na seção do vagrant no tutorial 2 já possui o Ruby on Rails, assim como o Ruby, RVM e dependências instaladas, atualizadas e funcionais.

# Criando o primeiro aplicativo
## Iniciando
Comece fazendo o acesso à máquina virtual com

`vagrant up` e `vagrant ssh`

No terminal do Visual Studio Code. Atenção! É importante que o terminal esteja localizada no diretório onde se localiza o *Vagrantfile* da máquina virtual.

Após inicializada, faça o acesso ao diretório /vagrant com o comando linux

`cd /vagrant`

Após isso poderemos fazer verificações básicas das ferramentas instaladas com os comandos
```
ruby -v
rails -v
rvm -v
psql -v
```
E se você terá algo parecido com isso:

![iniciando](https://github.com/ES2-UFPI/Plague.me/blob/0e726b12506e0b72586190a1480ae0961a56196d/imagem_2023-01-15_160205992.png)

Está tudo pronto para começar.
## Persistência local
Como um exemplo de persistência de dados local, utilizaremos diretamente o postgreSQL. Inicialize o SGBD com o comando
`psql`

Para criar nossa primeira tabela basta digitar o comando
`CREATE TABLE t1 (col1 text, col2 int);`

Como é um exemplo de bolso recomendo o uso da opção `TEMP` antes de `TABLE` para que assim que o banco de dados for fechado, os dados sejam apagados automaticamente.

Para inserir dados na recém criada tabela utilize o comando
`INSERT INTO t1 (col1,col2) VALUES ('primeira linha', 2`);

Por fim, para ver os dados inseridos na tabela, faça um simples select:
`SELECT * FROM t1`


 
## Desenvolvendo o projeto
...