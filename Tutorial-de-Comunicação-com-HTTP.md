# Introdução
**Seja bem-vindo ao tutorial de comunicação com servidor com HTTP!** O *Hypertext Transfer Protocol* é o protocolo base de qualquer troca de dados na Web que funciona com uma arquitetura cliente-servidor, o que significa que as requisições são iniciadas pelo destinatário (cliente), geralmente um navegador da Web. O vídeo relacionado a este tutorial pode ser assistido [clicando aqui]().

# Como o HTTP funciona?
No **modelo OSI** (*Open Systems Interconnection*) de redes de computadores, o HTTP é implementado na sétima camada, a **camada de Aplicação**, responsável por prover serviços para aplicações de modo a separar a existência de comunicação em rede entre processos de diferentes computadores. Protocolos dessa camada atuam junto aos protocolos da quarta camada, a de **Transporte**, ou seja: UDP, TCP, entre outros. A **camada de Transporte** é responsável por assegurar que os dados sejam transferidos de um ponto A a um ponto B de forma confiável e evitando erros. Pode garantir até que esses dados sejam enviados e recebidos em uma determinada ordem.

**No HTTP, clientes e servidores se comunicam trocando mensagens individuais** (ao contrário de um fluxo de dados). As mensagens enviadas pelo cliente, geralmente um navegador da Web, são chamadas de solicitações (*requests*), ou também requisições, e as mensagens enviadas pelo servidor como resposta são chamadas de respostas (*responses*).

# Construindo um servidor HTTP do zero
Neste tutorial, será construído um servidor HTTP simples a fim de demonstrar como a comunicação é feita utilizado o protocolo HTTP. Utilizaremos o protocolo TCP para o transporte, por ele ser mais confiável.

## Implementando o TCP

# Criando um servidor com o diretório corrente em Ruby
Como um extra e para combinar com a stack utilizada no restante do trabalho, também é possível criar um servidor Web remoto ao entrar em um diretório qualquer pela linha de comando, digitar `ruby -run -e httpd -- -p 5000` e dar Enter.

# Referências
+ [Medium - HTTP Server: Everything you need to know to build a simple HTTP server from scratch](https://medium.com/from-the-scratch/http-server-what-do-you-need-to-know-to-build-a-simple-http-server-from-scratch-d1ef8945e4fa)
+ [Simplest Possible Ruby Web Server por Gavin Kistner](http://phrogz.net/simplest-possible-ruby-web-server)