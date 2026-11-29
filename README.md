# lab3-incidente
### Tarefa N, pergunta M
Comando: <o comando exato que usou>
Resultado: <só as linhas que provam a resposta>
Leitura: <o que isto quer dizer, por palavras suas>
Livro: <o ficheiro de onde veio> Hora: <se houver>


### Tarefa 2, pergunta 1
Comando: cat /var/logs/syslog
Resultado: '2026-11-29T18:21:05.335464+00:00 thm-vm systemd-timesyncd[285]: Timed out waiting for reply from 185.125.190.56:123 (ntp.ubuntu.com).'
Leitura: O servidor contactou o endereço ntp.ubuntu.com para sincronizar o horário


### Tarefa 2, pergunta 2
Comando: cat syslog| grep -E "Yama"
Resultado: 2025-08-13T13:41:48.176653+00:00 thm-vm kernel: Yama: becoming mindful.
Leitura: A mensagem do Kermel Yama é becoming mindful 


### Tarefa 3, pergunta 1
Comando: cat /var/logs/auth.log 
Resultado: '2025-08-13T15:56:18.903048+00:00 thm-vm sshd[1176]: Failed password for root from 10.14.94.82 port 57696 ssh2'
Leitura: o IP 10.14.94.82 falhou a password


### Tarefa 3, pergunta 2
Comando:  cat auth.log| grep -E "sudo|group"
Resultado: '2025-08-13T18:04:29.425939+00:00 thm-vm usermod[1458]: add 'xerxes' to group 'sudo''
Leitura: o usuario xerxes foi adicionado ao grupo sudo


### Tarefa 4, pergunta 1
Comando: cat history.log |grep -E 'unzip'
Resultado: '''Commandline: apt install zip unzip
Install: zip:amd64 (3.0-13ubuntu0.2), unzip:amd64 (6.0-28ubuntu4.1)'''
Leitura: a versão unzip instalada foi a 6.0-28ubuntu4.1
Livro: ubuntu@thm-vm:/var/log/apt
