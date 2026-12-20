# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

> [!WARNING]
> **Aviso Ético:** Todos os testes e comandos documentados neste repositório foram executados exclusivamente em um **ambiente de laboratório controlado e isolado** (máquinas virtuais em rede *Host-Only*), com fins estritamente educacionais para estudo de segurança ofensiva e defensiva.

Este projeto documenta a prática de ataques de força bruta e *password spraying* contra serviços vulneráveis em um ambiente controlado, utilizando **Kali Linux**, **Metasploitable 2** (incluindo **DVWA**) e a ferramenta **Medusa**, além de apresentar medidas de mitigação para cada cenário.

---

## 1. Ambiente e Configuração de Rede

As duas máquinas virtuais foram configuradas no **VirtualBox** utilizando uma rede interna isolada (**Host-Only**), garantindo que nenhum tráfego saia para a rede externa:

- **Alvo (Metasploitable 2):** IP `192.168.56.101` (verificado com `ip a`).
- **Atacante (Kali Linux):** IP `192.168.56.102`.

Antes de iniciar os testes, foi validada a conectividade entre as VMs a partir do Kali Linux:

```bash
ping -c 3 192.168.56.101
```

---

## 2. Cenários de Ataque Simulados

### 2.1. Força Bruta em FTP

#### Reconhecimento
Foi realizada uma varredura com o `nmap` nas portas dos protocolos mais comuns para identificar serviços ativos no alvo:

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.101
```

Ao confirmar que a porta **21 (FTP)** estava aberta, seguiu-se para o ataque de força bruta.

#### Preparação das Wordlists
Criação de wordlists simples de usuários e senhas comuns:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

#### Execução do Ataque
Utilizando o `medusa`, indicando o IP alvo (`-h`), a wordlist de usuários (`-U`), a wordlist de senhas (`-P`), o módulo do serviço (`-M ftp`) e a quantidade de *threads* (`-t 6`):

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

**Análise do retorno:** O Medusa exibe as tentativas de login testando as combinações, categorizadas em `ACCOUNT CHECK` (tentativas falhas) e `ACCOUNT FOUND` (tentativa bem-sucedida), exibindo o usuário e a senha correspondentes.

#### Validação de Acesso
Para confirmar a efetividade do ataque, foi realizado o login manual via terminal do Kali Linux utilizando as credenciais encontradas:

```bash
ftp 192.168.56.101
```

#### Medidas de Mitigação
- Substituir o protocolo FTP (que trafega credenciais em texto claro) por protocolos seguros e criptografados, como **SFTP** ou **FTPS**.
- Aplicar políticas de senhas fortes e bloqueio temporário após múltiplas falhas (ex.: `fail2ban`).

---

### 2.2. Automação em Formulário Web (DVWA)

#### Mapeamento do Formulário
1. Acessar o formulário de login do **DVWA** no navegador.
2. Abrir as ferramentas de desenvolvedor (**F12**) e ir até a aba **Network**.
3. Realizar uma tentativa de login inválida, selecionar a requisição com método **POST** e inspecionar o corpo (*Request*) para identificar os parâmetros esperados pelo sistema: `username`, `password` e `Login`.
4. Anotar a mensagem de erro retornada na página (`Login failed`).

#### Execução do Ataque
Reaproveitando as wordlists criadas anteriormente (`users.txt` e `pass.txt`):

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -t 6
```

> **Observação:** Dependendo da versão do Medusa instalada, o módulo para formulários HTML pode ser `web-form` (com opções `FORM`, `FORM-DATA` e `DENY-SIGNAL`). Além disso, ao executar o teste sem interromper no primeiro acerto (flag `-F`), após a primeira tentativa bem-sucedida, as tentativas seguintes podem gerar falsos positivos devido ao comportamento da sessão/redirecionamento. Por isso, deve-se utilizar as credenciais da **primeira** ocorrência válida.

#### Validação de Acesso
Testar manualmente no navegador a primeira credencial válida retornada pela ferramenta para confirmar o acesso ao painel do DVWA.

#### Medidas de Mitigação
- Implementar **Autenticação em Múltiplos Fatores (MFA)**.
- Configurar **bloqueio ou atraso progressivo (*rate limiting*)** após tentativas sucessivas de login inválido.
- Utilizar **CAPTCHA** para dificultar a automação de requisições.

---

### 2.3. Password Spraying em SMB com Enumeração de Usuários

O objetivo deste cenário é identificar o serviço **SMB** ativo, enumerar usuários existentes no sistema e testar poucas senhas fracas em todos eles de forma discreta (*Password Spraying*), reduzindo o risco de bloqueio de contas ou detecção imediata.

#### Enumeração de Usuários
Para levantar informações sobre os usuários do alvo, foi utilizado o `enum4linux`, salvando a saída em arquivo para análise:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

#### Preparação das Wordlists
Com base nos usuários identificados na enumeração, foram criadas listas enxutas para o *password spraying*:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

#### Execução do Ataque
Execução do Medusa utilizando o módulo `smbnt` com menor paralelismo por host (`-t 2`) para manter o ataque mais discreto:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

> **Nota:** A opção `-t` define o número de *threads* simultâneas por host, enquanto `-T` define o máximo de hosts testados em paralelo (neste laboratório há apenas 1 host alvo).

#### Validação de Acesso
Após identificar uma credencial válida no retorno do Medusa, o acesso foi validado listando os compartilhamentos SMB com o `smbclient`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

*(Informar a senha obtida no ataque quando solicitado.)*

#### Medidas de Mitigação
- **Restringir o acesso ao SMB apenas à rede interna**, bloqueando portas `139` e `445` no firewall para redes externas/não confiáveis.
- Desativar versões legadas do protocolo (como **SMBv1**), remover contas padrão/desnecessárias e aplicar políticas de senhas robustas.

---

## 3. Estrutura Sugerida do Repositório

```text
.
├── README.md
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── images/          # (Opcional) Capturas de tela dos comandos e validações
```
