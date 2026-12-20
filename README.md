# Testando-For-a-Bruta-com-Medusa-FTP-Web-e-SMB
Esse repositório reúne a documentação do desafio que fiz sobre ataques de força bruta, usando o Kali Linux e o Medusa em um ambiente de laboratório isolado. A ideia era entender na prática como esse tipo de ataque funciona em diferentes serviços (FTP, uma aplicação web vulnerável e SMB), e também pensar em como se proteger disso no mundo real.
Testando Força Bruta com Medusa — FTP, Web e SMB

O que tem aqui
├── README.md
├── images/       → prints dos testes
├── wordlists/     → listas de usuários e senhas que usei
└── scripts/       → comandos que rodei
Primeiro passo: entender o que tinha na rede

Antes de sair atacando qualquer coisa, precisei descobrir o que estava rodando na máquina-alvo.

Comecei dando um ping simples só pra confirmar que conseguia falar com a máquina:

bash
ping -c 3 <IP_ALVO>

Depois rodei um nmap pra ver quais portas estavam abertas e qual versão de cada serviço estava sendo usada:

bash
nmap -sV -p <PORTAS> <IP_ALVO>

Isso é importante porque o Medusa precisa saber exatamente que tipo de serviço ele vai atacar (o módulo certo), então essa etapa de reconhecimento acaba sendo a base de tudo.

Por fim, antes de partir pro ataque de FTP, testei manualmente se a porta estava realmente aceitando conexão.

Ataque 1 — FTP

Com a porta confirmada, criei dois arquivos simples com echo: um com usuários comuns e outro com senhas comuns — as combinações clássicas que qualquer lista de senhas fracas costuma ter.

bash
echo -e "admin\nroot\nuser\nftp" > users.txt
echo -e "123456\nadmin\npassword\nftp123" > pass.txt

E aí usei o Medusa pra testar todas as combinações:

bash
medusa -h <IP_ALVO> -U users.txt -P pass.txt -M ftp

Basicamente, o -U e o -P apontam pros arquivos que criei, e o -M ftp diz pro Medusa qual protocolo atacar. Quando ele acha uma combinação válida, aparece como ACCOUNT FOUND no terminal.

print do resultado em /images/ftp-resultado.png

Ataque 2 — Web (DVWA)

Aqui o processo foi um pouco diferente porque não dá pra simplesmente "apontar" o Medusa pra uma porta — primeiro eu precisei entender como o formulário de login funcionava.

Acessei a aplicação DVWA pelo navegador:

http://<IP_ALVO>/dvwa/login.php

Abri o DevTools (F12) e fiz um login de teste com usuário e senha aleatórios só pra ver o que acontecia. Isso me ajudou a identificar duas coisas importantes:

que o formulário manda os dados por POST, com os campos username, password e Login;
que quando o login falha, a página mostra a mensagem "Login failed" — e é exatamente essa string que o Medusa vai usar pra saber se uma tentativa deu certo ou não.

Criei as mesmas listas de usuários e senhas de antes e rodei o ataque:

bash
medusa -h <IP_ALVO> -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m FAIL:'Login failed' -t 6

O que esse comando faz, na prática: o Medusa monta uma requisição POST pra página de login, substituindo ^USER^ e ^PASS^ pelas combinações das wordlists, e compara a resposta com o texto definido em FAIL. Se a resposta não tiver essa mensagem de erro, ele entende que a combinação funcionou. O -t 6 só define quantas tentativas rodam ao mesmo tempo.

print do resultado em /images/web-resultado.png

Ataque 3 — SMB (em cadeia)

Esse foi o mais interessante porque envolve mais de uma etapa até chegar no acesso de fato.

Primeiro, descobrindo quem existe

Usei o enum4linux pra enumerar usuários do serviço SMB, sem precisar de credencial nenhuma:

bash
enum4linux -a <IP_ALVO> | tee enum4_output.txt

Isso já mostra bastante coisa: usuários, grupos, compartilhamentos, políticas de senha. Salvei tudo em um arquivo (enum4_output.txt) pra poder consultar depois.

Montando as listas

De novo, criei os arquivos de usuários e senhas prováveis com echo:

bash
echo -e "usuario1\nusuario2\nusuario3" > smb_users.txt
echo -e "123456\nsenha123\nadmin" > senhas_spray.txt
O ataque — mas com cuidado

Aqui eu não quis simplesmente jogar várias senhas contra um usuário só, porque isso é um jeito rápido de travar a conta (a maioria dos sistemas bloqueia depois de X tentativas erradas). Em vez disso, fiz um password spray: testei poucas senhas, mas espalhadas entre vários usuários ao mesmo tempo.

bash
medusa -h <IP_ALVO> -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50

O -t 2 limita a 2 tentativas simultâneas por usuário (pra não estourar o limite de bloqueio), e o -T 50 deixa rodar até 50 usuários em paralelo. É uma estratégia bem usada de verdade em testes de invasão justamente pra passar despercebido e evitar lockout.

O retorno do Medusa vem assim:

ACCOUNT CHECK → ele ainda está testando essa combinação;
ACCOUNT FOUND → achou uma combinação válida de usuário e senha.
Confirmando o acesso

Quando encontrei uma combinação válida, testei se realmente dava pra acessar algo com ela:

bash
smbclient -L //<IP_ALVO> -U <usuario_localizado>

Esse comando lista os compartilhamentos disponíveis pra aquele usuário — se aparecer alguma coisa, é sinal de que o acesso realmente funciona.

print do resultado em /images/smb-resultado.png

O que eu percebi de vulnerável

Olhando pra tudo que consegui fazer, dá pra perceber alguns problemas bem comuns:

as senhas usadas eram fracas e previsíveis — exatamente o tipo que qualquer wordlist básica já cobre;
nem o FTP nem o login web bloqueavam a conta depois de várias tentativas erradas, o que deixa a porta aberta pra um ataque automatizado rodar sem parar;
o SMB permitiu enumerar usuários sem nenhuma autenticação, o que já entrega de bandeja metade do trabalho pra quem for atacar depois;
em nenhum momento percebi qualquer tipo de alerta ou log chamando atenção pras tentativas repetidas.
Como eu mitigaria isso
Onde	O que eu faria
FTP	Tirar contas padrão, forçar senha forte, limitar tentativas, e se possível trocar por SFTP/FTPS
Web (DVWA)	Colocar rate limiting, CAPTCHA depois de algumas tentativas erradas, bloqueio temporário e MFA
SMB	Bloquear sessão anônima (null session), exigir senha forte, usar algo como fail2ban e segmentar a rede
Geral	Monitorar login, ter alerta pra tentativas repetidas, e usar MFA sempre que der
No fim das contas.
