# Configuração

**Tutorial em vídeo por Gabriel Dantas:** www.youtube.com/watch?v=6wsOPjJJTCw

Para começar, abra o [Visual Studio Code](https://code.visualstudio.com/download). Crie um *workspace* em uma pasta de sua escolha e abra o terminal com `ctrl + '`. Agora, faremos uso do [Vagrant](https://www.vagrantup.com) e de uma máquina virtual com Ubuntu Linux, obtida no serviço de compartilhamento do Vagrant Cloud [disponível aqui](https://app.vagrantup.com/ubuntu/boxes/bionic64).

Esta é uma máquina virtual de instalação limpa, ou seja, remove resquícios de erros ou arquivos que não são mais usados pelo sistema, de atualizações anteriores ou programas que foram desinstalados. Para acelerar o procedimento do início do desenvolvimento, já existe uma máquina que instalou pacotes, bibliotecas, dependências e ferramentas necessárias para trabalhar no projeto, como por exemplo:
 + Node.js
 + PostgreSQL
 + MySQL
 + RVM
 + Ruby
 + Rails
 + IRB
 + PRY
 + Git

Esta máquina está disponível [neste link](https://app.vagrantup.com/thiagoexe/boxes/rubyFreshStart). Voltando ao Visual Studio Code, como instruído na página, a instalação é simples. Basta que no terminal seja digitado o comando `vagrant init thiagoexe/rubyFreshStart` que o Vagrant se encarregará de identificar a máquina virtual e poderá ser observada a criação de um arquivo *Vagrantfile*. Depois deste ponto basta digitar o comando `vagrant up` e o Vagrant se encarregará de fazer o download, instalação e provisionamento da máquina virtual preparada pelo líder do projeto. Lidaremos com o desenvolvimento apenas no ambiente virtual da máquina. 

**Observação:** Caso ocorra algum erro no processo de download, verifique se seu antivírus está ativo e desabilite-o **somente durante o processo de instalação**, e o download ocorrerá normalmente. Não há risco envolvido, essa situação ocorre para que terceiros não executem código malicioso de download e upload a partir da sua máquina remotamente, o que não é o caso.

Após o termino do procedimento, você pode verificar o funcionamento das máquinas virtuais no seu computador por meio do comando `vagrant global-status`. Caso deseje, é possível verificar a mesma informação na aplicação do VirtualBox. Após isso basta utilizar o comando `vagrant ssh` e você terá acessado a máquina virtual. 

# Acesso
Uma das funcionalidades mais interessantes do Vagrant é demonstrada com o uso do comando básico Linux para se mover para o diretório próprio: `cd /vagrant`. Você acessará a mesma pasta que é compartilhada com a sua máquina física e acessada pelo Visual Studio Code. Quando estiver satisfeito, basta pressionar `Ctrl + D` ou `Ctrl + C` e você será desconectado da máquina virtual, voltando o terminal à máquina física. Para desligar a máquina virtual basta digitar o comando `vagrant halt` e `vagrant global-status` para verificar o sucesso da ação.

Isso é basicamente o uso padrão do Vagrant para utilização de máquinas virtuais, fácil e rápido.