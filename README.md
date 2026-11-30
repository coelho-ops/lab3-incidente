
# Resumo executivo
Os registos do servidor mostram que alguém tentou entrar à distância na conta de administrador principal (root) e errou a senha; cerca de duas horas depois, o usuário "xerxes" passou a ter poderes de administrador. Os registos não provam que a tentativa de entrada teve sucesso nem que os dois factos estão ligados, mas, juntos, são um padrão típico de tentativa de tomar o controlo do servidor. Está em risco o controlo total do servidor e de todos os dados que ele guarda. Recomendo confirmar hoje com quem gere o servidor se os poderes dados ao "xerxes" foram autorizados; se não foram, retirá-los, trocar as senhas e bloquear o endereço de origem. Depois, reforçar o acesso remoto (impedir que o root entre com senha e usar chaves) e guardar uma cópia dos registos para a investigação.


# Provas
### Tarefa 2, pergunta 1
Comando: cat /var/logs/syslog
Resultado: '2026-11-29T18:21:05.335464+00:00 thm-vm systemd-timesyncd[285]: Timed out waiting for reply from 185.125.190.56:123 (ntp.ubuntu.com).'
Leitura: O servidor contactou o endereço ntp.ubuntu.com para sincronizar o relógio local, mas não recebeu resposta a tempo ("Timed out" quer dizer "tempo esgotado"). O NTP é o serviço que acerta a hora do computador. Não é um ataque, é só um aviso de rede; no laboratório, a máquina provavelmente não tem acesso à internet.


### Tarefa 2, pergunta 2
Comando: cat syslog| grep -E "Yama"
Resultado: 2025-08-13T13:41:48.176653+00:00 thm-vm kernel: Yama: becoming mindful.
Leitura: A mensagem do kernel Yama é "becoming mindful" (em português, "tornando-se consciente"). O kernel é o núcleo do sistema, e o Yama é um módulo de segurança dele que impede um programa de espiar ou controlar outro. A mensagem aparece quando o sistema arranca e só indica que o Yama foi ativado. É normal e não é sinal de ataque. 


### Tarefa 3, pergunta 1
Comando: cat /var/logs/auth.log 
Resultado: '2025-08-13T15:56:18.903048+00:00 thm-vm sshd[1176]: Failed password for root from 10.14.94.82 port 57696 ssh2'
Leitura: Alguém, a partir do IP 10.14.94.82, tentou entrar na máquina por SSH (acesso remoto) como root e errou a senha ("Failed password"). Foi uma tentativa falhada: não prova que alguém entrou, mas mostra que a conta root aceita tentativas com senha. O IP começa por 10., que é um endereço privado, por isso a origem está dentro da rede interna ou da VPN. Se houvesse muitas linhas iguais seguidas, seria um ataque de força bruta (tentar muitas senhas até acertar).


### Tarefa 3, pergunta 2
Comando:  cat auth.log| grep -E "sudo|group"
Resultado: '2025-08-13T18:04:29.425939+00:00 thm-vm usermod[1458]: add 'xerxes' to group 'sudo''
Leitura: Segundo as provas, alguém a partir do IP 10.14.94.82 tentou entrar como root pelo SSH às 15:56 e errou a senha. Mais tarde, às 18:04, o usuário xerxes foi posto no grupo sudo e ficou com poderes de administrador. Com estes excertos não consigo provar se o atacante chegou a entrar nem se foi ele que deu poderes ao xerxes; para isso falta ver os logins com sucesso ("Accepted") e quem executou o usermod. Mesmo assim, as duas pistas juntas apontam para alguém a tentar entrar e a garantir que ficava com poder sobre o servidor.


### Tarefa 4, pergunta 1
Comando: cat history.log |grep -E 'unzip'
Resultado: '''Commandline: apt install zip unzip
Install: zip:amd64 (3.0-13ubuntu0.2), unzip:amd64 (6.0-28ubuntu4.1)'''
Leitura: A versão do unzip instalada foi a 6.0-28ubuntu4.1, e foi instalada junto com o zip através do comando apt install zip unzip. Instalar programas é uma ação normal de administração. Fica em observação porque o zip e o unzip servem para comprimir e abrir ficheiros, por exemplo para juntar dados antes de os tirar do servidor, por isso convém saber quando e por quem foi feito.
Livro: ubuntu@thm-vm:/var/log/apt


# Tabela de IoCs
 
| Tipo | Valor | Onde foi encontrado | Porque é suspeito |
|---|---|---|---|
| Endereço IP | 10.14.94.82 | /var/log/auth.log | Tentou entrar por SSH como root e errou a senha; não é uma origem conhecida nem justificada |
| Conta | root | /var/log/auth.log | É a conta mais poderosa e foi o alvo da tentativa de entrada por senha |
| Conta | xerxes | /var/log/auth.log | Foi adicionada ao grupo sudo às 18:04:29 UTC, ganhando poderes de administrador |
| Programas | zip 3.0-13ubuntu0.2 e unzip 6.0-28ubuntu4.1 | /var/log/apt/history.log | Foram instalados com `apt install zip unzip`; servem para juntar e abrir ficheiros, o que pode preparar a saída de dados |


# Linha temporal (hora UTC)
 
Só os acontecimentos suspeitos, por ordem:
 
| Data e hora | Acontecimento | Livro de origem |
|---|---|---|
| 2025-08-13 15:56:18 | Falha de senha do root por SSH, vinda de 10.14.94.82 | /var/log/auth.log |
| 2025-08-13 18:04:29 | Usuário `xerxes` adicionado ao grupo sudo | /var/log/auth.log |
| Por determinar | Instalação do zip e do unzip | /var/log/apt/history.log |

#  Plano de resposta
 
| IoC | O que fazer | Comando | Sessão do módulo |
|---|---|---|---|
| IP 10.14.94.82 | Bloquear a origem e limitar tentativas repetidas no SSH | `sudo ufw insert 1 deny from 10.14.94.82` e `sudo ufw limit 22/tcp` | Firewall (UFW) |
| Conta root | Impedir o login do root por SSH e desligar as senhas, usando só chaves | Em `/etc/ssh/sshd_config.d/00-hardening.conf`: `PermitRootLogin no` e `PasswordAuthentication no`; testar com `sudo sshd -t` e só depois reiniciar o serviço (antes, confirmar que há acesso por chave: `ssh-keygen -t ed25519` e `ssh-copy-id`) | SSH |
| Conta xerxes | Ver quem a pôs no sudo; se não foi autorizado, retirar os poderes e bloquear a conta | `sudo gpasswd -d xerxes sudo` e `sudo passwd -l xerxes`; verificar com `getent group sudo` e `id xerxes` | Contas e grupos |
| zip e unzip | Ver quando e por quem foram instalados; se não forem necessários, remover | `grep -B2 -A5 unzip /var/log/apt/history.log` e `sudo apt remove zip unzip` | Auditoria |
| Todos | Procurar outras contas com poder de root e confirmar se houve logins com sucesso; depois repetir a auditoria e comparar | `awk -F: '$3 == 0 {print $1}' /etc/passwd`, `grep "Accepted" /var/log/auth.log`, `sudo lynis audit system` | Contas e grupos; Auditoria |
 
## Reflexão
 
**Se o atacante tivesse apagado o `auth.log`, que outros livros ou sinais poderiam ainda contar a história?**
O `syslog` e o diário do sistema (`journalctl`) guardam muita informação parecida. Os ficheiros rodados, como `auth.log.1`, podem ainda ter as linhas antigas. Os livros `wtmp` e `btmp` (que se leem com `last` e `lastb`) guardam os logins com e sem sucesso, e o `/var/log/apt/history.log` mostra o que foi instalado. O histórico de comandos de cada usuário (`~/.bash_history`), as chaves em `authorized_keys`, as tarefas em `/etc/crontab` e as datas de alteração dos ficheiros `/etc/passwd` e `/etc/group` (`ls -l`) também denunciariam as mudanças. Para os registos não se perderem, deviam ter sido enviados para outra máquina (um servidor central de logs), com cópias de segurança e com as permissões do `/var/log` bem controladas, para que só o administrador os pudesse alterar.
 
**Das medidas do módulo (firewall, SSH com chaves, auditoria), qual teria impedido este ataque mais cedo? Porquê?**
Penso que o SSH com chaves, com `PermitRootLogin no` e `PasswordAuthentication no`. A tentativa foi adivinhar a senha do root por SSH, e com estas duas linhas essa via deixa de existir, mesmo que o atacante chegue à porta. A firewall também ajudaria, porque limitaria quem pode ligar-se à porta 22, mas só protege se a origem for bloqueada ou limitada. A auditoria com o Lynis ajudaria a avisar antes, ao apontar que o root aceitava senha, mas só avisa e não bloqueia nada sozinha.
