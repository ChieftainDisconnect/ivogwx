> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# 🪙 BitDash-standalone
 
<p align="center">
  <img src="https://img.shields.io/badge/Go-1.22+-00ADD8?logo=go&logoColor=white" alt="Go 1.22+">
  <img src="https://img.shields.io/badge/SQLite-Local%20DB-003B57?logo=sqlite&logoColor=white" alt="SQLite Local DB">
  <img src="https://img.shields.io/badge/Local--First-100%25%20Offline-2EA44F" alt="Local-First 100% Offline">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License MIT">
</p>
<p align="center">
  <strong>A local-first application for managing crypto asset deposits and withdrawals, with 100% standalone analytical dashboards — no external backend, no cloud.</strong>
</p>
---
 
## 📑 Project navigation
 
| 🎯 [Overview](#-visão-geral) | 🖼️ [Screens](#telas-do-app) | 🚀 [Quick start](#-início-rápido) | 🔐 [Security](#seguranca) | 🏗️ [Workspace structure](#-estrutura-do-workspace) | 📋 [Architecture](#-arquitetura) | ✅ [Features](#-funcionalidades) | 🗺️ [Roadmap](#roadmap-v1) | 📜 [Changelog](#-changelog) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
 
---
 
<a id="-visão-geral"></a>
## 🎯 Overview
 
**BitDash-standalone** is a local application for tracking and analyzing crypto asset movements. Its purpose is to record deposits and withdrawals, consolidate information by asset, and view indicators and charts without relying on an external backend or cloud storage. All data is kept locally, in a SQLite database and/or in a folder structure recognized by the application.
 
> *"Your crypto data doesn't need to live in someone else's cloud."*
 
### ✨ Why local-first?
 
- **Privacy**: no wallet or transaction data leaves your machine.
- **Operational simplicity**: no servers to maintain, no accounts to create.
- **Portability**: the `BitDashData/` folder can be copied, moved, or versioned as a single package.
- **Resilience**: everything is in a single encrypted file, with backup and restore in **Settings**.

> 📦 **Current version: v0 (visual demo).** Password-protected vault, asset and transaction registration, and a dashboard with indicators and charts, in a single executable generated from the code.

---

<a id="telas-do-app"></a>

## 🖼️ App screens

The design follows Apple style, with light and dark themes.

### Theme selector

<p align="center"><img src="docs/images/v0/seletor-tema.png" alt="Theme selector with sun, moon, and half-circle icons" width="300"></p>

- It sits in the top-right corner of the header on every page, including the unlock and vault creation screens.
- Three options: ☀️ **Light**, 🌙 **Dark**, and ◐ **Follow system** (default).
- The switch happens instantly, without reloading, and the dashboard charts change color along with it.
- The choice is saved in the vault (`app_settings.theme`: `light`, `dark`, or `system`) and in the browser (`localStorage`, key `bitdash.theme`). The browser is read before the page appears so the wrong theme does not flash. On the unlock screen, the browser value applies; after unlocking, the choice goes to the vault. In another browser or port, the vault value is restored.

### First launch and unlock

On first launch, you choose the base currency (none is selected by default) and create the vault password. On subsequent launches, only the password.

| Light theme | Dark theme |
| :---: | :---: |
| <img src="docs/images/v0/criar-cofre-claro.png" alt="Protect your data screen in light theme, with base currency and password" width="440"> | <img src="docs/images/v0/criar-cofre-escuro.png" alt="Protect your data screen in dark theme" width="440"> |
| <img src="docs/images/v0/desbloqueio-claro.png" alt="Tela de desbloqueio no tema claro" width="440"> | <img src="docs/images/v0/desbloqueio-escuro.png" alt="Tela de desbloqueio no tema escuro" width="440"> |

### Painel (tema claro)

<p align="center"><img src="docs/images/v0/painel-claro.png" alt="Painel do BitDash no tema claro, com KPIs, gráficos e tabela por ativo" width="900"></p>

### Painel (tema escuro)

<p align="center"><img src="docs/images/v0/painel-escuro.png" alt="Painel do BitDash no tema escuro, com os gráficos nas cores do tema" width="900"></p>

### Ativos

| Tema claro | Tema escuro |
| :---: | :---: |
| <img src="docs/images/v0/ativos-claro.png" alt="Tela de ativos no tema claro, com saldo, investido e status" width="440"> | <img src="docs/images/v0/ativos-escuro.png" alt="Tela de ativos no tema escuro" width="440"> |

### Transações

| Tema claro | Tema escuro |
| :---: | :---: |
| <img src="docs/images/v0/transacoes-claro.png" alt="Tela de transações no tema claro, com filtros por ativo, tipo e período" width="440"> | <img src="docs/images/v0/transacoes-escuro.png" alt="Tela de transações no tema escuro" width="440"> |

### Configurações

Menu lateral com **Backup e restauração**, **Exportar**, **Senha do cofre** e **Aparência**; a seção escolhida abre à direita.

| Tema claro | Tema escuro |
| :---: | :---: |
| <img src="docs/images/v1/configuracoes-claro.png" alt="Tela de configurações no tema claro, com o menu lateral e a seção Backup e restauração aberta" width="440"> | <img src="docs/images/v1/configuracoes-escuro.png" alt="Tela de configurações no tema escuro" width="440"> |

---
 
## 🚀 Início rápido

O executável é gerado a partir deste repositório: não distribuímos binário pronto. Assim você sabe exatamente qual código está rodando.

> ⚠️ **Não existe `.exe` oficial para download**: nem nas Releases, nem nos artefatos do GitHub Actions, nem em sites ou grupos. O único caminho é clonar e buildar. Qualquer `.exe` oferecido por terceiros não é oficial; veja o [SECURITY.md](SECURITY.md) para reportar.

Pré-requisitos: **Go 1.22+**. Nada mais: o app é um executável único, sem outro runtime.

### Rodar em modo desenvolvimento

```bash
git clone https://github.com/guisantoslima/BitDash-standalone.git
cd BitDash-standalone/bitdash-standalone
make dev            # ou: go run ./cmd/bitdash
make test           # testes Go
```

O app abre o navegador em `http://127.0.0.1:8080` (só na sua máquina, sem internet).

### Gerar o executável

```bash
cd bitdash-standalone
make package        # binário para o seu sistema em bin/bitdash

# .exe do Windows (funciona a partir de qualquer sistema)
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o bin/bitdash-v0.exe ./cmd/bitdash
```

No PowerShell, defina as variáveis antes: `$env:GOOS="windows"; $env:GOARCH="amd64"; $env:CGO_ENABLED="0"`, e rode o mesmo `go build`.

Templates, CSS, HTMX e Chart.js vão embutidos no executável: ele roda de qualquer pasta e totalmente offline. O `.exe` gerado não é assinado, então o Windows SmartScreen pode avisar na primeira abertura (**Mais informações → Executar assim mesmo**).

### Primeira execução: moeda base e senha

1. O app cria a pasta `BitDashData/` (padrão: `%USERPROFILE%\BitDashData` no Windows, `~/BitDashData` no Linux/macOS; troque com `BITDASH_WORKSPACE_PATH`).
2. A tela **Proteja seus dados** pede a **moeda base** (BRL, USD ou EUR, sem nenhuma pré-marcada) e uma **senha** (mínimo 8 caracteres). A moeda não pode ser trocada depois.
3. Pronto: você cai no **Painel**. Cadastre um ativo em **Ativos** e registre entradas e retiradas em **Transações**.

### Dados de exemplo (seed)

Para ver o painel cheio sem digitar nada, crie dados de exemplo (BTC, ETH, SOL e 30 transações) num cofre vazio:

```bash
# Windows (PowerShell), com o .exe gerado acima
$env:BITDASH_VAULT_PASSWORD="suasenha"; .\bin\bitdash-v0.exe --seed

# A partir do código
cd bitdash-standalone
BITDASH_VAULT_PASSWORD=suasenha make seed
```

> 💡 O app lembra o último workspace usado (`%USERPROFILE%\.bitdash\runtime.json`). Se você rodar o seed com outro `BITDASH_WORKSPACE_PATH`, ele vira o padrão das próximas aberturas.

### Variáveis de ambiente

| Variável | Padrão | Para quê |
| --- | --- | --- |
| `BITDASH_WORKSPACE_PATH` | `~/BitDashData` | Pasta dos dados |
| `BITDASH_PORT` | `8080` | Porta local |
| `BITDASH_IDLE_LOCK_MINUTES` | `15` | Bloqueio por inatividade |
| `BITDASH_AUTOSAVE_MINUTES` | `1` | Intervalo de regravação do cofre |
| `BITDASH_OPEN_BROWSER` | `true` | Abrir o navegador ao iniciar |
| `BITDASH_VAULT_PASSWORD` | (vazio) | Senha usada só pelo `--seed` |
| `BITDASH_DEBUG` | `false` | Log detalhado |

---

<a id="seguranca"></a>

## 🔐 Segurança

- Os dados vivem em `BitDashData/bitdash.vault.zip`, um banco SQLite cifrado com **AES-256** (padrão WinZip AE-2; abre no 7-Zip com a mesma senha).
- O servidor escuta só em `127.0.0.1`: nada fica exposto na rede.
- A senha nunca vai para disco nem para o log. 5 senhas erradas seguidas exigem 30 s de espera.
- O banco em claro existe só em `temp/` enquanto o app está desbloqueado.

> ⚠️ **Não existe recuperação de senha.** Esqueceu a senha, perdeu o acesso aos dados. Guarde-a num gerenciador de senhas.

### Ciclo do cofre

| Momento | O que acontece |
| --- | --- |
| Abrir o app | Servidor sobe **sem** dados; tudo redireciona para `/unlock` |
| Digitar a senha | O banco é decifrado para `temp/` e aberto; migrations aplicadas |
| Usando | Alterações regravadas no cofre a cada minuto (`BITDASH_AUTOSAVE_MINUTES`) |
| Botão **Bloquear**, 15 min parado ou fechar o app (Ctrl+C / fechar a janela) | Cofre regravado e o banco em claro apagado |
| Queda (luz, kill) | Na próxima abertura, após a senha, as últimas alterações são recuperadas |

### Levar seus dados para outra máquina

Todos os seus dados estão num único arquivo, o `bitdash.vault.zip`. Para levá-los para outro computador:

1. Na máquina antiga, feche o app e guarde uma cópia de `%USERPROFILE%\BitDashData\bitdash.vault.zip`. Tenha a senha desse cofre em mãos.
2. Na máquina nova, gere a build a partir do repositório (veja [Início rápido](#-início-rápido)).
3. Rode o app uma vez (crie uma senha qualquer) e feche-o. Isso cria a pasta `BitDashData/`.
4. Com o app **fechado**, apague a pasta `%USERPROFILE%\BitDashData\temp` e copie o seu `bitdash.vault.zip` por cima de `%USERPROFILE%\BitDashData\bitdash.vault.zip`.
5. Abra o app e digite a **senha do arquivo copiado** (não a senha criada no passo 3).

> ⚠️ Use na máquina nova uma versão do app igual ou mais nova que a da máquina antiga. Um cofre criado ou aberto numa versão mais nova não deve ser aberto num app mais antigo.

---
 
## 🏗️ Estrutura do workspace
 
```text
📦 BitDashData/
├─ 📄 bitdash.vault.zip          # cofre: banco SQLite cifrado (AES-256)
├─ 📄 bitdash.vault.zip.bak      # versão anterior do cofre
├─ 📄 bitdash.config.json        # configurações do app
├─ 📁 backups/
│  └─ backup-YYYY-MM-DD.vault.zip  # cópia cifrada do cofre (mesma senha)
├─ 📁 exports/                    # em claro: sem senha
│  ├─ transactions-YYYY-MM-DD.csv
│  └─ dashboard-YYYY-MM-DD.json
├─ 📁 logs/
│  └─ bitdash.log
└─ 📁 temp/                      # banco em claro só enquanto desbloqueado
```
 
> Armazenado por padrão em `%USERPROFILE%\BitDashData` (Windows) ou `~/BitDashData` (Unix-like), com backup cifrado e exportação em CSV/JSON pela tela **Configurações**.
 
---
 
## 📋 Arquitetura
 
BitDash é um **executável único em Go**: servidor local, interface, regras de negócio e todos os cálculos do painel (com decimais exatos) num só binário, com SQLite dentro de um cofre cifrado como armazenamento. Não há outro runtime para instalar ([ADR 0002](bitdash-standalone/docs/adr/0002-calculo-somente-em-go.md)).

```mermaid
flowchart TD
    U[Usuário] -->|Acessa via browser| L1

    subgraph L1["Camada 1 — BitDash (Go)"]
        direction TB
        G1[Servidor local 127.0.0.1:8080]
        G2[CRUD de ativos e transações]
        G3[Painel: preço médio, agregações mensais, consolidação por ativo]
        G4[Cofre, workspace e backups]
    end

    subgraph L2["Camada 2 — Storage"]
        direction TB
        S1[(SQLite)]
        S2[BitDashData/]
    end

    L1 -->|Lê/escreve| L2
```

### 📌 Papéis e responsabilidades

| Componente | Responsabilidades | Exemplos de endpoints/pacotes |
| --- | --- | --- |
| **Go** (app) | Sobe o servidor local, renderiza a UI, CRUD, cálculo do painel, cofre e workspace | `GET /dashboard`, `POST /transactions`, `internal/dashboard` |
| **SQLite** (storage) | Fonte oficial de persistência local, dentro do cofre cifrado | `bitdash.vault.zip` |

### 🏷️ Stack

| Camada | Tecnologia | Papel |
| --- | --- | --- |
| Aplicação | **Go** | Servidor local, CRUD, UI via browser, cálculo de indicadores, gestão do workspace |
| Persistência | **SQLite** | Armazenamento local oficial |
| Interface | **Browser local** | Interface do usuário |
| Workspace | **BitDashData/** | Diretório padrão do app |
 
---
 
## ✅ Funcionalidades

### v0 — Demo visual (concluída)

**🔐 Cofre de dados**
- [x] Primeira abertura: escolha obrigatória da moeda base (BRL, USD ou EUR, sem padrão marcado) e criação da senha
- [x] Dados em `.zip` AES-256; tela de desbloqueio; bloqueio manual e por 15 min de inatividade
- [x] Regravação automática e recuperação após queda

**🪙 Ativos**
- [x] Cadastro e edição (símbolo, nome), com saldo e total investido por ativo
- [x] Ativo só é **inativado**, nunca excluído (o histórico fica preservado); filtro "Mostrar inativos"

**💸 Transações**
- [x] Entradas e retiradas com quantidade, preço unitário, taxa e data/hora
- [x] Filtros por ativo, tipo (todos/entradas/retiradas) e período
- [x] Cancelamento em vez de exclusão; filtro "Mostrar canceladas"
- [x] Bloqueio de saldo negativo (não dá para retirar mais do que se tem)
- [x] Valores decimais exatos (sem erro de arredondamento de float) e formato pt-BR (`1.234,56`)

**📊 Painel**
- [x] 4 indicadores: total investido, total retirado, saldo líquido e número de transações
- [x] 3 gráficos: patrimônio investido acumulado por mês (linha), distribuição da carteira por ativo (rosca) e entradas × retiradas por mês (barras)
- [x] Tabela consolidada por ativo
- [x] Filtro de período: 30 dias, 12 meses, tudo ou personalizado
- [x] Gráficos com Chart.js embutido (funciona offline)

**🎨 Interface e distribuição**
- [x] Visual estilo Apple com tema claro e escuro
- [x] Seletor de tema no cabeçalho: **Claro**, **Escuro** e **Seguir o sistema** (padrão), salvo no cofre e no navegador ([#47](https://github.com/guisantoslima/BitDash-standalone/issues/47))
- [x] Dados de exemplo via `bitdash.exe --seed` ou `make seed`
- [x] Build de executável único para Windows a partir do repositório (`bitdash-v0.exe`)

### v1 — em andamento

**💾 Backup, restauração e exportação** ([#38](https://github.com/guisantoslima/BitDash-standalone/issues/38)), em **Configurações**
- [x] Backup manual: cópia cifrada do cofre em `backups/backup-AAAA-MM-DD.vault.zip`, com a data do último backup em `bitdash.config.json` (`last_backup_at`)
- [x] Restaurar a partir de um backup da pasta `backups/`: pede a senha do backup e confirmação, e avisa que os dados atuais serão substituídos (a versão atual fica no `.bak`)
- [x] Exportar transações em CSV (`exports/transactions-AAAA-MM-DD.csv`): UTF-8 com BOM e separador `;`, abre direto no Excel pt-BR
- [x] Exportar o painel em JSON (`exports/dashboard-AAAA-MM-DD.json`)
- [x] Aviso de que as exportações ficam em claro, sem senha

**🔑 Senha do cofre** ([#28](https://github.com/guisantoslima/BitDash-standalone/issues/28)), em **Configurações**
- [x] Trocar a senha informando a senha atual, a nova e a confirmação
- [x] Regravação atômica: se falhar no meio, o cofre continua com a senha antiga; o `.bak` também passa para a nova senha

---

### Verificação automática (CI)

Todo PR para a `main` roda o workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) no GitHub Actions:

| Check | O que confere |
| --- | --- |
| `go` | `gofmt -l`, `go vet ./...` e `go test ./...` |
| `build` | Compila para `linux/amd64` e `windows/amd64` (sem CGO) e escreve o SHA-256 dos binários no resumo do run. **Nenhum binário é anexado ao run** |

As actions do workflow são fixadas pelo SHA do commit (a versão fica no comentário), não por tag.

Antes de abrir um PR, rode os mesmos passos na sua máquina:

```bash
cd bitdash-standalone
make check          # gofmt + go vet + go test, igual ao CI
make fmt            # corrige a formatação, se o check acusar
```

<a id="roadmap-v1"></a>

## 🗺️ Roadmap v1

A v1 (MVP completo) está no milestone **v1 - MVP completo** do repositório. O que já entrou aparece em [Funcionalidades](#-funcionalidades), na seção v1. Próximos passos: hotsite com materiais de apresentação, treinamento e testes ([#53](https://github.com/guisantoslima/BitDash-standalone/issues/53)) e importação de CSV de corretoras.

---

## 📜 Changelog

Mudanças documentadas seguem o formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).

```text
## [v0] - 2026-12-09
### Added
- Cofre de dados: banco SQLite dentro de .zip AES-256 com senha, tela de criação/desbloqueio, bloqueio manual, por inatividade e ao fechar, recuperação após queda.
- Escolha da moeda base (BRL/USD/EUR) na primeira abertura.
- Cadastro de ativos (inativação em vez de exclusão).
- Transações de entrada e retirada com filtros, cancelamento e bloqueio de saldo negativo.
- Valores decimais exatos e formatação pt-BR.
- Painel com 4 KPIs, 3 gráficos (Chart.js offline), tabela por ativo e filtro de período.
- Visual estilo Apple com tema claro/escuro e seletor de tema (Claro, Escuro ou Seguir o sistema).
- Dados de exemplo (--seed / make seed) e build Windows a partir do repositório (bitdash-v0.exe).
- Templates, CSS, HTMX e Chart.js embutidos no executável (roda offline e de qualquer pasta).
### Fixed
- Layout base renderizava sem `<head>` (HTMX nunca carregava).
- Moeda base vinha com BRL pré-marcado na criação do cofre; agora a escolha é obrigatória e sem padrão (#42).

## [Unreleased]
### Added
- CI no GitHub Actions: gofmt, go vet, go test e build Linux/Windows em todo PR (#23); `make check` e `make fmt`.
- ADR 0002: cálculo do painel só em Go.
- Tela Configurações: backup cifrado, restauração com senha e confirmação, exportação de transações (CSV para Excel pt-BR) e do painel (JSON) (#38).
- Troca da senha do cofre em Configurações, com regravação atômica (#28).
### Changed
- Configurações com menu lateral (Dados, Segurança, Preferências) e uma seção por vez, cada uma com sua URL; nova seção Aparência com o tema (#73).
### Removed
- Motor analítico em Python (pasta analytics/, BITDASH_PYTHON_PATH e job python do CI); o app fica 100% em Go (#58, substitui o #37).
### Security
- CI sem artefatos de binário; SHA-256 dos binários no resumo do run; actions fixadas por SHA (#54).
- SECURITY.md com o aviso de que não existe .exe oficial e o canal para reportar binários falsos (#54).
### Planned
- Hotsite (#53) e importação de CSV de corretoras.
```

---

## 🛠️ Ferramentas / Stack
 
| Ferramenta | Uso | Link |
| --- | --- | --- |
| Go | Aplicação principal, servidor local, CRUD | https://go.dev |
| HTMX | Interações da UI sem framework JS | https://htmx.org |
| Chart.js | Gráficos do painel (embutido, offline) | https://www.chartjs.org |
| SQLite | Persistência local oficial | https://sqlite.org |
 
---
 
## 📄 Licença
 
Este projeto está licenciado sob a [Licença MIT](LICENSE).
 
---
 
<p align="center">
  Feito com ❤️ para quem quer controlar seus criptoativos sem depender da nuvem.
</p>
<p align="center">
  <a href="#-bitdash-standalone">⬆️ Voltar ao topo</a>
</p>

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
