# Introdução :coffee:
**Seja bem-vindo ao tutorial de comunicação com servidor com HTTP!** O *Hypertext Transfer Protocol* é o protocolo base de qualquer troca de dados na Web entre clientes e servidores. As requisições são iniciadas pelo destinatário (cliente), geralmente um navegador da Web. O vídeo relacionado a este tutorial pode ser assistido [clicando aqui]().

# Como o HTTP funciona? :bulb:
No **modelo OSI** (*Open Systems Interconnection*) de redes de computadores, o HTTP é implementado na sétima camada, a **camada de Aplicação**, responsável por prover serviços para aplicações de modo a separar a existência de comunicação em rede entre processos de diferentes computadores. Protocolos dessa camada atuam junto aos protocolos da quarta camada, a de **Transporte**, ou seja: UDP, TCP, entre outros. A **camada de Transporte** é responsável por assegurar que os dados sejam transferidos de um ponto A a um ponto B de forma confiável e evitando erros. Pode garantir até que esses dados sejam enviados e recebidos em uma determinada ordem.

**No HTTP, clientes e servidores se comunicam trocando mensagens individuais** (ao contrário de um fluxo de dados). As mensagens enviadas pelo cliente, geralmente um navegador da Web, são chamadas de solicitações (*requests*), ou também requisições, e as mensagens enviadas pelo servidor como resposta são chamadas de respostas (*responses*).

# Construindo um servidor HTTP do zero :crystal_ball:
Neste tutorial, será construído um servidor HTTP simples a fim de demonstrar como a comunicação é feita utilizando o protocolo HTTP. Utilizaremos o protocolo TCP para o transporte, por ele ser mais confiável.

## Implementando o TCP
Para começar, precisamos implementar a nossa camada de Transporte, que utilizará o protocolo TCP/IP. O código apresentado nesta etapa é compatível apenas com sistemas baseados em UNIX, como Linux e MacOS. Para implementar o TCP, utilizaremos a linguagem C e programação de sockets. O passo-a-passo é basicamente: (1) criar o socket; (2) identificá-lo; (3) esperar no servidor por uma conexão; (4) enviar e receber mensagens e; (5) fechar o socket.
### Do lado do servidor
> [Código completo disponível aqui](https://gist.github.com/SkrewEverything/2c535e83a3a7b8e5b7aa490009a87fbb#file-tcpserver-c).

Primeiro, criamos um socket com a chamada de sistema `socket`: `int server_fd = socket(domain, type, protocol);`. Todos os parâmetros, assim como o valor de retorno, são inteiros e representam, respectivamente, o domínio de comunicação no qual o socket é criado, o tipo de serviço e o protocolo que dá suporte à operação dos sockets. No nosso caso, iremos utilizar AF_INET (família de endereços IP) e SOCK_STREAM (serviço de circuitos virtuais). O último parâmetro é zero, pois não há variação de protocolo.

```c
#include <sys/socket.h>
...
...
if ((server_fd = socket(AF_INET, SOCK_STREAM, 0)) < 0) 
{
    perror(“cannot create socket”); 
    return 0; 
}
```

Nós identificamos o socket ao atribuir um endereço de transporte a ele. Em sockets, isso se chama binding e é feito pela chamada de sistema `bind`. Nela, utilizamos a seguinte assinatura: `int bind(int socket, const struct sockaddr *address, socklen_t address_len);`. Os argumentos utilizados significam, respectivamente: o socket server_fd, criado anteriormente; uma estrutura genérica para definir a família de endereços; e o tamanho da estrutura, já que ela pode variar baseada no tipo de transporte utilizado. Para fazer o binding de um socket, podemos utilizar o seguinte código:

```c
#include <sys/socket.h> 
… 
struct sockaddr_in address;
const int PORT = 8080; //Where the clients can reach at
/* htonl converts a long integer (e.g. address) to a network representation */ 
/* htons converts a short integer (e.g. port) to a network representation */ 
memset((char *)&address, 0, sizeof(address)); 
address.sin_family = AF_INET; 
address.sin_addr.s_addr = htonl(INADDR_ANY); 
address.sin_port = htons(PORT); 
if (bind(server_fd,(struct sockaddr *)&address,sizeof(address)) < 0) 
{ 
    perror(“bind failed”); 
    return 0; 
}
```

Antes que um cliente possa se conectar a um servidor, é preciso que o servidor disponha de um socket que esteja preparado para aceitar conexões. A chamada de sistema `listen` informa a um socket que ele é capaz de receber conexões. A assinatura é `int listen(int socket, int backlog);`, onde o segundo parâmetro, backlog, define o número máximo de conexões pendentes que podem ser enfileiradas antes das conexões serem recusadas. Também utilizamos a chamada `accept`, de assinatura `int accept(int socket, struct sockaddr *restrict address, socklen_t *restrict address_len);`, onde o segundo parâmetro é a estrutura de endereço que é arquivada com o endereço do cliente que está fazendo a conexão. O terceiro parâmetro é o tamanho dessa estrutura. O código utilizado para `listen` e `accept` é:

```c
if (listen(server_fd, 3) < 0) 
{ 
    perror(“In listen”); 
    exit(EXIT_FAILURE); 
}
if ((new_socket = accept(server_fd, (struct sockaddr *)&address, (socklen_t*)&addrlen))<0)
{
    perror("In accept");            
    exit(EXIT_FAILURE);        
}
```

Com isso, conectamos os sockets entre um cliente e um servidor. Para fazer com que eles se comuniquem, é só usar chamadas de `read` e `write`, que também funcionam em arquivos, como no exemplo. Note que o funcionamento do servidor HTTP acontece baseado no conteúdo da variável `char *hello`.

```c
char buffer[1024] = {0};
int valread = read( new_socket , buffer, 1024); 
printf(“%s\n”,buffer );
if(valread < 0)
{ 
    printf("No bytes are there to read");
}
char *hello = "Hello from the server";    //IMPORTANTE!
write(new_socket , hello , strlen(hello));
```

Ao fim da comunicação, é só fechar o socket com a assinatura `close(new_socket);`.

### Do lado do cliente
> [Código completo disponível aqui](https://gist.github.com/SkrewEverything/e31096ac01aa67d28eca283dbbbf96a1)

Para testar o código do servidor, precisamos de um código para o cliente. A ideia é rodar cada um desses códigos em um terminal diferente, em ordem: primeiro o código do servidor, depois o do cliente. Teremos saídas estruturadas de formas diferentes, mas que significam a mesma coisa.

## O que acontece no navegador


## Implementando um servidor HTTP


## Enviando uma página requisitada ao cliente


# Criando um servidor com o diretório corrente em Ruby :gem:
Como um extra e para combinar com a stack utilizada no restante do trabalho, também é possível criar um servidor Web remoto ao entrar em um diretório qualquer pela linha de comando, digitar `ruby -run -e httpd -- -p 5000` e dar Enter.

# Referências :mag:
+ [Medium - HTTP Server: Everything you need to know to build a simple HTTP server from scratch](https://medium.com/from-the-scratch/http-server-what-do-you-need-to-know-to-build-a-simple-http-server-from-scratch-d1ef8945e4fa)
+ [Simplest Possible Ruby Web Server por Gavin Kistner](http://phrogz.net/simplest-possible-ruby-web-server)
+ []()
+ []()