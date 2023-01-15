Vídeo tutorial por Thiago Brito: https://youtu.be/iYFsaT1XRB8

# Introdução
Primeiro programa em Ruby on Rails. O grupo opta por utilizar **Vagrant** e **VirtualBox** para padronizar e versionar o desenvolvimento entre as diferentes máquinas dos integrantes.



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

E feche o banco de dados com 

`\q`

## Persistência e comunicação em servidor
Para este exemplo, finalmente faremos uso da primeira aplicação rails. O Ruby on Rails proporciona auxílio ao desenvolvimento de uma aplicação web no padrão MVC
 
![](https://github.com/ES2-UFPI/Plague.me/blob/abd097008a3c16d66a96fbc5cd20f4dc2e46aa27/imagem_2023-01-15_161422733.png)
É importante manter o diagrama em mente para entender a organização de pastas e funções de cada uma delas no projeto.
Basta digitar o comando `rails new example`, onde o 'example' será o nome da aplicação de bolso. 

`rails new example`

A partir disso, o rails criará todos os diretórios base da aplicação. Após isso, dê o comando linux 

`cd example`

Os comandos rails só funcionam dentro de um projeto rails. Agora com um 

`rails s -b 0.0.0.0 -p 3000`

O rails se encarregará de iniciar a aplicação com Puma simulando um servidor local, acessível pelo browser no endereço localhost:3000 do navegador.
Entretanto, caso tente você verá que não será possível acessar a página qual o servidor está escutando. Isso acontece devido um desalinhamento de portas entre máquina virtual e máquina local. Para isso faremos o procedimento de fechar o servidor, deslogar e desligar a máquina virtual e faremos alterações no arquivo *Vagrantfile*.
para isso tudo, siga a sequência dos comandos a seguir:

```
ctrl + C
ctrl + D
vagrant halt
``` 
Após aguardar a finalização do processo de fechamento, no explorador de arquivos do Visual Studio Code, à esquerda, abra o arquivo *Vagrantfile* e encontre o sexto bloco de comentários, de cima a baixo:

```
  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  # config.vm.network "forwarded_port", guest: 80, host: 8080
```

Descomente a última linha e altere os valores para os seguintes:

`config.vm.network "forwarded_port", guest: 3000, host: 3000`

`Ctrl + S` para salvar e feche. 
Pode iniciar a máquina virtual e tentar de novo. E sua aplicação Rails estará funcionando com o servidor ativo e escutando.

![](https://github.com/ES2-UFPI/Plague.me/blob/4cfd35bd7dcd134422a59428800b0526e947b548/imagem_2023-01-15_173538295.png)
![](https://github.com/ES2-UFPI/Plague.me/blob/4cfd35bd7dcd134422a59428800b0526e947b548/imagem_2023-01-15_173559259.png)

## Persistência no servidor
Criar uma aplicação CRUD em rails como exemplo é simples.

Depois de fechar o servidor e ainda na pasta da aplicação exemplo, usaremos o comando rails 

`rails generate scaffold Fruit nome:string desc:string`

E o rails se encarregará de criar dentro da pasta app views, models e controllers para o nosso CRUD, assim como tabelas para o banco de dados. Entretanto as tabelas não estão no banco de dados ainda. Elas apenas foram escritas em código Ruby e podem ser visualizadas na pasta exemplo/db/migrate.

Para criar as tabelas e termos a aplicação com persistência no servidor funcionando, precisamos executar a rotina:

```
rails db:create
rails db:migrate
```
depois inicie o servidor com 

`rails s -b 0.0.0.0 -p 3000`

E a página aparentará a mesma, entretanto na barra de endereços, alterando a rota para 

`http://localhost:3000/fruits`

Terá disponível a seguinte tela:

![](https://github.com/ES2-UFPI/Plague.me/blob/e353c8f5eac1d0d7d62c2e650bc2dadef1a07385/imagem_2023-01-15_181933364.png)

Pronto! Basta preencher o formulário e salvando as suas entradas de frutas persistirão mesmo após a finalização do servidor!. 
