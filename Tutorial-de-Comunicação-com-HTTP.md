# Introdução :coffee:
**Seja bem-vindo ao tutorial de comunicação com servidor com HTTP!** O *Hypertext Transfer Protocol* é o protocolo base de qualquer troca de dados na Web entre clientes e servidores. As requisições são iniciadas pelo destinatário (cliente), geralmente um navegador da Web. O vídeo relacionado a este tutorial pode ser assistido [clicando aqui]().

# Como o HTTP funciona? :bulb:
No **modelo OSI** (*Open Systems Interconnection*) de redes de computadores, o HTTP é implementado na sétima camada, a **camada de Aplicação**, responsável por prover serviços para aplicações de modo a separar a existência de comunicação em rede entre processos de diferentes computadores. Protocolos dessa camada atuam junto aos protocolos da quarta camada, a de **Transporte**, ou seja: UDP, TCP, entre outros. A **camada de Transporte** é responsável por assegurar que os dados sejam transferidos de um ponto A a um ponto B de forma confiável e evitando erros. Pode garantir até que esses dados sejam enviados e recebidos em uma determinada ordem.

**No HTTP, clientes e servidores se comunicam trocando mensagens individuais** (ao contrário de um fluxo de dados). As mensagens enviadas pelo cliente, geralmente um navegador da Web, são chamadas de solicitações (*requests*), ou também requisições, e as mensagens enviadas pelo servidor como resposta são chamadas de respostas (*responses*).

# Construindo um servidor HTTP do zero :crystal_ball:
Neste tutorial, será construído um servidor HTTP simples a fim de demonstrar como a comunicação é feita utilizando o protocolo HTTP. Utilizaremos o protocolo TCP para o transporte, por ele ser mais confiável.

## Implementando o TCP
Para começar, precisamos implementar a nossa camada de Transporte, que utilizará o protocolo TCP. O código apresentado nesta etapa é compatível apenas com sistemas baseados em UNIX, como Linux e MacOS. Para implementar o TCP, utilizaremos a linguagem C e programação de sockets. O passo-a-passo é basicamente: (1) criar o socket; (2) identificá-lo; (3) esperar no servidor por uma conexão; (4) enviar e receber mensagens e; (5) fechar o socket.
### Do lado do servidor
> [Código completo disponível aqui](https://gist.github.com/SkrewEverything/2c535e83a3a7b8e5b7aa490009a87fbb#file-tcpserver-c).

Primeiro, criamos um socket com a chamada de sistema `socket`: `int server_fd = socket(domain, type, protocol);`. Todos os parâmetros, assim como o valor de retorno, são inteiros e representam, respectivamente, o domínio de comunicação no qual o socket é criado (AF_INET (IP), AF_INET6 (IPv6), AF_UNIX (canal local), AF_ISO (protocolos ISO)...), o tipo de serviço (SOCK_STREAM (circuitos virtuais), SOCK_DGRAM (datagramas), SOCK_RAW (IP direto)),  


### Do lado do cliente
> [Código completo disponível aqui](https://gist.github.com/SkrewEverything/e31096ac01aa67d28eca283dbbbf96a1)

## O que acontece no navegador


## Implementando um servidor HTTP


## Enviando uma página requisitada ao cliente


# Criando um servidor com o diretório corrente em Ruby :gem:
Como um extra e para combinar com a stack utilizada no restante do trabalho, também é possível criar um servidor Web remoto ao entrar em um diretório qualquer pela linha de comando, digitar `ruby -run -e httpd -- -p 5000` e dar Enter.

# Referências :mag:
+ [Medium - HTTP Server: Everything you need to know to build a simple HTTP server from scratch](https://medium.com/from-the-scratch/http-server-what-do-you-need-to-know-to-build-a-simple-http-server-from-scratch-d1ef8945e4fa)
+ [Simplest Possible Ruby Web Server por Gavin Kistner](http://phrogz.net/simplest-possible-ruby-web-server)