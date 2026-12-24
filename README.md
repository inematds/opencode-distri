# opencode-distri

[![Seu agente em todo lugar](guia/assets/banner.jpg)](https://inematds.github.io/opencode-distri/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Montar um agente de IA de novo em cada máquina cansa, e cada um acaba diferente do outro. O opencode-distri é um kit gratuito que instala o **opencode**, um agente de IA de código aberto, do mesmo jeito no seu computador, numa VPS e no Windows. O kit deixa só três motores possíveis: a sua **assinatura do ChatGPT**, o **OpenRouter** (pago por uso) e um **modelo no seu próprio computador** (Ollama). Todo o resto fica trancado, e o agente fica proibido de ler os arquivos de senha e chave mais comuns. Ele é feito para virar o motor dos seus robôs do Telegram e dos seus sistemas.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/opencode-distri/guia/**

## Peça para a sua IA instalar com você

Abra o Claude Code ou o Codex no seu computador e cole:

```
Leia o kit "opencode-distri" em https://github.com/inematds/opencode-distri (README, PENDENCIAS.md e docs/).
Quero ter o opencode igual em todas as minhas máquinas. Neste computador:
1. Veja o sistema (Linux, Windows ou VPS), se já tenho Node, Ollama e placa de vídeo, e se já existe
   alguma configuração do opencode. Não mude nada ainda.
2. Me diga em linguagem simples quais dos três motores fazem sentido para mim (assinatura ChatGPT,
   OpenRouter, modelo local) e o que cada um custa.
3. Só depois do meu sim, rode o instalador certo do kit (instalar/linux.sh ou instalar/windows.ps1)
   e o check-up "ocd doctor". Mostre o resultado.
4. Não chame nenhum modelo, não use chave de API e não baixe modelo sem eu pedir.
   O login do ChatGPT eu faço.
5. Se eu quiser também na minha VPS: me pergunte o endereço e a chave SSH, instale daqui com
   instalar/remoto.sh e me passe a linha do login do ChatGPT para eu rodar lá
   (ssh -t ... opencode auth login openai). Avise que esse caminho ainda não foi testado numa VPS real.
```

Não há versão online: o agente trabalha nos arquivos da sua máquina. Para baixar à mão: [kit em ZIP](https://github.com/inematds/opencode-distri/archive/refs/heads/main.zip).

## Quanto custa

O guia, o kit e o opencode são gratuitos. Você escolhe o motor: assinatura paga do ChatGPT (Plus ou Pro), OpenRouter, que cobra por uso, ou modelo no seu computador, sem cobrança por uso. VPS é opcional e paga à parte. Confira os preços nos sites oficiais.

- **🧠 IA:** A IA que instala o kit com você gasta o limite do plano dela. No perfil assinatura, cada pedido ao agente gasta o limite do seu ChatGPT.
- **⚙️ Programa, sem IA:** O instalador, o check-up e as travas rodam sem chamar IA. O modelo local usa a sua máquina e a sua energia, sem cobrança por uso.
- **🔌 Serviço externo:** OpenRouter é opcional e pode cobrar por uso. Vem travado: só roda com a sua chave e a sua liberação.

## O que vem no kit

Este kit serve para instalar o mesmo agente de IA de código aberto em cada máquina sua, com só três motores possíveis e trava contra gasto escondido. Para isso, você recebe:

**As peças principais**

- **[Instalador para Linux](instalar/linux.sh)**: instala o opencode, guarda cópia da configuração antiga, põe as travas e faz um check-up no fim.
- **[Instalador para VPS](instalar/remoto.sh)**: copia o kit para o seu servidor alugado e instala lá, sem levar senha. Ainda não foi testado numa VPS real.
- **[Instalador para Windows](instalar/windows.ps1)**: instala o agente e a configuração com travas no Windows 10 ou 11. Ainda não foi testado num Windows real.
- **[Configuração com travas](config/opencode.jsonc.modelo)**: libera só três motores de IA e proíbe ler arquivos comuns de senha e chave. A proibição ainda não foi testada com modelo real.
- **[Comando único do agente](bin/ocd)**: envia seu pedido ao motor escolhido e, de fábrica, recusa o OpenRouter e o modelo local sem a sua liberação.
- **[Check-up da instalação](bin/ocd)**: confere o programa e as travas, e mostra o modelo de cada motor, sem mandar pedido a nenhum deles.
- **[Comando único para Windows](bin/ocd.ps1)**: repete no Windows os pedidos, as travas e o check-up. Ainda não foi testado num Windows real.

**O que vem junto**

- **[Testes do kit](testes/rodar.sh)**: confere a configuração, as travas e a instalação sem chamar modelo de IA. Precisa de Linux e Python.
- **[Ficha de modelos sem censura](docs/PROVEDORES-SEM-CENSURA.md)**: mostra quais modelos que recusam menos cabem no kit, com preços de novembro de 2026 e cuidados de uso.
- **[Mapa de ligação com robôs](integracoes/README.md)**: mostra onde o agente entra nos sistemas do INEMA e o que testar antes. A ligação ainda não está pronta.

---

## Instalação técnica

O kit instala o [opencode](https://opencode.ai) (CLI de agente aberta, 2.x) do mesmo jeito em qualquer lugar — esta máquina, um Windows, uma VPS — e deixa ele pronto para virar motor no inemaccbot, openpcbotv3, exb (enginebridge) e intelecto.

Três caminhos de modelo, e só eles:

| Perfil | De onde vem o modelo | Modelo padrão (nível TOPO) | Trava |
|---|---|---|---|
| `assinatura` | login ChatGPT Plus/Pro no opencode (`opencode auth login openai`) | `openai/gpt-6.2-sol` (`INEMA_CODEX_*`) | — |
| `openrouter` | chave `OPENROUTER_API_KEY` do `.env`, carregada só no processo filho | `openrouter/anthropic/claude-opus-5.5` (`INEMA_OPENROUTER_*`) | `OCD_APROVADO_OPENROUTER` |
| `local` | Ollama (`127.0.0.1:11434` ou outro) | `ollama/qwen3.8:27b` (`INEMA_OLLAMA_*`) | `OCD_APROVADO_LOCAL` (ou `APROVADO_MODELO_NEI`) |

- **Assinatura Claude não existe no opencode 2.x**: o provedor `anthropic` só aceita chave de API (conferido em 26/11/2026). Para Claude pela assinatura, o motor continua sendo o `claude` CLI.
- Todo outro provedor fica bloqueado por `policies` na config global — inclusive os modelos `opencode/*-free`, que são API do próprio opencode.
- O agente não lê `*.env` nem arquivos de credencial.
- O servidor compartilhado do opencode fica desligado: cada execução usa `--standalone`, com o cwd, o ambiente e o teto de memória de quem chamou.

## O processo, do início ao fim

1. ⚙️ **Instalar** — escolha o lugar:
   - esta máquina / Linux com Ollama: `instalar/linux.sh`
   - VPS sem GPU, daqui: `instalar/remoto.sh root@<IP> [-i ~/.ssh/<chave>]` (copia o repo e roda `linux.sh --vps` lá)
   - VPS usando o Ollama desta máquina pela Tailscale: `instalar/remoto.sh root@<IP> -- --ollama http://<IP-tailscale-da-maquina-com-GPU>:11434/v1`
   - Windows: `powershell -ExecutionPolicy Bypass -File instalar\windows.ps1 [-SemOllama] [-OllamaUrl URL]` (**ainda não testado em Windows real**)
   - as travas ficam ligadas em qualquer máquina, inclusive de outra pessoa; `--sem-travas` / `-SemTravas` as desliga e não é recomendado
2. 🧠 **Login da assinatura** (interativo, uma vez por máquina): `opencode auth login openai` → "Sign in with ChatGPT". Na VPS: `ssh -t root@<IP> opencode auth login openai`. Nunca copiar credencial de uma máquina para outra (`auth export`).
3. ⚙️ **Conferir**: `ocd doctor` (versão, config com trava, servidor compartilhado desligado, logins, modelos `opencode/*` bloqueados, modelo de cada perfil).
4. ⚙️ **Usar sem tela**: `ocd run [-p assinatura|openrouter|local] [--auto] [--json] "pedido"` ou `echo "pedido" | ocd run`. Interativo: `opencode` (TUI) ou `opencode mini`.
5. 🧠 **Liberar um perfil pago/pesado** (só com o OK de quem é dono da máquina e paga a conta, citado; no INEMA, o do Nei): `OCD_APROVADO_OPENROUTER="<o que foi aprovado>" ocd run -p openrouter …` · `OCD_APROVADO_LOCAL="<modelo e finalidade>" ocd run -p local …` (nesta máquina o perfil local entra pela `fila-vaga gpu`).
6. 🤖 **Motor nos sistemas**: ver [integracoes/README.md](integracoes/README.md) — estado de cada sistema e o teste de fumaça que vem antes.
7. ⚙️ **Testar o kit** (sem chamar modelo): `testes/rodar.sh` → `N ok, 0 falhas`.
8. ⚙️ **Atualizar o opencode**: trocar `VERSAO_OPENCODE` em `instalar/linux.sh` (e `-Versao` no `windows.ps1`), rodar `testes/rodar.sh` e reinstalar.

## Provedores sem censura

Quais modelos sem censura cabem nos perfis `local` e `openrouter`, e o que fica de fora (Venice, abliteration.ai): [docs/PROVEDORES-SEM-CENSURA.md](docs/PROVEDORES-SEM-CENSURA.md). Matéria base: [Provedores de IA sem censura](https://inematds.github.io/provedores-semcensura/guia/).

## O que falta

[PENDENCIAS.md](PENDENCIAS.md): testes (pausados até o Nei liberar), runners do inemaccbot, openpcbotv3 e exb, perfis Venice e abliteration.ai.

## Modelos

A ordem é: `OCD_MODELO_<PERFIL>` (fixo) → `~/.config/inema/modelos.env` no nível `OCD_NIVEL` (`SUPER|TOPO|EXECUTOR|MENOR`) → `OCD_PADRAO_<PERFIL>` em `~/.config/opencode-distri/ocd.env`. Trocar o modelo de todos os sistemas continua sendo só no `modelos.env`.

## Arquivos

| Caminho | O que é |
|---|---|
| `config/opencode.jsonc.modelo` | config global (policies, permissions, providers) — `__OLLAMA_URL__` trocado na instalação |
| `bin/ocd`, `bin/ocd.ps1` | porta única: `perfis`, `doctor`, `login`, `run` |
| `instalar/linux.sh`, `instalar/windows.ps1`, `instalar/remoto.sh` | instaladores (idempotentes, fazem backup da config anterior) |
| `integracoes/README.md` | onde o opencode entra em cada sistema |
| `testes/rodar.sh` | testes sem modelo |
| `docs/PROVEDORES-SEM-CENSURA.md` | modelos sem censura por perfil |
| `PENDENCIAS.md` | o que falta, em ordem |

Versão: ver `VERSION` e `CHANGELOG.md`. opencode fixado em 2.4.2.

## Self-learning

Quando o Nei corrigir algo, ou o agente perceber um erro, a lição vira uma linha no topo da seção Lessons abaixo antes de seguir.

## Lessons

- 26/11/2026: o opencode 2.x mudou tudo em relação ao 1.x (pacote `@opencode/cli`, `providers.*.settings`, `policies`, `permissions` em lista). Material de 1.x (ODS, `opencode-ai`) não serve de modelo.
