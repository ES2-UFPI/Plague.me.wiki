<!-- # Vídeo -->
<!-- [![Descrição](Link para uma imagem/print do vídeo)](Link do vídeo "Título do Vídeo") -->
 Os passos deste tutorial abordarão cada uma das etapas para a instalação das dependências para o início do desenvolvimento de forma detalhada, acessível imaginando uma máquina limpa (sem instalações prévias das ferramentas). Caso julgue necessário, o usuário poderá pular etapas tendo ciência e responsabilidade pelo solucionamento do possível aparecimento de erros.
# 1. Instale o Visual Studio Code
 Recomendamos o uso do VsCode para fins de padronização de trabalho de desenvolvimento no projeto, proporcionando uma interação e suporte da equipe mais rápido e harmônico.

A instalação é simples. Basta fazer o download do instalador adequado para o seu sistema operacional e avançar as etapas de instalação. 

O link para download da IDE está disponível [aqui](https://code.visualstudio.com).

Caso necessite de mais instruções, segue um [video tutorial básico](https://www.youtube.com/watch?v=49K-Zxc8A7A)
* Adicionalmente recomendamos a instalação das extensões **Material Icon Theme** e **Simple Ruby ERB**

# 2. Instalando o Oracle VirtualBox
O Oracle VirtualBox é um poderoso software de virtualização que servirá de plataforma para o uso do ambiente de desenvolvimento uniformizado para o desenvolvimento do projeto da disciplina.
+ Atenção!
 É possível que o usuário nunca tenha lidado com a criação e utilização de uma máquina virtual. Verifique se sua máquina está com a tecnologia de virtualização habilitada na BIOS ou mesmo que esta incompatível com a mesma. [Veja como](https://www.youtube.com/watch?v=QTTGA4u7azE)  

Ademais, temos novamente uma instalação simples, não há necessidade de configuração. Faça o download do VirtualBox [aqui](https://www.virtualbox.org/wiki/Downloads).
Caso necessite de mais suporte na instalação, segue um [vídeo tutorial básico](https://www.youtube.com/watch?v=Bd8GSulc4pc)

# 3. Instalando o Vagrant
 O Vagrant define-se como um software open-source usado para criar, compartilhar, versionar e manipular ambientes de desenvolvimento portáteis em máquinas virtuais. O Vagrant proporciona a automatização dos processos de download, instalação, compartilhamento, versionamento, acesso e inicialização dos ambientes de desenvolvimento, é por meio dele que será possível manipular o VirtualBox por linhas de comando. Além de proporcionar a funcionalidade de utilizarmos o Visual Studio Code como IDE da máquina virtual, manipulando arquivos, sem a necessidade de configuração de pasta de compartilhamento entre ambiente físico e virtual.

Faça o download do Vagrant no seguinte endereço contendo os links e instruções de download para cada sistema: 
+ https://developer.hashicorp.com/vagrant/downloads 

# 4. Instalando o Git
Por fim, o sistema de controle de versões de arquivos distribuído mais famoso do mundo. Sua reputação dispensa comentários.

 ## Para Linux (Ubuntu)
 4. Utilize `apt-get install git-core` na linha de comando para instalar o Git.
 ## Para MacOS
 4. Geralmente, o Git já vem instalado no Xcode, mas caso precise atualizá-lo ou utilizar outra versão, [siga este tutorial] 
 (https://www.javatpoint.com/install-git-on-mac).
 ## Para Windows
 4. [Instale o Git for Windows](https://gitforwindows.org)