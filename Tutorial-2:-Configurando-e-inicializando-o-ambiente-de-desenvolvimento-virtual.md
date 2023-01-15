**Video tutorial por Thiago Brito:** https://youtu.be/CN13o1qSuYc

Primeiramente abra o Visual Studio Code
Abra um workspace em alguma pasta coveniente 
Abra o terminal com ctrl + ' 
Agora faremos uso do vagrant. Para o desenvolvimento do projeto faremos uso de uma maquina virtual com Ubuntu Linux obtida no serviço de compartilhamento do Vagrant Cloud disponível no link: 

https://app.vagrantup.com/ubuntu/boxes/bionic64

Entretanto, esta é uma máquina virtual de instalação limpa. Para acelerar o procedimento do início do desenvolvimento, já há uma máquina que fora trabalhada instalando pacotes e ferramentas necessárias para trabalhar no projeto dentre estes:
 + Node.js
 + PostgreSQL
 + MySQL
 + RVM
 + Ruby
 + Rails
 + IRB
 + PRY
 + Git
Além de muitas outras bibliotecas e dependências.

Esta máquina está disponível no link: https://app.vagrantup.com/thiagoexe/boxes/rubyFreshStart
Voltando ao Visual Studio Code, como instruído na página a instalação é simples. Basta que no terminal digite o comando

`vagrant init thiagoexe/rubyFreshStart`

e o vagrant se encarregará de identificar a máquina virtual e você poderá observar a criação de um arquivo 

*Vagrantfile*

Depois deste ponto basta digitar o comando

`vagrant up`

e o Vagrant se encarregará de fazer o download, instalação e provisionamento da máquina virtual preparada pelo líder do projeto.
Lidaremos com o desenvolvimento apenas no ambiente virtual da máquina.
Atenção!! Caso ocorra algum erro no processo de download, verifique se seu antivirus está ativo e desabilite-o somente durante o processo de instalação e o download ocorrerá normalmente. Não há risco envolvido, essa situação ocorre para que terceiros não executem código malicioso de download e upload a partir da sua máquina remotamente, o que não é o caso.

Após o termino do procedimento, você pode verificar o funcionamento das máquinas virtuais no seu computador por meio do comando
 
`vagrant global-status`

Caso deseje pode verificar a mesma informação na aplicação do VirtualBox

Após isso basta utilizar o comando

`vagrant ssh`

E você terá acessado a máquina virtual. Uma das funcionalidades mais interessantes do Vagrant é demonstrado com o uso do comando básico Linux para se mover para o diretório próprio:

`cd /vagrant`

Você acessará a mesma pasta que é compartilhada com a sua máquina física e acessada pelo Visual Studio Code
Quando estiver satisfeito basta apertar o comando

Ctrl + D ou Ctrl + C

e desconectará da máquina virtual, voltando o terminal à máquina física. Para desligar a máquina virtual basta digitar o comando

`vagrant halt`

e 

`vagrant global-status`

para verificar o sucesso da ação.

Isso é basicamente o uso padrão do vagrant para utilização de máquinas virtuais, fácil e rápido.


