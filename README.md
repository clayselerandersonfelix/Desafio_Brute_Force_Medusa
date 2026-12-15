# Simulando Ataques de Brute Force de Senhas com Medusa e Kali Linux

**Bootcamp Cibersegurança do Zero à Prática – DIO/Santander**

> Laboratório educacional com máquinas virtuais isoladas. Os testes descritos foram realizados no ambiente controlado do próprio laboratório.

# Descrição do Desafio

Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (por exemplo, Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

- Configurar o ambiente: duas VMs (Kali Linux e Metasploitable 2) no VirtualBox, com rede interna (host-only).

- Executar ataques simulados: força bruta em FTP, automação de tentativas em formulário web (DVWA) e password spraying em SMB com enumeração de usuários.

- Documentar os testes: wordlists simples, comandos utilizados, validação de acessos e recomendações de mitigação.

# Ambiente de Testes

As máquinas virtuais para os testes foram criadas utilizando-se o VirtualBox v7.2.22, conforme segue:

VM Kali Linux v2026.3 [Atacante]



![Evidência do laboratório](images/evidencia_11.png)



![Evidência do laboratório](images/evidencia_09.png)

Setup Rede: Host-Only Adapter – IP: 192.168.56.103

VM Metasploitable v2.6.24 [sob ataque]



![Evidência do laboratório](images/evidencia_05.png)



![Evidência do laboratório](images/evidencia_01.png)

Setup Rede: Host-Only Adapter – IP: 192.168.56.102

# Executando Ataques Simulados:

## Força bruta em FTP

### 1.1. Alcançando a Máquina Vulnerável Metasploitable:

```bash
ping 192.168.56.102 -4
```



![Evidência do laboratório](images/evidencia_16.png)

### 1.2. Criando Arquivos de Usuários e Senhas Comuns:

- Listas de usuários e senhas para testes:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```



![Evidência do laboratório](images/evidencia_14.png)

### 1.3. Ataque de força bruta no serviço FTP utilizando-se a ferramenta medusa:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6 (com 6 threads)
```



![Evidência do laboratório](images/evidencia_10.png)

Username e Senha obtidos com sucesso

## Automação de tentativas em formulário web (DVWA)

### 2.1. Utilizando o servidor WEB vulnerável DVWA para testes e a ferramenta MEDUSA para o ataque de força bruta:

- No Kali, abrir o Firefox e digitar: http://192.168.56.102/dvwa/login.php para acessar a página DVWA;



![Evidência do laboratório](images/evidencia_02.png)

- Abrir a página do desenvolvedor: Botão direito --> Inspecionar (Inspect) ou tecla F12;

- Clicar em Network --> entrar com um username, password quaisquer (por exemplo, user1 e pass1) e clicar no login para executar um teste de acesso inválido;

- No campo Network, clicar na 1a mensagem (POST) e na janela à direita, clicar em Request e verificar as mesmas informações de username e password digitadas;

- Neste caso obtivemos as informações digitadas e a resposta da tentativa inválida do acesso na tela, no caso, "Login Failed" e assim podemos usar a Medusa para avaliar estas 3 condições.



![Evidência do laboratório](images/evidencia_17.png)

### 2.2. Criação de Wordlists:

- Listas de usuários e senhas para testes:

```bash
echo -e "user\nadmin\nmsfadmin\nroot" > users.txt
```

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```



![Evidência do laboratório](images/evidencia_12.png)

### 2.3. Utilizando a ferramenta medusa para simular Combinações de Acesso:

- comando para fazer o brute force na página WEB DVWA:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
```

-m PAGE:'/dvwa/login.php' \

-m FORM:'username=^USER^&password=^PASS^&Login=Login' \

-m 'FAIL=Login failed' -t 6



![Evidência do laboratório](images/evidencia_07.png)

Username (admin) e Senha (password) obtidos com sucesso



![Evidência do laboratório](images/evidencia_06.png)

Acesso válido a página WEB DVWA - usename: admin / password: password

## Password Spraying em protocolo SMB com enumeração de usuários

O SMB (Server Message Block) é um protocolo de rede cliente-servidor usado para compartilhar arquivos, pastas, impressoras e outros recursos entre computadores, comum em redes Windows e Linux. Geralmente opera na porta 445 , mas em sistemas legados, opera na porta 139. As versões SMB 1.0 e o CIFS são antigas e inseguras, já as versões da família SMB 3.x trazem criptografia e melhor desempenho.

O teste de Password Spraying está sendo simulado num cenário corporativo, com SMB mal configurado, através de um servidor na VM Metasploitable.

3.1 Realizando a enumeração através da ferramenta "enum4linux" (enviando o resultado para o arquivo “enum4_output.txt” para melhor visualização da resposta):

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```



![Evidência do laboratório](images/evidencia_03.png)

Início do comando ...



![Evidência do laboratório](images/evidencia_15.png)

Usuários descobertos ...



![Evidência do laboratório](images/evidencia_08.png)

Pastas e recursos compartilhados na rede ...

3.2 Criando uma Lista de Usuários e Senhas

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```



![Evidência do laboratório](images/evidencia_04.png)

3.3 Realizando o ataque de Password Spraying com a ferramenta medusa:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```



![Evidência do laboratório](images/evidencia_18.png)

Username e senha obtidos com sucesso

-t 2 (minúsculo): Define que serão usadas 2 threads (conexões simultâneas) por host, ou seja, para cada máquina atacada, a medusa fará apenas 2 tentativas de login ao mesmo tempo.

-T 50 (maiúsculo): Define que a medusa vai atacar até 50 hosts (alvos) simultaneamente.

3.4 Testando o Acesso ao Servidor Utilizando Smbclient

```bash
smbclient -L //192.168.56.102 -U msfadmin
```



![Evidência do laboratório](images/evidencia_13.png)

Acesso ao servidor realizado com sucesso ...

# Recomendações de Mitigação

Com a realização destas simulações de ataques de força bruta, podemos entender melhor seus comportamentos e reações através das análises das respostas obtidas das ferramentas utilizadas.

Desta forma, algumas mitigações podem (e devem) ser implementadas de maneira a corrigir, melhorar ou aumentar a segurança, aplicando controles nos níveis estrutural e comportamental, como as seguir:

- políticas de senhas fortes;

- bloqueio automático de IP’s e/ou temporário de conta após múltiplas falhas de autenticação;

- bloqueio de portas e serviços não utilizados;

- utilizar múltiplos fatores de autenticação;

- implementar desafios de captcha;

- autenticação baseada em chaves criptográficas;

- desativação de contas padrão e administrativas;

- segmentação de rede;

- uso de VPN ou Bastion Host (Jump Server);

- implementar WAF (Web Application Firewall);

- geobloqueio;

- implementação de honeypots;

- monitoramento contínuo e inteligente;

- realizar auditorias periódicas com ferramentas de simulação de ataques e scanners.

# Links Úteis

- VirtualBox

- https://www.virtualbox.org/wiki/Downloads

- Metasploitable

- https://sourceforge.net/projects/metasploitable/

- Kali Linux (para VirtualBox)

- https://www.kali.org/get-kali/#kali-virtual-machines

- Projeto DVWA no GitHub

- https://github.com/digininja/DVWA

---

## Observação

As capturas de tela foram extraídas do documento original e estão na pasta `images/`. Para publicar no GitHub, mantenha o arquivo `README.md` e a pasta `images/` no mesmo diretório do repositório.
