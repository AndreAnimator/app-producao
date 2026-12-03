## Atividade 1: Execução e Auditoria do Script de Backup (Bash)
ELe faz a verificação na linha que contém `if [ -f "$LOGS_DIR/access.log" ]; then`. A condição está em volta de colchetes `[]` (é equivalente ao comando `test`) o que sinaliza que aquilo é um arquivo. Junto da flag `-f` ele faz a verificação se aquele arquivo existe.

A interpolação da variável gera arquivos únicos pela ordem e inclusão de minutos, horas e segundos. O que é mudado com mais frequência é deixado mais à direita, fazendo com que o número final da data seja constantemente incrementado evitando que o valor seja duplicado.

Existe vários motivos pela importância de manter um log das próprias execuções de manutenção, mas a principal delas é a manutenção. Caso algo errado seja feito durante a manutenção, podemos conferir os logs e analisar qual foi o passo errado e desfazer o que foi feito sem perigo de perder o resto do progresso.

## Atividade 2: Agendamento Automático com o Cron

Os campos do Cron significam o seguinte na seguinte ordem: Minutos, Horas, Dias, Mêses, Dias da Semana.
A expressão para executar a cada 15 minutos dos dias da semana fica assim:
```bash
*/15 * * * MON-FRI tar -zcf /var/backups/home.tgz /home/
```
Em minutos, ele pega qualquer valor de minuto `*` e faz a verificação se aquele valor é divisível por 15 `/` (verifica se é décimo quinto, assim por dizer), fazendo com que o script rode a cada 15 minutos. * * * para os demais pois pode ser qualquer valor. Nos dias de semana, definimos o intervalo para ser de Segungda `MON` à `-` Sexta `FRI`.

## Atividade 3: Desafio Baseado em Cenário • Unidade de Serviço no Systemd

```bash
sudo nano /etc/systemd/system/app-producao.service
```

> [Unit]
> Description=Servidor Python
> After=network.target
> 
> [Service]
> Type=simple
> User=Dre
> Restart=always
> WorkingDirectory=~/projects/app-producao
> ExecStart=python3 -m http.server 8080 --directory backend > logs/api.log 2>&1
>
> [Install]
> WantedBy=multi-user.target



```bash
systemctl --user daemon-reload
```

```bash
sudo systemctl start app-producao
```

>× app-producao.service - Servidor Python
>     Loaded: loaded (/etc/systemd/system/app-producao.service; disabled; preset: enabled)
>     Active: failed (Result: exit-code) since Wed 2026-12-02 18:24:31 -03; 28s ago
>   Duration: 85ms
> Invocation: ee37077f88144d4eb0b8fce1be052e5a
>    Process: 108381 ExecStart=python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 (code=exited, status=>
>   Main PID: 108381 (code=exited, status=2)
>   Mem peak: 11.4M
>        CPU: 59ms
>
>Dec 02 18:24:31 andre systemd[1]: app-producao.service: Scheduled restart job, restart counter is at 5.
>Dec 02 18:24:31 andre systemd[1]: app-producao.service: Start request repeated too quickly.
>Dec 02 18:24:31 andre systemd[1]: app-producao.service: Failed with result 'exit-code'.
>Dec 02 18:24:31 andre systemd[1]: Failed to start app-producao.service - Servidor Python.

Foi o primeiro erro quando fui ver o status, aí precisei adicionar na configuração dentro de [Service]:
> RestartSec=500

```bash
systemctl status app-producao.service
```

>Loaded: loaded (/etc/systemd/system/app-producao.service; disabled; preset: enabled)
>     Active: activating (auto-restart) (Result: exit-code) since Wed 2026-12-02 18:38:12 -03; 35s ago
> Invocation: 1609cad0ed5f42189220f85bd61c5352
>    Process: 111197 ExecStart=python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 (code=exited, status=>
>   Main PID: 111197 (code=exited, status=2)
>   Mem peak: 11.4M
>        CPU: 62ms

```bash
journalctl -u app-producao
```
A mesma coisa tá sendo mostrada no journalctl.

Não sei se era pra dar exit-code, mas pelo menos não é erro de configuração do .systemd.

O impacto da diretiva Restart=always é que o servidor sempre reinicia num certo intervalo de tempo, evitando que ele trave, mas talvez evite que certas requisições completem pois pode simular um "timeout". Não tenho certeza, não tentei fazer nenhuma requisição.

## Atividade 4: Experimentação com Inteligência Artificial

### O modelo do Cron: Simplicidade Centralizada

Ele apenas dispara o comando e esquece. O tratamento de erros, locks, espera por dependências, configuração de ambiente precisa estar dentro do script. Isso é adequado para tarefas descartáveis, mas problemático para cargas de trabalho críticas de backend.

### O modelo do Systemd: Unidades e Supervisão

O Systemd trata qualquer coisa que o sistema faz como uma unidade. Para agendamento, ele usa o par .timer (o gatilho) + .service (os jobs). Isso permite que a tarefa agendada herde todos os recursos de supervisão do Systemd: isolamento de recursos, logs estruturados, políticas de reinício e ordenação de dependências.

Para processos contínuos, o Systemd Service (Type=simple ou forking) é o modelo nativo. Ele supervisiona o daemon: se o processo cair, o Restart=always o reinicia automaticamente; se consumir memória demais, MemoryMax= o limita; e assim por diante.

### Quando se deve usar no Backend?

Use cron quando a tarefa for simples e isolada. Precisa de máxima compatibilidade. O ambiente de execução já está controlado pelo próprio script. A perda de uma execução eventual não tem problema em ser crítica e pode ser tolerada.

Use Systemd Timer quando a tarefa for crítica para o negócio. Precisa garantia de execução. For essencial ter logs auditáveis e observalidade para saber quando e como foi rodado. Depende de outros serviços e a ordem de execução das dependências importa. Você quer evitar sobreposição de execuções sem implementar locks manuais. A tarefa precisa de limites de recurso.

Use Systemd Service você tem um daemon de ackend. O processo deve rodar indefinidamente até ser parado. Você precisa de supervisão e reinício automático em caso de falha. O processo precisa de integração com o sistema.