# 🔐 Laboratório de Cibersegurança

## Simulando Ataques de Brute Force com Medusa e Kali Linux

![Kali Linux](https://img.shields.io/badge/Kali_Linux-Security-blue?logo=kalilinux)
![Medusa](https://img.shields.io/badge/Medusa-Brute_Force-orange)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-blue?logo=virtualbox)
![Status](https://img.shields.io/badge/Status-Concluído-success)

Projeto prático desenvolvido durante o **Bootcamp Cibersegurança do Zero à Prática — DIO / Santander**, com o objetivo de compreender, em um ambiente controlado, como funcionam os ataques de força bruta (*Brute Force*) e como identificar possíveis vulnerabilidades em serviços de rede.

O laboratório utiliza o **Kali Linux**, a ferramenta **Medusa** e uma máquina vulnerável **Metasploitable 2**, permitindo realizar testes controlados de autenticação nos serviços FTP, HTTP (DVWA) e SMB.

> ⚠️ **Aviso:** Todos os testes descritos neste projeto foram realizados em ambiente virtual próprio e isolado. Nunca execute técnicas de força bruta contra sistemas, redes ou serviços sem autorização expressa dos responsáveis.

---

## 📑 Sumário

- [1. 🎯 Objetivos do projeto](#objetivos)
- [2. 🛠️ Tecnologias e ferramentas](#tecnologias)
- [3. 🖥️ Arquitetura do laboratório](#arquitetura)
- [4. ⚙️ Preparação do ambiente](#preparacao)
- [5. 🔑 Teste de força bruta no FTP](#ftp)
- [6. 🌐 Teste de força bruta no DVWA](#dvwa)
- [7. 📁 Enumeração e teste no SMB](#smb)
- [8. 📊 Resultados obtidos](#resultados)
- [9. 🛡️ Recomendações de segurança](#seguranca)
- [10. 🎓 Aprendizados](#aprendizados)
- [11. 📸 Evidências do laboratório](#evidencias)
- [12. 📚 Referências](#referencias)

---

<a id="objetivos"></a>
## 🎯 1. Objetivos do projeto

O objetivo principal deste laboratório é demonstrar, de maneira prática, como ferramentas de auditoria podem ser utilizadas para avaliar a segurança dos mecanismos de autenticação.

Durante o desenvolvimento foram realizados os seguintes procedimentos:

- Preparação de um ambiente virtualizado para testes de segurança.
- Configuração da comunicação entre Kali Linux e Metasploitable 2.
- Criação de listas de usuários e senhas (*wordlists*).
- Execução de testes de força bruta utilizando Medusa.
- Inspeção de requisições HTTP por meio das ferramentas de desenvolvedor do navegador.
- Enumeração de informações disponíveis no serviço SMB.
- Identificação de credenciais válidas no ambiente de laboratório.
- Análise de medidas preventivas contra ataques de força bruta.

<a id="tecnologias"></a>
## 🛠️ 2. Tecnologias e ferramentas

| Tecnologia / Ferramenta | Finalidade |
|---|---|
| VirtualBox 7.2.22 | Virtualização das máquinas |
| Kali Linux 2026.3 | Sistema operacional utilizado nos testes |
| Metasploitable 2 | Máquina virtual vulnerável para laboratório |
| Medusa | Ferramenta para testes de autenticação |
| DVWA | Aplicação web vulnerável para testes |
| enum4linux | Enumeração de informações SMB |
| smbclient | Cliente para interação com compartilhamentos SMB |
| Wordlists | Listas de usuários e senhas para os testes |

<a id="arquitetura"></a>
## 🖥️ 3. Arquitetura do laboratório

O ambiente foi construído utilizando duas máquinas virtuais no VirtualBox, conectadas por uma rede do tipo **Host-Only**.

Essa configuração permite a comunicação entre as máquinas virtuais sem expor diretamente os serviços vulneráveis à rede externa.

### Endereçamento IP

| Máquina | Sistema | Endereço IP |
|---|---|---|
| Máquina atacante | Kali Linux | `192.168.56.103` |
| Máquina alvo | Metasploitable 2 | `192.168.56.102` |

### Diagrama da arquitetura

```mermaid
flowchart LR
    K["Kali Linux<br/>192.168.56.103<br/>Medusa / enum4linux / smbclient"]
    N(("Rede Host-Only<br/>VirtualBox"))
    M["Metasploitable 2<br/>192.168.56.102<br/>FTP / SMB / DVWA"]

    K <--> N
    N <--> M
```

A máquina Kali Linux foi utilizada para executar as ferramentas de análise e os testes de autenticação. A máquina Metasploitable 2 disponibilizou os serviços vulneráveis utilizados nos experimentos.

<a id="preparacao"></a>
## ⚙️ 4. Preparação do ambiente

Antes de iniciar os testes, foi necessário verificar a comunicação entre as máquinas virtuais.

No Kali Linux, foi executado:

```bash
ping 192.168.56.102 -4
```

A resposta positiva ao comando confirmou a conectividade entre a máquina de testes e o alvo.

Os experimentos foram realizados separadamente para cada serviço, utilizando listas de usuários e senhas específicas.

<a id="ftp"></a>
## 🔑 5. Teste de força bruta no FTP

O primeiro experimento teve como objetivo avaliar a autenticação do serviço FTP disponibilizado pela máquina Metasploitable 2.

### 5.1. Criação das wordlists

Foi criada uma lista de possíveis usuários:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

Em seguida, foi criada uma lista de possíveis senhas:

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

### 5.2. Execução do Medusa

Com as listas preparadas, foi executado o seguinte comando:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

**Parâmetros utilizados:**

| Parâmetro | Descrição |
|---|---|
| `-h` | Endereço IP do host alvo |
| `-U` | Arquivo contendo os nomes de usuários |
| `-P` | Arquivo contendo as senhas |
| `-M ftp` | Define o módulo FTP |
| `-t 6` | Define a quantidade de tarefas simultâneas |

O Medusa realizou as tentativas de autenticação utilizando as combinações disponíveis nas listas.

<a id="dvwa"></a>
## 🌐 6. Teste de força bruta no DVWA

O segundo experimento foi realizado na aplicação **Damn Vulnerable Web Application (DVWA)**, disponibilizada pela máquina Metasploitable 2.

O objetivo foi compreender como os testes de força bruta podem ser executados em formulários de autenticação HTTP.

### 6.1. Acesso à aplicação

A aplicação foi acessada pelo navegador do Kali Linux:

```text
http://192.168.56.102/dvwa/login.php
```

### 6.2. Inspeção da requisição HTTP

Para identificar os parâmetros utilizados no processo de autenticação, foram utilizadas as ferramentas de desenvolvedor do navegador.

Na aba **Network**, foi analisada a requisição POST enviada durante uma tentativa de login.

Essa inspeção permitiu identificar os campos utilizados no formulário, necessários para configurar corretamente o módulo HTTP do Medusa.

### 6.3. Criação das wordlists

Lista de usuários:

```bash
echo -e "user\nadmin\nmsfadmin\nroot" > users.txt
```

Lista de senhas:

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

### 6.4. Execução do Medusa

O comando utilizado foi:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

**Principais parâmetros:**

| Parâmetro | Descrição |
|---|---|
| `-M http` | Utiliza o módulo HTTP |
| `PAGE` | Define a página de autenticação |
| `FORM` | Define os campos enviados no formulário |
| `^USER^` | Marcador substituído pelo usuário da wordlist |
| `^PASS^` | Marcador substituído pela senha da wordlist |
| `FAIL` | Define a mensagem que indica falha de autenticação |
| `-t 6` | Define seis tarefas simultâneas |

### 6.5. Validação do resultado

Durante o experimento, o Medusa identificou a combinação de credenciais:

| Campo | Resultado |
|---|---|
| Usuário | `admin` |
| Senha | `password` |

O resultado foi validado por meio de uma tentativa de autenticação na aplicação DVWA.

<a id="smb"></a>
## 📁 7. Enumeração e teste no SMB

O terceiro experimento foi direcionado ao serviço **SMB (Server Message Block)**, utilizado para compartilhamento de arquivos e recursos em redes.

O objetivo foi identificar informações disponíveis no serviço e avaliar a segurança da autenticação.

### 7.1. Enumeração com enum4linux

Inicialmente, foi utilizada a ferramenta enum4linux para coletar informações disponibilizadas pelo serviço SMB:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

O parâmetro `-a` solicita uma enumeração abrangente das informações disponíveis.

O resultado foi armazenado no arquivo `enum4_output.txt` para posterior análise.

### 7.2. Criação das wordlists

Lista de usuários:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

Lista de senhas:

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

### 7.3. Execução do Medusa

Para avaliar a autenticação SMB, foi executado:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Parâmetros utilizados:**

| Parâmetro | Descrição |
|---|---|
| `-M smbnt` | Utiliza o módulo SMBNT |
| `-U` | Arquivo de usuários |
| `-P` | Arquivo de senhas |
| `-t 2` | Duas tarefas simultâneas por host |
| `-T 50` | Limite de hosts processados simultaneamente |

O teste permitiu identificar credenciais válidas no ambiente de laboratório.

### 7.4. Verificação com smbclient

Para complementar a análise, foi utilizado o smbclient para consultar os compartilhamentos disponibilizados pelo servidor:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

Esse procedimento permitiu verificar a possibilidade de interação com o serviço SMB utilizando as credenciais identificadas.

<a id="resultados"></a>
## 📊 8. Resultados obtidos

Os experimentos demonstraram como serviços com mecanismos de autenticação vulneráveis podem ser avaliados por meio de ferramentas automatizadas.

| Serviço | Ferramenta | Resultado |
|---|---|---|
| FTP | Medusa | Testes de autenticação executados |
| HTTP / DVWA | Medusa | Credenciais `admin/password` identificadas e validadas |
| SMB | enum4linux | Enumeração de informações do serviço |
| SMB | Medusa | Credenciais válidas identificadas |
| SMB | smbclient | Consulta aos compartilhamentos disponíveis |

Os resultados reforçam a importância de políticas adequadas de autenticação, controle de acesso e monitoramento dos serviços de rede.

<a id="seguranca"></a>
## 🛡️ 9. Recomendações de segurança

Com base nos experimentos realizados, algumas medidas podem reduzir significativamente os riscos relacionados a ataques de força bruta.

### Autenticação e controle de acesso

- Utilizar senhas fortes, únicas e com tamanho adequado.
- Evitar senhas padrão ou facilmente previsíveis.
- Implementar autenticação multifator (MFA).
- Desabilitar contas padrão e contas administrativas desnecessárias.
- Aplicar políticas de bloqueio temporário após sucessivas tentativas inválidas.
- Utilizar mecanismos de CAPTCHA quando apropriado.

### Proteção da infraestrutura

- Desabilitar serviços e portas que não estejam em uso.
- Restringir o acesso aos serviços por meio de regras de firewall.
- Implementar segmentação de rede.
- Utilizar VPN ou Bastion Host para acesso administrativo remoto.
- Manter sistemas operacionais e aplicações atualizados.
- Utilizar WAF para proteção de aplicações web, quando aplicável.

### Monitoramento e prevenção

- Monitorar tentativas consecutivas de autenticação malsucedidas.
- Implementar alertas para comportamentos suspeitos.
- Realizar auditorias periódicas de segurança.
- Utilizar ferramentas de análise de vulnerabilidades.
- Considerar soluções de detecção, como honeypots, para identificar atividades suspeitas.

<a id="aprendizados"></a>
## 🎓 10. Aprendizados

A realização deste laboratório proporcionou experiência prática em diferentes aspectos da segurança da informação.

Entre os principais aprendizados, destaco:

- Preparação de ambientes virtuais isolados para testes de segurança.
- Configuração de comunicação entre máquinas virtuais.
- Utilização do Kali Linux como plataforma de análise de segurança.
- Aplicação prática da ferramenta Medusa.
- Criação e utilização de wordlists.
- Análise de requisições HTTP e formulários de autenticação.
- Enumeração de informações em serviços SMB.
- Identificação de riscos associados a credenciais fracas.
- Compreensão de medidas preventivas contra ataques de força bruta.

O projeto também reforçou a importância de compreender as técnicas utilizadas em ataques para desenvolver estratégias mais eficientes de prevenção, detecção e resposta a incidentes.

<a id="evidencias"></a>
## 📸 11. Evidências do laboratório

A seguir estão organizadas as evidências visuais dos procedimentos realizados durante o laboratório.

As imagens estão armazenadas no diretório `images/` deste repositório.

### Preparação e configuração do ambiente

![Evidência 11](images/evidencia_11.png)

![Evidência 09](images/evidencia_09.png)

![Evidência 05](images/evidencia_05.png)

![Evidência 01](images/evidencia_01.png)

### Testes de autenticação FTP

![Evidência 16](images/evidencia_16.png)

![Evidência 14](images/evidencia_14.png)

![Evidência 10](images/evidencia_10.png)

### Testes de autenticação HTTP / DVWA

![Evidência 02](images/evidencia_02.png)

![Evidência 17](images/evidencia_17.png)

![Evidência 12](images/evidencia_12.png)

![Evidência 07](images/evidencia_07.png)

![Evidência 06](images/evidencia_06.png)

### Password Spraying e Enumeração e Testes SMB

![Evidência 03](images/evidencia_03.png)

![Evidência 15](images/evidencia_15.png)

![Evidência 08](images/evidencia_08.png)

![Evidência 04](images/evidencia_04.png)

![Evidência 18](images/evidencia_18.png)

![Evidência 13](images/evidencia_13.png)

<a id="referencias"></a>
## 📚 12. Referências

- [VirtualBox — Downloads](https://www.virtualbox.org/wiki/Downloads)
- [Metasploitable 2 — SourceForge](https://sourceforge.net/projects/metasploitable/)
- [Kali Linux — Virtual Machines](https://www.kali.org/get-kali/#kali-virtual-machines)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Medusa — THC Hydra/Medusa Documentation](https://github.com/jmk-foofus/medusa)

---

## ⚖️ Uso responsável

Este projeto possui finalidade exclusivamente educacional.

As técnicas demonstradas devem ser utilizadas somente em ambientes próprios, controlados ou mediante autorização explícita dos responsáveis pelos sistemas avaliados.

**Conhecer as técnicas de ataque é parte fundamental do desenvolvimento de uma postura defensiva em cibersegurança.**

---

**Projeto desenvolvido durante o Bootcamp Cibersegurança do Zero à Prática — DIO / Santander. - 2026**
