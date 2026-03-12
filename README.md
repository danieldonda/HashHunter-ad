# 🔐 AD Password Audit — Hackers Hive

> **Ferramenta PowerShell para auditoria de qualidade de senhas no Active Directory**  
> Integração com dicionários personalizados e base de dados [Have I Been Pwned (HIBP)](https://haveibeenpwned.com/Passwords)

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%2B-blue?logo=powershell" />
  <img src="https://img.shields.io/badge/DSInternals-required-orange" />
  <img src="https://img.shields.io/badge/Windows%20Server-2016%2B-lightgrey?logo=windows" />
  <img src="https://img.shields.io/badge/Hackers%20Hive-danieldonda.com-cyan" />
</p>

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Pré-Requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
  - [1. Instalar o módulo DSInternals](#1-instalar-o-módulo-dsinternals)
  - [2. Clonar o repositório](#2-clonar-o-repositório)
  - [3. Configurar o script](#3-configurar-o-script)
- [Download do arquivo HIBP (Have I Been Pwned)](#-download-do-arquivo-hibp-have-i-been-pwned)
  - [Opção A — Downloader oficial (recomendado)](#opção-a--downloader-oficial-recomendado)
  - [Opção B — Download via torrent](#opção-b--download-via-torrent)
- [Como Usar](#-como-usar)
  - [Opção 1 — Auditoria padrão](#opção-1--auditoria-padrão)
  - [Opção 2 — Auditoria com dicionário](#opção-2--auditoria-com-dicionário)
  - [Opção 3 — Auditoria com HIBP](#opção-3--auditoria-com-hibp)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)
- [Troubleshooting](#-troubleshooting)
- [Aviso Legal](#-aviso-legal)
- [Autor](#-autor)

---

## 🔎 Visão Geral

Este script PowerShell utiliza o módulo **DSInternals** para extrair e auditar os hashes de senha de todos os usuários do Active Directory, identificando:

- Senhas em branco ou nulas
- Senhas idênticas entre usuários
- Senhas presentes em listas de dicionários
- Senhas comprometidas em vazamentos reais (via base HIBP NTLM)

> ⚠️ **Uso exclusivamente autorizado.** Execute apenas em ambientes nos quais você possui permissão explícita para realizar testes de segurança.

---

## ✅ Pré-Requisitos

| Requisito | Versão mínima | Observação |
|---|---|---|
| Windows PowerShell | 5.1+ | ou PowerShell 7+ |
| DSInternals Module | Última versão | Instalado via PSGallery |
| .NET SDK | 6.0+ | Necessário para o HIBP Downloader |
| Windows Server | 2016+ | Com função AD DS |
| Permissão de DC Sync | — | Conta com direitos de replicação no AD |
| Espaço em disco (HIBP) | ~30 GB | Para o arquivo NTLM completo |

---

## 📦 Instalação

### 1. Instalar o módulo DSInternals

Abra o **PowerShell como Administrador** e execute:

```powershell
# Instalar o módulo DSInternals
Install-Module DSInternals -Force

# Confirmar a instalação
Get-Module -ListAvailable DSInternals
```

> 💡 Caso o PSGallery não esteja configurado como repositório confiável, execute antes:
> ```powershell
> Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
> ```

---

### 2. Clonar o repositório

```powershell
# Via Git
git clone https://github.com/SEU-USUARIO/ad-password-audit.git
cd ad-password-audit

# Ou baixe o ZIP e extraia em:
C:\scripts\
```

---

### 3. Configurar o script

Abra o arquivo `AD-PasswordAudit.ps1` e edite o bloco `$CONFIG` no topo:

```powershell
$CONFIG = @{
    Servidor       = "NOME-DO-SEU-DC"       # Nome ou IP do Domain Controller
    Dominio        = "dc=DOMINIO,dc=LOCAL"  # Naming context do seu domínio
    Dicionario     = "C:\scripts\senhas.txt" # Caminho do seu dicionário
    HaveIBeenPwned = "C:\hibp\pwnedpasswords_ntlm.txt" # Caminho do arquivo HIBP
}
```

**Como descobrir o Naming Context do seu domínio:**

```powershell
# Execute no Domain Controller
Get-ADDomain | Select-Object DistinguishedName
# Exemplo de saída: DC=empresa,DC=local
```

---

## 🌐 Download do arquivo HIBP (Have I Been Pwned)

O arquivo HIBP contém mais de **1 bilhão de hashes NTLM** de senhas comprometidas em vazamentos reais. O tamanho aproximado é **~30 GB**.

> ⚠️ Certifique-se de ter espaço suficiente em disco antes de iniciar o download.

---

### Opção A — Downloader oficial (recomendado)

**Passo 1 — Instalar o .NET SDK 6.0 ou superior**

Baixe em: https://dotnet.microsoft.com/en-us/download/dotnet/6.0

Verifique a instalação:
```powershell
dotnet --version
# Saída esperada: 6.x.x ou superior
```

**Passo 2 — Instalar o haveibeenpwned-downloader**

```powershell
dotnet tool install -g haveibeenpwned-downloader
```

Verifique se foi instalado corretamente:
```powershell
haveibeenpwned-downloader --help
```

> Se o comando não for reconhecido, adicione o caminho ao PATH:
> ```powershell
> $env:PATH += ";$env:USERPROFILE\.dotnet\tools"
> ```

**Passo 3 — Baixar os hashes NTLM**

Navegue até a pasta onde deseja salvar o arquivo e execute:

```powershell
# Criar a pasta de destino
New-Item -ItemType Directory -Path "C:\hibp" -Force

# Entrar na pasta
cd C:\hibp

# Iniciar o download (usa múltiplas threads paralelas)
haveibeenpwned-downloader -n pwnedpasswords_ntlm
```

> 🕐 O download pode levar **várias horas** dependendo da sua conexão. O downloader suporta retomada automática em caso de interrupção.

**Parâmetros úteis:**

| Parâmetro | Descrição |
|---|---|
| `-n pwnedpasswords_ntlm` | Baixa hashes no formato NTLM em arquivo único |
| `-p 64` | Número de threads paralelas (padrão: 64) |
| `-o` | Sobrescreve arquivos existentes |

Exemplo com mais threads para conexões rápidas:
```powershell
haveibeenpwned-downloader -n pwnedpasswords_ntlm -p 128
```

**Passo 4 — Verificar o arquivo gerado**

```powershell
# Verificar tamanho do arquivo (~30 GB)
Get-Item "C:\hibp\pwnedpasswords_ntlm.txt" | Select-Object Name, @{N="Tamanho(GB)";E={[math]::Round($_.Length/1GB,2)}}

# Verificar as primeiras linhas (formato: HASH:CONTAGEM)
Get-Content "C:\hibp\pwnedpasswords_ntlm.txt" -TotalCount 5
```

A saída esperada é similar a:
```
0000000000000000000000000000000000000000:3
00000000000000000000000000000000:12
...
```

Atualize o caminho no `$CONFIG` do script:
```powershell
HaveIBeenPwned = "C:\hibp\pwnedpasswords_ntlm.txt"
```

---

### Opção B — Download via torrent

Para conexões com suporte a torrent, o arquivo oficial está disponível no site do HIBP:

1. Acesse: https://haveibeenpwned.com/Passwords
2. Clique em **"Pwned Passwords"** → selecione o formato **NTLM ordered by hash**
3. Use um cliente torrent (qBittorrent, Transmission, etc.)

---

## 🚀 Como Usar

### Executar o script

Abra o **PowerShell como Administrador** no Domain Controller (ou em uma máquina com acesso de DC Sync) e execute:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\AD-PasswordAudit.ps1
```

Você verá o menu interativo:

```
  [1] Auditoria padrão de senhas no AD
  [2] Auditoria com dicionário de senhas fracas
  [3] Auditoria com HaveIBeenPwned (HIBP NTLM)
  [Q] Sair
```

---

### Opção 1 — Auditoria padrão

Verifica problemas básicos sem arquivos externos:

- Senhas em branco
- Senhas iguais entre múltiplos usuários
- Contas com flag "senha nunca expira" ou "usuário não pode alterar senha"
- Hashes LM presentes (protocolo legado inseguro)

```
Digite a opção: 1
```

---

### Opção 2 — Auditoria com dicionário

Compara os hashes do AD com senhas de um arquivo texto (uma senha por linha).

**Formato do arquivo dicionário** (`senhas-texto-purex.txt`):
```
Password123
Admin@2024
empresa2024
...
```

> 💡 Fontes de dicionários recomendadas: SecLists, RockYou, wordlists personalizadas com o nome da empresa, datas comemorativas, etc.

```
Digite a opção: 2
```

---

### Opção 3 — Auditoria com HIBP

Compara os hashes NTLM do AD diretamente com a base de hashes comprometidos do HIBP.

> ⚠️ Esta opção requer o arquivo HIBP (~30 GB) baixado previamente.  
> Consulte a seção [Download do arquivo HIBP](#-download-do-arquivo-hibp-have-i-been-pwned).

```
Digite a opção: 3
```

> 🕐 A comparação pode levar de **alguns minutos a algumas horas** dependendo do tamanho do domínio e da velocidade do disco.

---

## 📁 Estrutura de Arquivos

```
ad-password-audit/
│
├── AD-PasswordAudit.ps1        # Script principal
├── README.md                   # Este arquivo
│
├── wordlists/
│   └── senhas-texto-purex.txt  # Dicionário de senhas fracas (personalizável)
│
└── hibp/
    └── (coloque aqui o arquivo pwnedpasswords_ntlm.txt ~30 GB)
```

---

## 🛠 Troubleshooting

**Erro: `DSInternals module not found`**
```powershell
Install-Module DSInternals -Force -AllowClobber
Import-Module DSInternals
```

**Erro: `Access Denied` ao executar Get-ADReplAccount**
> A conta utilizada precisa de permissões de **DC Replication** no AD.  
> Execute o script diretamente no Domain Controller com uma conta de Domain Admin.

**Erro: `The term 'haveibeenpwned-downloader' is not recognized`**
```powershell
# Adicionar o caminho de ferramentas .NET ao PATH da sessão atual
$env:PATH += ";$env:USERPROFILE\.dotnet\tools"

# Para tornar permanente
[System.Environment]::SetEnvironmentVariable("PATH", $env:PATH, "User")
```

**Download HIBP interrompido**
```powershell
# O downloader retoma automaticamente de onde parou
haveibeenpwned-downloader -n pwnedpasswords_ntlm
```

**Arquivo HIBP corrompido**
```powershell
# Verificar as últimas linhas do arquivo
Get-Content "C:\hibp\pwnedpasswords_ntlm.txt" -Tail 5

# Forçar novo download completo
haveibeenpwned-downloader -n pwnedpasswords_ntlm -o
```

---

## ⚖️ Aviso Legal

> Este script é destinado exclusivamente a **profissionais de segurança autorizados** para auditorias em ambientes nos quais possuem permissão explícita.  
> O uso não autorizado em ambientes de terceiros é ilegal e viola leis de crimes cibernéticos.  
> O autor não se responsabiliza por usos indevidos desta ferramenta.

---

## 👨‍💻 Autor

**Daniel Donda**  
🌐 [danieldonda.com](https://danieldonda.com)  
🎓 [Hackers Hive — Plataforma de Treinamento em Cybersegurança](https://hackershive.com.br)  
📺 YouTube: [@danieldonda](https://youtube.com/@danieldonda)

---

<p align="center">
  Feito com 🔐 por <a href="https://danieldonda.com">Daniel Donda</a> · <a href="https://hackershive.com.br">Hackers Hive</a>
</p>
