## Atividade 1: Execução em Background e Encerramento Gracioso (Requisito 07)

`cd ~/app-producao`
Vai pro repositório.
`mkdir -p pids`
Cria um novo diretórios aninhados (-p).
`python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &`
Aqui ele começa a rodar um servidor na parte 8080 que tá presente no diretório Backend e tudo que for impresso pelo servidor é escrito no arquivo api.log em logs.
O operador & faz o comando rodar em segundo plano.
2>&1 indica que o o stderr está sendo enviado para o stdout. Ou seja, as saídas de erros vão para o mesmo arquivo de logs.
`echo $! > pids/api.pid`
Aqui é impresso o PID do servidor ($!) no arquivo pids/api.pid.
`cat pids/api.pid`
Nesse comendo se verifica qual que é o PID que foi impresso.
`ps aux | grep "http.server 8080" | grep -v grep`
Essa combinação de comandos faz o seguindo, roda a lista de processos com detalhes (ps aux). Depois faz um pipe desse resultado para realizar um grep do valor `http.server 8080`. Depois, o pipe do resultado com o comando grep -v grep retorna todas as linhas que correspondem ao último grep feito.
`kill -15 $(cat pids/api.pid)`
ESse comando faz o SIGTERM (kill -15) do servidor.

1. O operador & faz o comando rodar em segundo plano.
   2>&1 indica que o o stderr está sendo enviado para o stdout. Ou seja, as saídas de erros vão para o mesmo arquivo de logs.

2. $1 é o PID do último processo em background que você rodou. Nesse caso, o servidor.

3. SIGTERM é o padrão default do kill, é a forma mais segura de se terminar um processo, pois é um sinal que avisa o processo para ele se preparar, salvar o que for necessário e liberar os recursos usados e terminar de uma forma "elegante"
   SIGKILL é a opção para fechar o processo imediatamente, é um último recurso para o caso de um processo não está respondendo ou precisa que ele seja fechado imediatamente.
   Por isso que se usa SIGTERM, SIGKILL é a forma menos segura que pode criar comportamentos indesejados no processo e acabar não salvando algo de importânci ou corrompendo arquivos.

## Atividade 2: Desafio Prático — Diagnóstico de Hardware e Portas de Rede (Requisito 08)

1. Auditoria de Memória RAM
   > free -h
   > A coluna total indica o quanto de memória total existe (no meu caso, 11GB). A coluna USED indica o quanto está sendo usado por processos ativos (no meu caso 591 MB). E a coluna BUFF/CACHE indica o quanto da memória está sendo alocada para o sistema operacional.
2. Auditoria de Armazenamento
   > df -h | grep '/$' | grep -oP '\d[%]'
   > A saída foi só a porcentagem exata que está sendo usado pelo diretório raíz.
3. Auditoria de Portas Ocupadas
   > sudo lsof -iTCP -sTCP:LISTEN -P | grep "8080"
   > `python3   2020             Dre  3u  IPv4   8154      0t0  TCP *:8080 (LISTEN)`
   > A segunda coluna é o PID.
   > Agora é só rodar o comando
   > kill -15 2020
   > que vai terminar o processo.

## Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Métricas de Memória no Top/Htop (Requisito 08)

1. VIRT é só a alocação da memória virtual, não signnifica necessariamente que está sendo usada. SHR é a memória compartilhada com outros processos. RES é a memória física real alocada para o processo.
2. Resident Size.

## Atividade 4: Experimentação com Inteligência Artificial

O kill -9 é um "puxão de tapete" que deixa o kernel e os servidores remotos com o trabalho inacabado de fechar conexões. O SIGTERM, por outro lado, é um pedido educado que permite à sua aplicação organizar a casa antes de sair. Implementar um handler para SIGTERM que pare o servidor, drene o trabalho pendente e feche os pools de conexão é uma prática essencial para manter a resiliência e a disponibilidade de qualquer serviço em produção.

O problema fundamental é que o SIGKILL é irrecuperável. O kernel do Linux remove o processo imediatamente, sem dar a ele a chance de fechar soquetes (sockets) ou liberar recursos de forma organizada.

1. Portas TCP em TIME_WAIT (ou FIN_WAIT_1)

Quando um processo é encerrado normalmente, o kernel inicia o fechamento do soquete enviando um pacote FIN para o outro lado da conexão, seguindo o protocolo TCP. No entanto, com o kill -9, o processo morre antes de executar a chamada de sistema close().

O kernel do Linux, ao detectar que o processo dono do soquete morreu, assume a responsabilidade e tenta fechar a conexão de forma "órfã" (orphaned socket). O problema é que o estado final dessa conexão, muitas vezes TIME_WAIT (ou FIN_WAIT_1 se o FIN não for entregue), possui um tempo de espera definido pelo protocolo (que pode durar até 60 segundos ou mais). Durante esse período, a combinação de endereço IP e porta local pode permanecer indisponível para uma nova aplicação, causando o erro EADDRINUSE (Address already in use) se você tentar reiniciar o serviço imediatamente.

2. Conexões de Banco de Dados Órfãs

O mesmo princípio se aplica às conexões com bancos de dados. Ao ser morto com kill -9, o processo da aplicação não envia o comando de desconexão (ou o pacote FIN do TCP) para o servidor de banco de dados.

Como resultado, o servidor de banco de dados não tem como saber que o cliente morreu. Ele mantém a sessão e os recursos associados (locks, cursores, transações) ativos do lado do servidor, acreditando que o cliente ainda está lá. Essas são as conexões órfãs. O servidor só as liberará quando o mecanismo de keepalive do TCP (que por padrão pode levar horas no Linux) ou um timeout de sessão do próprio banco de dados entrar em ação. Enquanto isso, esses recursos ficam "presos", podendo esgotar o pool de conexões do banco e bloquear outras operações.

O ponto mais crítico no Node.js é que server.close() não fecha conexões ociosas (keep-alive). É preciso usar métodos adicionais.

Em Python, a abordagem depende se você está usando asyncio ou código síncrono.

Com asyncio (FastAPI, aiohttp, etc.):
Use loop.add_signal_handler para integrar o sinal ao loop de eventos.

Alternativa síncrona (ex: com signal.signal):
Se sua aplicação não for asyncio, você pode usar um threading.Event para coordenar a parada, já que o handler de sinal em Python é executado na thread principal e deve ser o mais simples possível.