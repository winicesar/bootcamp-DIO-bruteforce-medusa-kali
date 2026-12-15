# bootcamp-DIO-bruteforce-medusa-kali# Ataque de Força Bruta com Medusa e Kali Linux

Projeto prático do desafio DIO sobre ataques de força bruta e password spraying em um ambiente controlado, com documentação das etapas, evidências e medidas de mitigação.

> Todo o laboratório foi executado em máquinas virtuais locais (VirtualBox), em rede host-only, sem qualquer alvo fora do ambiente de estudo.

## Ambiente

| Item | Detalhes |
|------|----------|
| Atacante | Kali Linux (VM) |
| Alvo | Metasploitable 2 (VM, intencionalmente vulnerável) |
| Aplicação web | DVWA (Damn Vulnerable Web App), nível de segurança *high* |
| Virtualização | Oracle VirtualBox |
| Rede | Host-only (`192.168.56.0/24`) |
| IP do alvo | `192.168.56.101` |

Após iniciar o Metasploitable 2, o comando `ip a` confirma a interface `eth0` com o IP `192.168.56.101`:

![Metasploitable 2 com IP configurado](images/02-ambiente-metasploitable.png)

## 1. Verificação de conectividade

```bash
ping -c 3 192.168.56.101
```

Resultado: 3 pacotes transmitidos, 3 recebidos, 0% de perda, com tempo médio de cerca de 6 ms.

![Ping do Kali para o alvo](images/03-ping-kali.png)

## 2. Reconhecimento de serviços

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

| Porta | Estado | Serviço | Versão |
|-------|--------|---------|--------|
| 21/tcp | open | ftp | vsftpd 2.3.4 |
| 22/tcp | open | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 (protocolo 2.0) |
| 80/tcp | open | http | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | open | netbios-ssn | Samba smbd 3.X - 4.X (workgroup WORKGROUP) |
| 445/tcp | open | netbios-ssn | Samba smbd 3.X - 4.X (workgroup WORKGROUP) |

O Nmap também identificou o sistema como Linux. Os serviços FTP e HTTP são candidatos para testes de autenticação.

![Resultado do Nmap](images/04-nmap-servicos.png)

## 3. Teste manual no FTP

```bash
ftp 192.168.56.101
```

O serviço respondeu com o banner `220 (vsFTPd 2.3.4)` e pediu o usuário:

![Conexão FTP](images/05-ftp-conexao.png)

Tentativa com o usuário `winicius` e senha incorreta:

![Login falhou](images/06-ftp-login-falha.png)

O servidor retornou `530 Login incorrect`, confirmando que a autenticação rejeita credenciais inválidas.

## 4. Criação das wordlists

Criei duas listas simples com credenciais comuns e padrões conhecidos do Metasploitable 2:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > usuario.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > senhas.txt
```

![Criação das wordlists](images/07-wordlists.png)

## 5. Força bruta no FTP com Medusa

```bash
medusa -h 192.168.56.101 -U usuario.txt -P senhas.txt -M ftp
```

O Medusa testou as combinações em paralelo e encontrou uma credencial válida:

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

![Saída do Medusa no FTP](images/08-medusa-ftp.png)

| Campo | Valor |
|-------|-------|
| Serviço | FTP (vsFTPd 2.3.4) |
| Usuários testados | 4 (`user`, `msfadmin`, `admin`, `root`) |
| Senhas testadas | 4 (`123456`, `password`, `qwerty`, `msfadmin`) |
| Combinações testadas | 16 |
| Credencial encontrada | `msfadmin` / `msfadmin` |

## 6. Força bruta em formulário web (DVWA)

### 6.1 Análise da requisição de login

Acessei a página de login do DVWA em `http://192.168.56.101/dvwa/login.php`:

![Página de login do DVWA](images/09-dvwa-login.png)

Com as Ferramentas de Desenvolvedor do Firefox (aba Network), observei o envio do formulário. O login é feito por `POST` no próprio `login.php`:

![Requisições na aba Network](images/10-dvwa-rede-post.png)

Os dados enviados aparecem na aba *Request*, nos campos `username` e `password`. Esses nomes são necessários para montar a configuração do Medusa:

![Form data da requisição](images/11-dvwa-form-data.png)

> Observação: o código `302` indica apenas um redirecionamento, e ele aparece também em tentativas que falham. Por isso, o sucesso deve ser confirmado pelo conteúdo da página, e não só pelo status HTTP.

### 6.2 Tentativa com Medusa no módulo HTTP

```bash
medusa -h 192.168.56.101 -U usuario.txt -P senhas.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

![Saída do Medusa no módulo HTTP](images/12-medusa-http.png)

**Análise do resultado:** o Medusa exibiu avisos `WARNING: Invalid method: PAGE` e `Invalid method: FORM`, o que indica que os parâmetros `-m` não foram interpretados como esperado. Sem a configuração correta do formulário, o Medusa não consegue diferenciar uma tentativa válida de uma inválida, e marcou várias combinações como `[SUCCESS]` (`user:password`, `user:123456`, `msfadmin:qwerty`, `admin:123456`, entre outras). Esses resultados são **falsos positivos** e não foram considerados válidos.

### 6.3 Verificação manual da credencial

Para confirmar o resultado, testei a credencial `admin` / `password` diretamente no navegador. O login foi bem-sucedido e o DVWA exibiu a mensagem *"You have logged in as 'admin'"*, com Security Level *high*:

![Login bem-sucedido no DVWA](images/13-dvwa-logado.png)

Credencial válida confirmada: **`admin` / `password`**.

## 7. Enumeração SMB

Executei o enum4linux para levantar informações do serviço SMB sem credenciais:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

**Resultados:**

- O servidor permitiu sessão anônima (usuário e senha vazios).
- Foram listadas 40 contas do sistema, entre elas `root`, `msfadmin`, `user`, `postgres` e `ftp`.
- Compartilhamentos encontrados: `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`. O compartilhamento `tmp` pôde ser mapeado e listado.
- Sistema identificado: Samba 3.0.20-Debian, nome NetBIOS `METASPLOITABLE`.

A seção de política de senhas não retornou dados nessa execução.

**Vulnerabilidade:** a enumeração anônima expõe nomes de usuários e compartilhamentos a qualquer host da rede, o que facilita ataques posteriores de força bruta.

**Mitigação:** desabilitar sessões nulas no Samba (`restrict anonymous = 2`), remover compartilhamentos desnecessários e com acesso aberto (como `tmp`) e restringir o acesso ao SMB por firewall.

## 8. Resumo dos resultados

| Serviço | Credencial válida confirmada | Observação |
|---------|------------------------------|------------|
| FTP (vsFTPd 2.3.4) | `msfadmin` / `msfadmin` | Encontrada pelo Medusa e aceita no serviço |
| HTTP (DVWA) | `admin` / `password` | Confirmada manualmente no navegador |
| SMB (Samba 3.0.20) | Sem credencial | Sessão anônima permitida; 40 usuários e 5 compartilhamentos enumerados |

## 9. Vulnerabilidades identificadas

- **Credenciais padrão ou fracas:** `msfadmin/msfadmin` e `admin/password` são senhas triviais e presentes em listas de ataque comuns.
- **Ausência de bloqueio por tentativas:** o FTP e o formulário web aceitaram sequências de tentativas sem bloquear o IP ou a conta.
- **Serviço desatualizado:** o vsFTPd 2.3.4 é uma versão antiga e conhecida por problemas de segurança.
- **Sem política de senhas:** senhas curtas e de dicionário são aceitas.

## 10. Medidas de mitigação

- Trocar senhas padrão e aplicar política de senhas fortes (tamanho mínimo, complexidade, sem palavras de dicionário).
- Bloquear ou atrasar tentativas repetidas de login, com `fail2ban`, limites no próprio serviço ou CAPTCHA no formulário web.
- Desabilitar serviços desnecessários (FTP) ou substituí-los por alternativas criptografadas, como SFTP.
- Usar HTTPS nas aplicações web, para que credenciais não trafeguem em texto puro.
- Atualizar o software para versões suportadas e monitorar avisos de segurança.
- Usar autenticação por chave (SSH) em vez de senha quando possível, e autenticação multifator em aplicações web.
- Monitorar logs de autenticação para detectar padrões de tentativas em massa.

## 11. Aprendizados

- Entendi como ferramentas de força bruta funcionam em paralelo e por que wordlists curtas já encontram senhas fracas.
- Aprendi a usar as Ferramentas de Desenvolvedor para identificar campos de formulário, método e destino de uma requisição de login.
- Percebi que um resultado `[SUCCESS]` do Medusa precisa ser validado. Uma configuração incorreta gera falsos positivos, e a confirmação manual foi essencial.
- Aprendi a documentar cada etapa com evidências, o que facilita revisão e reprodução.

## Aviso

Este projeto foi executado apenas em um ambiente de laboratório local, criado para fins educacionais. Não utilize estas técnicas contra sistemas sem autorização explícita.
