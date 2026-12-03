## Atividade 1: Execução e Diagnóstico HTTP com Shell Scripting (Requisito 09)

1.  > HTTP/1.0 200 OK
    > Server: SimpleHTTP/0.6 Python/3.14.4
    > Date: Tue, 01 Dec 2026 16:55:00 GMT
    > Content-type: text/javascript
    > Content-Length: 989
    > Last-Modified: Thu, 08 Oct 2026 22:51:18 GMT

O código de status é o código da resposta HTTP retornada pelo servidor. Nesse caso foi 200, indicando que tá tudo OK.
No cabeçalho Server mostra o tipo de servidor que é. Um simples servidor HTTP rodando em Python.
Em Content-type mostra o tipo o qual os recursos são enviados entre requests e respostas. Nesse caso, texto puro ou javascript. 2. O arquivo ~/.bashrc são scripts de bash que você pode customizar para fins de serem reutilizados no futuro. Geralmente se atribui um alias a uma certa combinação de comandos. Na próxima vez que você digitar esse alias no terminal, ele vai rodar o script com a sequência de comandos atribuído a ele.
O terminal só lê o arquivo bashrc quando o bash começa. Qualquer alteração é necessário com que esse arquivo seja lido novamente para que os scripts rodem como as alterações feitas. Por isso o `source` antes de ~/.bashrc. Ele faz com que o terminal releia o arquivo e aplique as modificações.

## Atividade 2: Desafio Prático — Governança Criptográfica SSH (Requisito 10)

1.

```bash
ssh-keygen -t ed25519 -C "deploy@app-producao.local"
```

Quando foi solicitado o arquivo onde salvar a chave com o seguinte prompt `Enter file in which to save the key (/home/Dre/.ssh/id_ed25519):`, escrevi id_ed25519_app em vez do padrão.
Depois pressionei `enter` duas vezes para que fosse salvo sem senha.

2.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app
```

Não sei bem quais são as permissões recomendadas, mas eu fiz com que .ssh fosse permitido leitura, execução e gravação apenas para o dono e nada para o resto.
Para as chaves, fiz com que o dono pudesse somente ler e escrever e o resto não ter permissão alguma.

3.

```bash
cat ~/.ssh/id_ed25519_app.pub > ~/.ssh/authorized_keys
chmod 644 ~/.ssh/authorized_keys
```

Escrevi no arquivo authroized_keys redirecionando o conteúdo do arquivo das chaves públicas fornecido pelo cat.
Depois dei permissão de apenas leitura e escrita para o dono. Para o resto somente leitura. (são chaves públicas afinal de contas)

4.  Essa foi a saída:
    > drwx------ 2 Dre Dre 4096 Dec 1 14:23 .
    > drwxr-x--- 14 Dre Dre 4096 Dec 1 14:08 ..
    > -rw-r--r-- 1 Dre Dre 107 Dec 1 14:24 authorized_keys
    > -rw------- 1 Dre Dre 419 Dec 1 14:09 id_ed25519_app
    > -rw-r--r-- 1 Dre Dre 107 Dec 1 14:09 id_ed25519_app.pub

## Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Hardening do Daemon OpenSSH

1.  Password Authentication no
    Você não vai mais conseguir logar no ssh com usuário e senha.
    PermitRootLogin no
    Você não vai mais conseguir logar como usuário root do servidor (sudo e tals).
    PubkeyAuthentication yes
    Você vai conseguir logar somente com a chave de autenticação publica e login que foi cadastrado no servidor.
    Isso é seguro pois a chave garante que quem tem acesso ao servidor possa ser facilmente configurado e monitorado. E em caso de acesso indevido, é só mudar as chaves públicas do servidor.

2.  Pois a porta 22 é a porta padrão do SSH. Seu servidor vai ficar de fácil acesso para bots acharem e poderão fazer BRUTE FORCE no seu servidor se ele tiver somente com login e senha.

## Atividade 4: Experimentação com Inteligência Artificial

OpenSSH é mais rígido que a chave privada. Permissions too open não é um capricho, é uma decisão intencional para proteger o segredo mais crítico de autenticação SSG.

A página de manual do ssh(1) é explícita ao afirmar que os arquivos de chave privada "contêm dados sensíveis e devem ser legíveis pelo usuário, mas não acessíveis por outros (leitura/escrita/execução). O ssh simplesmente ignorará um arquivo de chave privada se ele for acessível por outros."

A lógica por trás dessa recusa baseia-se em princípios fundamentais de segurança:

1. Confidencialidade do Segredo

2. Integridade do Arquivo

3. Prevenção de Erros Acidentais (Fail-Safe)

Damien Miller, desenvolvedor do OpenSSH, declarou em lista de discussão:

> "Não planejamos remover esta verificação. A exposição acidental de chaves ainda é um problema infelizmente comum e, embora esta verificação não seja perfeita, tenho certeza de que evita configurações incorretas do mundo real o suficiente para justificar sua existência contínua."
