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
