## Atividade 1: Navegação, Inspeção e Deploy Atômico (Requisito 01 e 03)

### 1. Qual é a diferença entre a saída de um comando ls comum e o comando ls -la? Que tipo de arquivos a flag -a tornou visíveis?

`ls -la` mostra o total de arquivos, todos os arquivos dentro da pasta e os seus metadados, como data, usuário quem criou e suas permissões. `ls` só mostra os arquivos que não começam com "." em ordem alfabética. A cor azul indica arquivos de diretório.

### 2. O que o comando ln -s realizou? Por que a criação de links simbólicos para apontar para a versão ativa de uma aplicação (current-api) é uma prática padrão na indústria para atualizações e deploys atômicos (zero downtime)?

`ln -s` criou um link simbólico de nome current-api que redireciona ao diretório backend/api. É uma prática padrão pois permite que múltiplas versões de um projeto exista num mesmo diretório permitindo mais liberdade em testes e mudanças, criando cortas caminhos para deploys e afins.

## Atividade 2: Desafio Prático — Limpeza de Resíduos e Governança (Requisito 01 e 02)

1. Primeiro tentei o comando `rm -f -r *.tmp` para poder ver se deletava recursivamente os arquivos que estavam dentro de diretórios da pasta onde eu executei o comando.
   Não funcionou.
   Aí eu rodei `rm **/*.tmp*`. Assim ele excluiu os arquivos que estavam dentro de diretórios e também excluiu os arquivos que não terminavam em .tmp mas tinham .tmp em algum lugar no nome (acho que era pra excluir só os que terminam em .tmp).
2. Rodei `cp config/env.template backend/.env` para copiar os conteúdos dentro de env.template para .env.
3. Rodei `echo -e "*.tmp\n logs/\n *.log" > .gitignore` para criar o arquivo com conteúdo. Usei a flag -e para permitir a interpreção do \n pra poder quebrar linha.

## Atividade 3: [Pesquisa Autônoma - Além da Disciplina] Filtros de Tempo e Tamanho no Find (Requisito 03)

1. Usaria o comando `find logs -mtime -7`. sendo logs a pasta onde seria feito a busca, mtime significando o tempo de modificação e -7 indicando o espaço de tempo que deve ser feita a pesquisa: dentro das ÚLTIMAS (indicado pelo menos) 7 horas,
2. o "-" indica que foi aquele tempo ou menos. + significa que foi tudo que foi mudado antes de 7 dias atrás.
3. Usaria da seguinte maneira: `-size +10M`. M é Megabytes e o "+" representa valores acima de 10M.

## Atividade 4: Experimentação com Inteligência Artificial

stat: Os Metadados do Inode
O comando stat exibe informações que o sistema de arquivos mantém sobre o arquivo, armazenadas no inode. Ele não olha para o conteúdo em si, mas para as propriedades administrativas do objeto. A saída típica inclui:

    Inode: O número de identificação único do arquivo no sistema.

    Tamanho: O tamanho exato em bytes.

    Blocos: A alocação física no disco.

    Permissões: As permissões de acesso (modo octal e simbólico).

    Proprietário/Grupo: UID e GID do dono e do grupo.

    Timestamps: Datas de acesso (atime), modificação (mtime) e mudança de status (ctime).

    Tipo de Arquivo: Informação básica do kernel (ex: arquivo regular, diretório, link simbólico).

Em resumo, stat diz quem é o arquivo no contexto do sistema de arquivos, mas não o que seu conteúdo representa.

file: A Natureza do Conteúdo
O comando file é um classificador de conteúdo. Ele realiza uma série de testes no interior do arquivo para determinar seu formato, independentemente do nome ou da extensão. O manual do file descreve três conjuntos de testes, executados em ordem, e o primeiro que obtém sucesso define o tipo reportado.

A mágica do file está em não confiar em nomes, mas sim em padrões de bytes e estruturas internas. O processo ocorre em três etapas:

1. Testes de Sistema de Arquivos (Filesystem Tests)
Esta é a verificação mais básica. O file usa a chamada de sistema stat(2) para verificar se o arquivo é vazio, um soquete (socket), um link simbólico, um pipe (FIFO) ou outro tipo especial definido pelo sistema operacional. Se for um desses casos, ele já reporta o tipo sem precisar olhar o conteúdo.

2. Testes Mágicos (Magic Tests) - Para Formatos Binários
Se o arquivo for um arquivo regular, o file realiza os testes mágicos. Ele lê os primeiros bytes do arquivo e os compara com um banco de dados de assinaturas, conhecidas como "magic numbers" (números mágicos) ou assinaturas de arquivo.

    Como funciona: O programa consulta um banco de dados (geralmente em /usr/share/misc/magic.mgc) que contém milhares de regras. Cada regra define um deslocamento (offset) e uma sequência de bytes que, se corresponderem, identificam o formato.

    Exemplos práticos:

        Imagem JPEG: Os primeiros bytes de um arquivo JPEG são FF D8 FF. Se o file encontrar essa sequência no início, ele declarará que é uma imagem JPEG, mesmo que o arquivo se chame foto.txt.

        Executável ELF: Arquivos binários compilados para Linux começam com o "número mágico" 7F 45 4C 46 (que representa \x7fELF). Isso diz ao file que é um executável.

        Arquivo ZIP: Começa com PK (de Phil Katz).

3. Testes de Linguagem e Texto (Language/Text Tests)
Se o arquivo não corresponder a nenhuma assinatura binária conhecida, o file assume que pode ser texto e passa para a terceira etapa.

    Detecção de Texto (ASCII): O file examina os bytes para ver se eles consistem apenas em caracteres imprimíveis (letras, números, pontuação) e alguns caracteres de controle comuns (como quebras de linha e tabs). Se a grande maioria dos bytes estiver nesse intervalo, ele classifica o arquivo como "text" (texto). Ele também tenta determinar a codificação de caracteres (ASCII, UTF-8, ISO-8859, etc.) analisando os padrões de bytes.

    Detecção de Scripts (Shebang): Para identificar scripts executáveis, o file verifica se o arquivo começa com a sequência #! (conhecida como shebang). Se sim, ele lê o caminho do interpretador que vem logo após (ex: #!/bin/bash ou #!/usr/bin/env python3) e reporta algo como "Bourne-Again shell script text executable" ou "Python script text executable". Isso é possível mesmo que o arquivo não tenha a permissão de execução (x) no sistema de arquivos; o file está analisando o formato do conteúdo, não as permissões.

    Análise de Linguagem: O file pode realizar verificações adicionais para identificar a linguagem de programação ou formato de marcação com base em palavras-chave. Por exemplo, a presença de struct pode indicar um programa em C, e .br pode indicar um arquivo de entrada do troff