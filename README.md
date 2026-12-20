# Ataques de Força Bruta com Medusa em Ambiente Controlado

Projeto prático do desafio da **DIO**: simular ataques de força bruta com o **Kali Linux** e a ferramenta **Medusa** contra um ambiente vulnerável (**Metasploitable 2** + **DVWA**), documentando os comandos, as evidências e as medidas de mitigação.

> ⚠️ **Aviso:** todos os testes foram feitos em um laboratório isolado, em máquinas virtuais de minha propriedade. Força bruta contra sistemas de terceiros sem autorização é crime. Este material é exclusivamente educacional.

---

## 1. Ambiente

| Máquina | Papel | Observação |
|---|---|---|
| **Kali Linux** | Atacante | Medusa, enum4linux, smbclient |
| **Metasploitable 2** | Alvo vulnerável | IP `192.168.56.101`, login `msfadmin` / `msfadmin` |

As duas VMs foram configuradas no VirtualBox em rede **host-only** (`vboxnet0`, faixa `192.168.56.0/24`). Assim elas se comunicam entre si, mas ficam **isoladas**: nenhum terceiro acessa as máquinas sem estar na mesma rede, e o alvo vulnerável nunca fica exposto à internet.

> Nos comandos abaixo, `IP_ALVO` corresponde a `192.168.56.101` (o Metasploitable 2).

---

## 2. Reconhecimento com Nmap

Antes de qualquer ataque, é preciso descobrir **quais serviços estão rodando** no alvo. O `nmap` com `-sV` faz a varredura de portas e identifica a versão de cada serviço:

```bash
nmap -sV IP_ALVO
```

![Varredura de portas com Nmap](images/00-nmap.png)

A varredura revela os serviços que serão alvo da força bruta: **21/ftp** (vsftpd 2.3.4), **80/http** (Apache, onde roda o DVWA) e **139/445** (Samba/SMB), além de vários outros serviços vulneráveis típicos do Metasploitable 2. É esse mapeamento que orienta as próximas etapas.

---

## 3. Wordlists

Para os testes foram criadas wordlists simples com usuários e senhas comuns. As duas primeiras são usadas no FTP e no DVWA; as duas últimas, específicas para o password spraying em SMB:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

As wordlists usadas estão na pasta [`/wordlists`](wordlists).

---

## 4. Força bruta em FTP

O comando abaixo usa as wordlists criadas para realizar força bruta no módulo **FTP**, com 6 tentativas simultâneas (`-t 6`):

```bash
medusa -h IP_ALVO -U users.txt -P pass.txt -M ftp -t 6
```

O Medusa faz as requisições e retorna quais combinações deram certo e quais falharam:

![Força bruta FTP com Medusa](images/01-ftp-brute.png)

**Validação do acesso:** logando no FTP com a credencial encontrada, para confirmar que não é falso positivo:

```bash
ftp IP_ALVO
# Name: msfadmin
# Password: msfadmin
```

![Login FTP bem-sucedido](images/02-ftp-login.png)

O `230 Login successful` e a possibilidade de executar comandos (`ls`, `pwd`) confirmam o acesso real ao servidor.

---

## 5. Força bruta em formulário web (DVWA)

Agora as mesmas wordlists são usadas contra o formulário de login do **DVWA**, via HTTP. O comando identifica a página (`/dvwa/login.php`), indica os campos a serem preenchidos e especifica a mensagem de falha (`Login failed`) para o Medusa distinguir sucesso de erro:

```bash
medusa -h IP_ALVO -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

![Força bruta DVWA com Medusa](images/03-dvwa-brute.png)

**Validação do acesso:** logando no DVWA pelo navegador com a credencial encontrada (`admin` / `password`):

![Login no DVWA bem-sucedido](images/04-dvwa-login.png)

O acesso à página inicial do DVWA ("Welcome to Damn Vulnerable Web Application!") confirma que a credencial funciona.

---

## 6. Password spraying em SMB com enumeração de usuários

O **SMB** é um protocolo de compartilhamento de recursos entre máquinas em rede interna.

### 6.1 Enumeração com enum4linux

Primeiro, o `enum4linux` é usado para identificar usuários e dados da porta SMB:

![Enumeração com enum4linux](images/05-enum4linux.png)

A ferramenta mostra, por exemplo, os **user IDs** registrados e o **RID** de cada um. O comando abaixo faz a varredura completa e salva o resultado em um arquivo:

```bash
enum4linux -a IP_ALVO | tee enum.txt
```

### 6.2 Password spraying

Com os usuários descobertos, realiza-se o **password spraying** usando as wordlists `smb_users.txt` e `senhas_spray.txt` criadas na seção 3. Em vez de testar várias senhas em um único usuário, testa-se a **mesma senha em vários usuários diferentes** (evitando o bloqueio por excesso de tentativas). Aqui com 2 tarefas por host (`-t 2`):

```bash
medusa -h IP_ALVO -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Password spraying SMB](images/06-smb-spray.png)

**Validação do acesso:** confirmando que o usuário encontrado realmente acessa os compartilhamentos:

```bash
smbclient -L IP_ALVO -U usuario
```

![Validação com smbclient](images/07-smbclient.png)

O retorno lista os compartilhamentos e informações de versão, confirmando o login bem-sucedido.

---

## 7. Recomendações de mitigação

Os ataques demonstrados só funcionam por causa de más práticas comuns. As principais medidas de prevenção:

1. **Senhas fortes e únicas:** a força bruta depende de senhas previsíveis; senhas longas e aleatórias tornam o ataque inviável.
2. **Bloqueio após tentativas falhas:** políticas de *lockout* e ferramentas como `fail2ban` barram o atacante depois de poucas tentativas, derrubando tanto a força bruta quanto o password spraying.
3. **Autenticação multifator (MFA):** mesmo com a senha correta, o acesso é barrado sem o segundo fator.
4. **Reduzir a superfície de ataque:** manter os serviços e protocolos atualizados e fechar/desativar portas e serviços que não estão em uso (ex.: FTP e Telnet em texto puro).

---

## 8. Conclusão

O laboratório demonstrou, de ponta a ponta, como um atacante enumera serviços e realiza força bruta e password spraying contra FTP, um formulário web (DVWA) e SMB, validando cada acesso obtido. Mais importante, evidencia por que senhas fracas e serviços expostos são um risco real, e como medidas simples (senhas fortes, lockout, MFA e redução da superfície de ataque) neutralizam esses ataques.
