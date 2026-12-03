## Atividade 1: Hardening de Permissões e Análise Crítica (Requisito 04)

1. DONO: Read (4), Write (2). 6
   GROUP: 0 nada
   OTHERS: 0 nada
2. Pra evitar que outros usuários acabem acidentalmente alterando algo no banco de dados que não seja a aplicação que roda o banco de dados.
3. Dá permissão pra fazer a festa.

## Atividade 2: Edição de Configurações no Terminal (Requisito 05)

Eu usei `vim .env`
Aí pra escrever usei i. Apertei esc pra sair do modo edição e escrevi :wq pra escrever e sair.

## Atividade 3: Desafio Prático — Mineração Forense de Logs (Requisito 06)

1. Identificação de Ataque de Força Bruta:
   Primeiro fiz `cat logs/access.log` pra saber a estrutura do arquivo.

Depois tentei `grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep '/api/v1/login' | grep '401' | sort -u | wc -l` mas tem várias falhas.
-oP está correto pra poder usar Regex com grep se utiliza -o e o P serve para usar PCRE (perl compatible regular expressions). Mas a expressão regular está correta, por mais que eu eventualmente achei que estivesse errada, pois a expressão espera 1 à 3 digitos, um ponto, repete essa combianção 3 vezes e espera um à dois digitos no final. Ele procura por essa combinação no arquivo logs/acess.log aí usamos pipe para combinar a busca pela rota '/api/v1/login'. Outro grep para buscar as respostas que tiveram 401. Aí vem mais erros, sort -u ordena somente os resultados únicos, e wc -l faz a contagem de linhas. Não foi mostrado nada com esse comando.

Tentei rodar `grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | sort -u | wc -l` para ver o que sair e o resultado foi 9. Foi ai que eu percebi meus erros. O resultado foi 9.
Rodei `grep -oP '(\d+\.){3}\d+' logs/access.log | sort -u | wc -l` com a expressão regular correta sem ter me dado conta do resto.

Fiz vários erros de digitação tentando escrever logs/access.log com sono.

Mas por fim cheguei no seguinte resultado: `grep '/api/v1/login' logs/access.log | grep '401' | grep -oP '(\d+\.){3}\d+' | sort -n | uniq -c | sort -nr | head -n 1`
Primeiro busquei pelas linhas com a rota /api/v1/login dentro de logs/acess.log. Procurei pelas linhas que tinham erro 401. Depois fiz a busca pelos ips. Ordenei por sort. com a flag -n para ser a ordem numérica (assumo eu que seja isso). Depois faz a contagem dos valores únicos `uniq -c`. Daí depois ordenei inversamente os (a contagem resultante do maior pro menor) e printei só a primeira linha, que foi: 10 192.168.1.15.

2. Rodei `grep '500' logs/access.log | wc -l`. Selecionou todas as linhas com o código 500 com o `grep` no arquivo `logs/access.log` e depois fiz a contagem de lihas com `wc -l`

3. Meu raciocínio sem filtro a seguir?

`awk 'xor('4(\d+\){2}','4(\d+\){2})' logs/access.og | uniq | sort -n`
-bash: syntax error near unexpected token `('
`$ awk 'xor('4(\d+\){2}','4(\d+\){2})') logs/access.og | uniq | sort -n`-bash: syntax error near unexpected token`('
`$ awk 'xor('4(\d+\){2}','4(\d+\){2})')' logs/access.og | uniq | sort -n`
-bash: syntax error near unexpected token `('
`$ awk 'xor('4(\d+\){2}','4(\d+\){2}')' logs/access.og | uniq | sort -n`-bash: syntax error near unexpected token`('
`$ awk 'xor(4(\d+\){2},4(\d+\){2})' logs/access.og | uniq | sort -n`
awk: cmd. line:1: xor(4(\d+\){2},4(\d+\){2})
awk: cmd. line:1: ^ backslash not last character on line
`$ awk 'xor(4(\d+\){2},4(\d+\){2})' logs/access.og | uniq | sort -n`
awk: cmd. line:1: xor(4(\d+\){2},4(\d+\){2})
awk: cmd. line:1: ^ backslash not last character on line
`$ grep -w '4(\d+\){2}' logs/access.log | grep -vw '5(\d+\){2}'; grep -w '5(\d+\){2}' logs/access.log | grep -vw '5(\d+\){2}';`
grep: grep: Unmatched ) or \)Unmatched ) or \)

grep: Unmatched ) or \)
grep: Unmatched ) or \)
`$ awk 'xor(4\d{2},5\d{2})' logs/access.log | uniq | sort -n`
awk: cmd. line:1: xor(4\d{2},5\d{2})
awk: cmd. line:1: ^ backslash not last character on line
`$ awk 'xor('4\d{2}','5\d{2}')' logs/access.log | uniq | sort -n`
awk: cmd. line:1: xor(4d{2},5d{2})
awk: cmd. line:1: ^ syntax error
`$ grep -w '4\d{2}' logs/access.log | grep -vw '5\d{2}'; grep -w '5\d{2}' logs/access.log | grep -vw '5\d{2}';`
`$ grep -w '4\d{2}' logs/access.log | grep -vw '5\d{2}'`
`$ grep -w '4\d{2}' logs/access.log`
`$ grep -wo '4\d{2}' logs/access.log`
`$ grep -w -oP '4\d{2}' logs/access.log`
imagina aqui as linhas de estatus de código. 4xx.
`$ grep -w -oP '4\d{2}' logs/access.log | grep -vw -oP '5\d{2}'; grep -w -oP '5\d{2}' logs/access.log | grep -oP -vw '5\d{2}';`
`$ grep -w -oP '4\d{2}' logs/access.log | grep -vw -oP '5\d{2}'`
`$ grep -w -oP '4\d{2}' logs/access.log; grep -w -oP '5\d{2}' logs/access.log;`
imagina aqui as linhas de estatus de código. 4xx. 5xx.
`$ grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -w -oP '4\d{2}'; grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -w -oP '5\d{2}';`
`$ grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -w -oP '4\d{2}'; grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -oP '5\d{2}';`
`$ grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -oP '4\d{2}'; grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -oP '5\d{2}';`
`$ grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log | grep -oP '4\d{2}';`
`$ grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log;`
Os vários IPs.
`$ grep -oP '(\d{1,3}\.){3}\d{1,3}' logs/access.log`
Os vários IPs.
`$ grep -oP '4\d{2}' logs/access.log | grep -oP '(\d+\.){3}\d+;`
`>`
`> '`
grep: the -P option only supports a single pattern
`$ grep -oP '4\d{2}' logs/access.log | grep -oP '(\d+\.){3}\d+';`
`$ echo (($(grep -oP '(4\d{2}|5\d{2})' <<< $line | wc -l) == 1))`
-bash: syntax error near unexpected token `('
`$ (($(grep -oP '(4\d{2}|5\d{2})' <<< $line | wc -l) == 1))`
`$ grep -oP '(4\d{2}|5\d{2})`
`> '`grep: the -P option only supports a single pattern`$ grep -oP '(4\d{2}|5\d{2})'`
` ` `` `c^C`
`$ grep -oP '(4\d{2}|5\d{2})'`
`^C`
`$ grep -oP '(4\d{2}|5\d{2})' logs/access.log`imagina aqui as linhas de estatus de código. 4xx. 5xx.`$ grep -oP '(4\d{2}|5\d{2})' logs/access.log | grep -oP '(\d{1,3}\.){3}\d{1,3}'`
`$ grep -oP '4\d{2}|5\d{2}' logs/access.log | grep -oP '(\d{1,3}\.){3}\d{1,3}'`
`$ cat logs/acess.log | grep -oP '4\d{2}|5\d{2}' | grep -oP '(\d{1,3}\.){3}\d{1,3}'`cat: logs/acess.log: No such file or directory`$ cat logs/access.log | grep -oP '4\d{2}|5\d{2}' | grep -oP '(\d{1,3}\.){3}\d{1,3}'`
`$ cat logs/access.log | egrep -oP '4\d{2}|5\d{2}' | egrep -oP '(\d{1,3}\.){3}\d{1,3}'`grep: conflicting matchers specified
grep: conflicting matchers specified`$ cat logs/access.log | egrep -oP '4\d{2}|5\d{2}' | grep -oP '(\d{1,3}\.){3}\d{1,3}'`grep: conflicting matchers specified`$ cat logs/access.log | grep -oP '4\d{2}|5\d{2}'`
imagina aqui as linhas de estatus de código. 4xx. 5xx.

Depois de tudo isso, eu fui dormir, e quando acordei entendi que era pra tirar o `-o` do grep se não ele só pegava o padrão que eu tava buscando.
Saí com o seguinte comando:
`grep -P '4\d{2}|5\d{2}' logs/access.log | grep -oP '(\d{1,3}\.){3}\d{1,3}' | uniq | sort -n > logs/relatorio-incidentes.txt`
Primeiro fiz um grep das linhas que encaixam no padrão 4xx ou 5xx, (dava pra fazer `[2,5]\d{2}` que funcionaria também). Depois fiz um pipe pra pegar os ids, reaproveitando o regex da questão anterior. Fiz pipe para selecionar só os valores únicos. Ordenei eles. Escrevi o resultado em logs/relatorio-incidentes.txt usando o operador `>`.

O resultado é esse:
10.0.0.45
10.0.0.45
10.0.0.45
10.0.0.45
10.0.0.99
10.0.0.99
10.0.0.99
172.16.0.8
172.16.0.8
172.16.0.8
172.16.0.8
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.15
192.168.1.20
192.168.1.30
192.168.1.50
192.168.1.60

## Atividade 4: [Pesquisa Autônoma - Além da Disciplina] Edição em Lote com Sed (Requisito 06)

1. Como você utilizaria o comando sed com a flag -i para alterar diretamente a linha PORT=8080 para PORT=3000 no arquivo backend/.env sem precisar abrir um editor interativo?

Usaria assim:

> sed -i 's/PORT=8080/PORT=3000/g' backend/.env

A flag -i serve para instruir a gravação no arquivo em vez de só printar.

'' delimita o padrão.
s indica o comano de substituir.
Logo em frente temos o caractere delimitador /, que pode ser substituído por qualquer outro caractere caso o valor a ser substituido possua / também.
TERMO1/TERMO2, na esquerda temos o TERMO1 a ser substituída, na direita temos o TERMO2 que substituirá o TERMO1.
O g é paara que isso aconteça em todas as ocorrências desse termo.
Por fim, o arquivo em que queremos que aconteça a substituição.

2. Por que o uso de sed em pipelines de automação (CI/CD) é preferível à edição manual em editores visuais?
   Para evitar alterações indevidas, e também para evitar uso excessivo de recursos caso for um log muito grande a acabe criando gargalos no sistema.

## Atividade 5: Experimentação com Inteligência Artificial

O modo 777 (rwxrwxrwx) concede permissão total de leitura, escrita e execução para o proprietário, o grupo e todos os outros usuários do sistema. Em um diretório de upload, isso cria a tempestade perfeita:

    Qualquer processo pode escrever: Se um atacante explorar qualquer outra vulnerabilidade (um plugin desatualizado, uma falha de path traversal) para obter uma "primitiva de escrita", ele pode depositar um arquivo malicioso (como um web shell em PHP) no diretório de uploads.

    O servidor web pode executar o que foi escrito: Como o diretório tem a permissão de execução (x) para "outros", o processo do servidor web (ex: www-data) tem permissão para executar o script malicioso que o atacante acabou de escrever.

    Escalonamento para RCE: O atacante simplesmente acessa o arquivo malicioso via URL, e o servidor o executa com os privilégios do usuário www-data. Um bug de baixa severidade escala para o controle total do servidor.

chmod 777 é descrito como o "pior erro de permissão" e a "causa mais comum de reinfecção" em ambientes como WordPress, pois não há nenhuma razão legítima para usá-lo em um diretório sob a raiz do site.

A mitigação baseia-se no Princípio do Privilégio Mínimo: o processo do servidor web deve ter apenas o acesso estritamente necessário para funcionar, e nunca permissão de execução onde ele só precisa escrever.

A configuração ideal depende se você usa um único usuário para tudo ou se separa as responsabilidades (recomendado).

Cenário 1: Configuração Simplificada (Web Server como Dono)

Diretório de Uploads	755	O dono (www-data) pode ler, escrever e entrar no diretório. Grupo e outros podem apenas ler e entrar. Nenhum outro usuário pode escrever.

Arquivos Enviados	644	O dono pode ler e escrever (se necessário), mas não executar. Grupo e outros podem apenas ler.