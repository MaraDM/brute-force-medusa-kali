# brute-force-medusa-kali
# Brute Force com Medusa no Kali Linux

Simulação de ataque de força bruta usando o **Medusa**, em um ambiente de laboratório isolado (Kali Linux atacando uma VM Metasploitable2), contra três serviços diferentes: **FTP**, **Web (DVWA)** e **SMB**.

Este projeto faz parte do Bootcamp de Cibersegurança (Santander + DIO), e foi desenvolvido do zero: montagem do ambiente, configuração de rede, execução dos ataques, resolução de problemas reais (incluindo um caso de falso positivo) e validação manual de cada credencial encontrada.

> ⚠️ **Aviso:** todo o laboratório foi feito em máquinas virtuais isoladas (sem acesso à internet), propositalmente vulneráveis, controladas por mim. Técnicas de força bruta nunca devem ser aplicadas contra sistemas de terceiros sem autorização.

---

## 🧪 Ambiente utilizado

| Componente | Função |
|---|---|
| **Kali Linux** (VirtualBox) | Máquina atacante |
| **Metasploitable2** (VirtualBox) | Máquina-alvo, com FTP, SMB e um servidor web (DVWA) propositalmente vulneráveis |
| **Rede** | Adaptador configurado manualmente (IP fixo) para isolar as duas VMs da internet, mantendo-as visíveis entre si |

As duas VMs foram configuradas com IP fixo na mesma faixa de rede, e a conectividade foi validada com `nmap` antes de qualquer ataque.

---

## 🎯 Ataque 1 — FTP

**Ferramenta:** `medusa -M ftp`

Usando wordlists simples (usuários e senhas em arquivos `.txt`, um valor por linha), o Medusa testou combinações contra o serviço FTP (vsftpd 2.3.4) rodando no Metasploitable2.

![Ataque FTP com Medusa](screenshots/01-ftp-medusa-ataque.png)

**Resultado:** credencial `msfadmin` / `msfadmin` encontrada como válida.

### Validação manual
Conectei via `ftp <IP>` e logei manualmente com a credencial encontrada para confirmar que não era um falso positivo.

![Validação manual do FTP](screenshots/02-ftp-validacao-manual.png)

`230 Login successful.` → credencial confirmada como real.

---

## 🎯 Ataque 2 — Web (DVWA)

**Ferramenta:** `medusa -M web-form`

Esse foi o ataque mais trabalhoso, porque exigiu configurar manualmente:
- O caminho da página de login (`FORM`)
- Os campos do formulário, identificados inspecionando o HTML da página (`FORM-DATA`)
- O cookie de sessão `PHPSESSID`, copiado do navegador (`CUSTOM-HEADER`)
- A string que identifica uma tentativa de login **falha** (`DENY-SIGNAL`)

### 🚩 Problema encontrado: falso positivo

Na primeira tentativa, o Medusa reportou **todos** os usuários testados como `[SUCCESS]` com a mesma senha — algo estatisticamente improvável e sinal claro de configuração incorreta.

![Falso positivo no DVWA](screenshots/03-dvwa-falso-positivo.png)

Investigando a causa, identifiquei dois problemas em sequência:

1. **Cookie de sessão expirado**, causando um redirecionamento HTTP (erro 302) para a tela de login em vez de processar o formulário de verdade:

![Erro 302 por cookie inválido](screenshots/04-dvwa-erro-302-cookie.png)

2. **Método HTTP incorreto**: a página do DVWA usa `GET` para enviar o formulário de login (os dados aparecem na própria URL), mas o comando estava configurado com `POST`. Como resultado, o servidor nunca processava o login de verdade, e a string de falha (`DENY-SIGNAL`) nunca aparecia na resposta — fazendo o Medusa assumir sucesso por padrão em toda tentativa.

**Correção:** troca de `post` por `get` no parâmetro `FORM-DATA`, além de simplificar a `DENY-SIGNAL` para uma palavra única (`incorrect`) em vez da frase completa, reduzindo risco de diferença de caracteres.

### Resultado corrigido

Depois do ajuste, o Medusa testou todas as combinações normalmente e reportou **apenas uma** credencial válida:

![Resultado corrigido do DVWA](screenshots/05-dvwa-resultado-corrigido.png)

`admin` / `password` → confirmado manualmente fazendo login direto na página do DVWA.

> 💡 Esse foi o aprendizado mais importante do projeto: **nunca confiar cegamente na saída de uma ferramenta automatizada** — sempre validar manualmente, e investigar quando o resultado parece "bom demais para ser verdade".

---

## 🎯 Ataque 3 — SMB

**Ferramenta:** `medusa -M smbnt`

Reaproveitando as mesmas wordlists do FTP, o ataque contra o Samba (SMB) foi direto, sem necessidade de parâmetros extras.

![Ataque SMB com Medusa](screenshots/06-smb-medusa-ataque.png)

**Resultado:** credencial `msfadmin` / `msfadmin` também válida aqui.

### Validação manual

Primeiro, listei os compartilhamentos (shares) disponíveis com `smbclient -L`:

![Shares disponíveis no SMB](screenshots/07-smb-shares-listados.png)

Identificado o share `msfadmin` (Home Directories — a pasta pessoal do próprio usuário), conectei nele diretamente:

![Validação manual do SMB](screenshots/08-smb-validacao-manual.png)

Conexão bem-sucedida, confirmando acesso real a arquivos do sistema de arquivos da máquina-alvo — não apenas uma autenticação superficial.

---

## 📊 Comparando o impacto dos três ataques

| Serviço | O que a credencial permite acessar |
|---|---|
| **FTP** | Arquivos dentro de uma área específica de transferência exposta pelo serviço |
| **Web (DVWA)** | Acesso administrativo a uma aplicação web específica — não ao sistema operacional |
| **SMB** | Acesso direto a pastas reais do sistema de arquivos Linux, incluindo compartilhamentos administrativos (`ADMIN$`, `print$`) |

O SMB foi o ataque com maior impacto potencial, já que a mesma credencial fraca (`msfadmin`/`msfadmin`) dava acesso direto ao sistema de arquivos real da máquina, não apenas a uma aplicação isolada.

---

## 🛡️ Recomendações de mitigação

Com base nas vulnerabilidades exploradas neste laboratório, as seguintes medidas reduziriam ou eliminariam o risco de ataques de força bruta como este:

- **Senhas fortes e únicas** por serviço — a reutilização da mesma credencial fraca (`msfadmin`/`msfadmin`) em múltiplos serviços foi o que tornou o ataque tão efetivo.
- **Bloqueio de conta após N tentativas falhas** (account lockout), que teria interrompido o Medusa após poucas tentativas.
- **Autenticação multifator (MFA)**, que torna a senha sozinha insuficiente mesmo se descoberta.
- **Rate limiting** nas tentativas de login, especialmente em formulários web.
- **Monitoramento e alertas de logs de autenticação**, para detectar picos de tentativas de login em curto espaço de tempo.
- **Desabilitar ou restringir protocolos legados** como SMBv1, substituindo por versões mais seguras.
- **Nunca expor esses serviços diretamente à internet** sem camadas adicionais de proteção (VPN, firewall, segmentação de rede).

---

## 📚 O que eu aprendi

- Montar um ambiente de laboratório isolado com VirtualBox (rede interna/host-only, IP fixo).
- Usar o `nmap` para reconhecimento de portas e serviços antes de qualquer ataque.
- A sintaxe e os módulos do Medusa (`ftp`, `web-form`, `smbnt`), incluindo parâmetros específicos de cada um.
- Como diagnosticar e corrigir um falso positivo em um ataque HTTP (cookie de sessão, método GET vs POST, string de falha).
- A importância de **validar manualmente** qualquer resultado de uma ferramenta automatizada antes de considerá-lo verdadeiro.
- A diferença de impacto entre comprometer um serviço de aplicação (web) e comprometer o sistema de arquivos real de uma máquina (SMB).

---

## 🧰 Ferramentas utilizadas

- [Kali Linux](https://www.kali.org/)
- [VirtualBox](https://www.virtualbox.org/)
- [Metasploitable2](https://github.com/rapid7/metasploitable2)
- [Medusa](http://foofus.net/goons/jmk/medusa/medusa.html)
- [DVWA (Damn Vulnerable Web Application)](https://github.com/digininja/DVWA)
