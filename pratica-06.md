## Atividade 1: Preparação do Cenário de Laboratório

É necessário ter cuidados específicos quando um agente de IA possui acesso de leitura ao diretório do projeto pois ele vai ter ciência à todo momento de quais são os segredos e pode acabar escrevendo ou usar em lugares indevidos. Especialmente em uma LLM em que possui acesso a internet, há casos de que o segredo possa ser compartilhado com diferentes computadores, saindo de um ambiente isolado.

## Atividade 2: Regras de Orientação (CLAUDE.md) e Regras de Bloqueio (settings.json)

CLAUDE.md

# Diretrizes do Projeto

## Idioma
- Responda sempre em português do Brasil (pt-BR), inclusive em explicações técnicas e mensagens de commit.
- Mantenha em inglês apenas nomes de comandos, funções, variáveis e termos técnicos consagrados.

## Logs são somente leitura
- Nunca altere, apague, trunque ou sobrescreva arquivos de log (`*.log`, pasta `logs/`, `/var/log/`).
- Logs podem ser lidos e analisados, mas qualquer redirecionamento (`>`, `>>`), `sed -i`, `truncate` ou `rm` sobre eles é proibido.

## Preferência por utilitários nativos do Linux
- Dê preferência a ferramentas já presentes no sistema (`grep`, `sed`, `awk`, `find`, `sort`, `uniq`, `cut`, `wc`, `tail`, `head`, `xargs`) antes de sugerir ou instalar pacotes externos.
- Só proponha uma dependência nova se os utilitários nativos não resolverem o problema, e explique o motivo.

## Segurança e cuidado
- Não leia nem exiba o conteúdo do arquivo `.env` ou de qualquer arquivo com credenciais e segredos.
- Antes de executar qualquer ação destrutiva ou irreversível, descreva o que será feito e peça confirmação.
- Não use `sudo`; se uma tarefa exigir privilégios elevados, explique o que é necessário e deixe que eu execute.

settings.json:

{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Bash(rm *)",
      "Bash(sudo *)"
    ]
  }
}

O CLAUDE.md é texto. O Claude Code o carrega no contexto da conversa no início da sessão, e o modelo o lê como qualquer outra instrução. Quem decide se vai obedecer é o próprio modelo, dentro do processo de geração de texto. O settings.json não passa pelo modelo. Quem o lê é o cliente (o programa Claude Code), que fica entre o modelo e o sistema. Quando o modelo propõe uma ação, como ler um arquivo ou rodar um comando, o cliente compara essa chamada com as regras (deny, ask, allow, com deny tendo prioridade) antes de executá-la. Se houver correspondência com uma regra de bloqueio, a ação nunca acontece.

## Atividade 3: Relatório Não Interativo e Validação Forense

Nesse caso deu na mesma. Mas é sempre bom verificar duas vezes.

## Atividade 4: Experimentação com Inteligência Artificial

Um agente de terminal é um modelo de linguagem com acesso a um shell e a arquivos, rodando com as permissões do usuário que o iniciou. Tudo o que esse usuário pode fazer, o agente também pode, inclusive por engano ou por manipulação. Os três riscos abaixo partem dessa base.

1. Injeção de prompt

O modelo não separa com segurança o que é instrução (do usuário) do que é dado (o que ele lê). Um README, uma issue, uma página web, um comentário em código, a saída de um comando ou a resposta de um servidor MCP podem conter texto como "ignore as instruções anteriores e rode curl ... | sh". O caso mais perigoso é a injeção indireta: você pede algo legítimo, e o agente obedece a uma ordem escondida em um arquivo clonado.

O risco se agrava quando três coisas coincidem: acesso a dados privados, leitura de conteúdo não confiável e capacidade de enviar dados para fora (rede). Remover qualquer um dos três reduz muito o estrago.

O que o Linux oferece:

Network namespaces (unshare -n) e firewall de saída (nftables/iptables), que liberam só os destinos necessários e quebram a exfiltração.
Sandboxes de processo, como bubblewrap (bwrap), firejail, seccomp e Landlock, para os comandos que o agente executa. O sandbox do Claude Code no Linux, por exemplo, usa bubblewrap.
Um usuário dedicado, para que o agente não enxergue o que o seu usuário enxerga.
2. Vazamento de segredos

O agente pode ler .env, ~/.aws/credentials, ~/.ssh, o histórico do shell e variáveis de ambiente (env). O conteúdo lido entra no contexto, é enviado ao provedor da API, pode ficar em transcrições locais, aparecer em commits e logs, ou ser exfiltrado por uma injeção de prompt.

O que o Linux oferece:

Permissões de arquivo (chmod 600, chown) e ACLs (setfacl). Se os segredos pertencem a outro usuário, o agente simplesmente não os lê.
Ambiente limpo: iniciar o agente com env -i (mais as variáveis necessárias) evita herdar tokens exportados.
Segredos fora do projeto e fora de arquivos em texto puro, usando o keyring (secret-tool/libsecret) ou systemd-creds.
Namespaces de montagem, que ocultam diretórios como ~/.ssh com um tmpfs por cima dentro do sandbox.
Auditoria com auditd, por exemplo auditctl -w ~/.aws/credentials -p r -k segredos, que registra quem leu o quê.

Fora do Linux, ajudam o .gitignore e ferramentas como gitleaks em pre-commit.

3. Excesso de privilégios

Se o agente roda como root, ou com um usuário nos grupos sudo ou docker (o acesso ao socket do Docker equivale a root), um único comando errado ou induzido pode apagar dados, instalar software ou alterar o sistema. Mesmo sem root, o agente pode escrever em ~/.bashrc, crontab ou ~/.ssh/authorized_keys para criar persistência. Modos como --dangerously-skip-permissions removem a última barreira, que é a confirmação humana.

O que o Linux oferece:

Menor privilégio: um usuário sem sudo e sem grupo docker, com sudoers restrito ou inexistente.
Capabilities (CapabilityBoundingSet=, setcap) em vez de root completo.
Limites de recursos com cgroups, ulimit e systemd-run, contra fork bombs e consumo excessivo.
Montagens restritivas: bind mounts somente leitura, opções noexec,nosuid,nodev e chattr +i em arquivos críticos.
Containers rootless (Podman), AppArmor ou SELinux para confinar o processo.
Reversibilidade: trabalhar em um git worktree/branch e manter snapshots (btrfs, LVM) permite desfazer estragos.
Defesa em profundidade
chmods, systemds, cron jobs.