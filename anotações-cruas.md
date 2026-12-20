Projeto 1

VMs instaladas e configuradas no VIrtual Box e na mesma rede interna (host-only)
Iniciei a VM do Meta e rodei um ip a para pegar o endereço IP da máquina
Meta com IP 192.168.56.101
Iniciei a VM do Kali e rodei um ping -c 3 192.168.56.101
(Kali aparentemente com IP 192.168.56.102)

Ataques simulados:

força bruta em FTP:
rodei um nmap -sV -p 21,22,80,445,139 192.168.56.101 para fazer uma varredura das portas dos protocolos mais comuns, com a VM do Meta como alvo
verificando que a porta FTP esta aberta, podemos tentar entrar com força bruta

para preparação criamos wordlists para usuários e para senhas
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt cria uma wordlist com nomes de usuário comuns
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt cria uma wordlist com senhas comuns

atacamos uando a ferramenta medusa, indicando o IP alvo, as wordlists pra usuarios e pra senhas, o serviço a ser atacado, e a quantidade de trheads. De forma que o código fica no modelo medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6 

o retorno vem com as todas tentativas de login, com todas combinações, categorizadas em ACCOUNT CHECK para tentativas falhas e ACCOUNT FOUND para tentativas com sucesso, mostrando também o usuário e a senha utilizada em cada tentativa.

Podemos verificar a efetividade da ferramenta copiando as credenciais da tentativa que obteve sucesso e tentando logar manualmente pelo terminal do kali linux rodando o comando simples ftp 192.168.56.101 e colocando tais credenciais

Medida de segurança seria passar a utilizar protocolos mais modernos como SFTP.

Ataque DVWA:
Abra, no navegador, o formulário web alvo do ataque. Então abra o menu inspecionar com o F12, vá na aba Network, faça uma tentativa de login, selecione o método post, abra a Request e veja o nome dos parâmetros que o sistema espera receber em cada tentativa de login, e anote-os(username, password, Login). Anote também a mensagem de falha de login (Login failed).

reaproveitando as wordlists criadas no ataque ftp, usaremos o comando medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -t 6

o retorno vem com as todas tentativas de login, com todas combinações, porém a partir da primeira tentativa com sucesso todas as seguintes retornam com falso-positivo. Desta forma, basta copiar as credenciais da primeira tentativa que obteve sucesso.

Medidas de seguranças seriam autenticação em múltiplos fatores, trava de tentativas sucessivas, captcha.


Ataque com Enumeração SMB:
Consistirá em encontrar um SMB ativo, descobrir usuários existentes no sistema e testar senhas fracas em todos eles, discretamente.
Usando a técnicas Password Spraying, que foca em testar poucas senhas em vários usuários para evitar chamar atenção.
Para selecionar as poucas senhas, precisamos de detalhes dos usuários que conseguiremos por enumeração utilizando o comando enum4linux -a 192.168.56.101 | tee enum4_outup.txt

Com essas informações criaremos uma wordlist com os comandos echo -e "user\nmsfadmin\nservice" > smb_users.txt e echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt

com isso o ataque com a medusa é feito com o comando medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50 

 o retorno vem no formato muito parecido com o do ataque ftp, então copiamos as credenciais a tentativa de sucesso e validamos logando com comando smbclient -L //192.168.56.101 -U msfadmin e digitando a senha da tentativa de sucesso.

medida de segurança restringir acesso à rede interna

