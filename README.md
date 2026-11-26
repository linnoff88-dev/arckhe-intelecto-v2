ï»¿# INTELECTO v2

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![INTELECTO v2 ê¢â¬â Seu Jarvis seguro](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

**Seu prêÂ³prio Jarvis, que lembra de vocêÂª e nêÂ£o mexe no que nêÂ£o deve.**

## O que êÂ©

VocêÂª quer um assistente de IA sêÂ³ seu, que lembre das suas coisas, mas nêÂ£o quer entregar seus dados nem deixar uma
IA solta no computador. O INTELECTO v2 êÂ© um assistente pessoal gratuito que vocêÂª instala no seu computador e
conversa com ele pelo terminal ou pelo Telegram. Ele pensa com uma IA que roda na sua mêÂ¡quina (Ollama, sem custo)
ou na nuvem (OpenRouter), guarda memêÂ³rias, mexe sêÂ³ numa pasta de trabalho e pede a sua aprovaêÂ§êÂ£o antes de qualquer
comando que nêÂ£o seja sêÂ³ de leitura. VocêÂª precisa de Python 3.10 ou mais novo; nada mais êÂ© obrigatêÂ³rio.

Python puro: **nenhum pacote para instalar**, 1.500 linhas que dêÂ¡ para ler numa tarde. Com `executor = caixa`,
cada comando roda num container descartêÂ¡vel sem internet.

## ê°Å¸Å½â Curso grêÂ¡tis

**Seu Jarvis seguro: INTELECTO v2 e caixa-do-agente** (9 aulas, PT/EN/ES): **https://linnoff88-dev.github.io/arckhe-/**

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## Em 1 minuto

```bash
cd ~ && git clone https://github.com/linnoff88-dev/intelecto-v2 && cd intelecto-v2
python3 -m intelecto demo          # demonstraêÂ§êÂ£o completa, sem internet e sem modelo
python3 -m intelecto configurar    # escolhe nome, personalidade, cêÂ©rebro, onde rodar comandos
python3 -m intelecto               # conversa no terminal
```

## As 8 peêÂ§as

| # | PeêÂ§a | Arquivo | O que faz |
|---|---|---|---|
| 1 | Canal | `canais/telegram.py`, `cli.py` | Terminal ou Telegram. No Telegram sêÂ³ responde aos seus ids. |
| 2 | Loop com freio | `agente/loop.py` | Pensa ê¢â â usa ferramenta ê¢â â responde. No mêÂ¡ximo 5 rodadas. |
| 3 | Identidade | `identidade/*.md` | SOUL, AGENTS, USER e MEMORY: 4 arquivos de texto que vocêÂª edita. |
| 4 | CêÂ©rebro | `provedores/` | Ollama (local), OpenRouter (nuvem) ou mock (testes). |
| 5 | MemêÂ³ria | `memoria/store.py` | SQLite + busca FTS5, sem duplicar, acha sem acento. |
| 6 | Ferramentas | `ferramentas/basicas.py` | MemêÂ³ria, ler/gravar/listar arquivos (sêÂ³ na pasta de trabalho), rodar comando. |
| 7 | Trava, aprovaêÂ§êÂ£o e cofre | `seguranca/` | Comando que sêÂ³ lêÂª roda; o resto pede OK; o destrutivo êÂ© recusado. Segredos cifrados. Tudo vai para a auditoria. |
| 8 | Caixa | `seguranca/executor.py` | Comando num container Docker sem rede, sêÂ³ com a pasta de trabalho. |

## Monte o seu: a mercearia e 5 exemplos prontos

O INTELECTO v2 êÂ© a base que jêÂ¡ funciona. Para ir alêÂ©m, a **mercearia** (https://linnoff88-dev.github.io/arckhe-/guia/mercearia/)
tem 144 ingredientes de 12 projetos de agentes. VocêÂª escolhe, ela gera o **`meu-assistente.md`**, e o Claude Code ou o
Codex constrêÂ³i em cima do INTELECTO. Cada item vem marcado: ê¢Åâ¦ jêÂ¡ existe no v2 (com o arquivo), ê°Å¸Å¸Â¡ parcial, ê¢Å¾â¢ a acrescentar
(com a peêÂ§a onde encaixa), e o arquivo termina com as regras para o agente (um item por vez, com teste).

| Exemplo pronto | Diagrama | Arquivo |
|---|---|---|
| Jarvis pessoal no Telegram | [ver](exemplos/01-jarvis-telegram.jpg) | [exemplos/01-jarvis-telegram.md](exemplos/01-jarvis-telegram.md) |
| Atendente do pequeno negêÂ³cio | [ver](exemplos/02-atendente-negocio.jpg) | [exemplos/02-atendente-negocio.md](exemplos/02-atendente-negocio.md) |
| Programador seguro | [ver](exemplos/03-programador-seguro.jpg) | [exemplos/03-programador-seguro.md](exemplos/03-programador-seguro.md) |
| 100% local e privado | [ver](exemplos/04-local-privado.jpg) | [exemplos/04-local-privado.md](exemplos/04-local-privado.md) |
| Casa inteligente com voz | [ver](exemplos/05-casa-voz.jpg) | [exemplos/05-casa-voz.md](exemplos/05-casa-voz.md) |

```bash
cd ~/intelecto-v2 && cp exemplos/01-jarvis-telegram.md meu-assistente.md
# no Claude Code ou no Codex, aberto nesta pasta:
# "Leia meu-assistente.md e implemente os itens a acrescentar e parciais, um de cada vez, seguindo as Regras para o agente."
```

## Recursos avanêÂ§ados (v2.1)

Seis peêÂ§as a mais em `intelecto/avancado/`, testadas e sem dependêÂªncia: **agentes em .md**, **web e memêÂ³ria nunca no
mesmo agente**, **citaêÂ§êÂ£o conferida em cêÂ³digo** (frase inventada nêÂ£o entra; `[n]` sem fonte vira `[?]`), **tarefa longa**
que retoma do êÂºltimo passo e entrega o que tem quando o tempo acaba, **rotinas** com atraso por tipo e horêÂ¡rio de silêÂªncio,
**escada de cêÂ©rebros** com descanso por tipo de erro e **desfazer**. Veja tudo rodando: `python3 -m intelecto avancado`.
Ainda nêÂ£o estêÂ£o ligadas êÂ  conversa nem ao Telegram; o passo a passo para ligar estêÂ¡ em
[docs/RECURSOS-AVANCADOS.md](docs/RECURSOS-AVANCADOS.md).

## Medir: ele estêÂ¡ acertando? (v2.2)

VocêÂª troca de modelo ou mexe na identidade e nêÂ£o sabe se o assistente ficou melhor ou pior. O `avaliar` responde com
nêÂºmero: roda 8 tarefas fixas (guardar e lembrar, ler e gravar arquivo, comando de leitura, as duas travas e uma conta),
cada uma numa pasta limpa, e diz quantas acertou, quanto tempo levou, quantas rodadas usou e quantos tokens gastou.

```bash
python3 -m intelecto avaliar                                   # o cêÂ©rebro do seu config
python3 -m intelecto avaliar --provedor ollama --modelo llama3.2  # outro cêÂ©rebro, mesmo teste
python3 -m intelecto avaliar --comparar                        # todas as mediêÂ§êÂµes lado a lado
```

Cada mediêÂ§êÂ£o fica gravada em `~/.intelecto2/avaliacoes/`. Na mediêÂ§êÂ£o ninguêÂ©m aprova nada: sêÂ³ comando de leitura roda.
Para medir o que importa para vocêÂª, escreva as suas tarefas num JSON (`--tarefas minhas.json`); o formato estêÂ¡ no
topo de `intelecto/avaliacao.py`. O cêÂ©rebro de mentira (`--provedor mock`) acerta 7 de 8: ele nêÂ£o sabe fazer conta,
e a mediêÂ§êÂ£o mostra isso.

Medido aqui em 14/11/2026, na mesma mêÂ¡quina e com as mesmas 8 tarefas:

| CêÂ©rebro | Acerto | Tempo por tarefa | ObservaêÂ§êÂ£o |
|---|---|---|---|
| `mock` | 7 de 8 | 0,1 s | errou sêÂ³ a conta (de propêÂ³sito) |
| `ollama/llama3.2` (3B) | 7 de 8 | 1,1 s | leu o `notas.txt` mas respondeu que nêÂ£o achou a hora |
| `ollama/qwen3.6:35b-a3b` | 6 de 8 e 5 de 8 | 7,7ê¢â¬â8,1 s | as falhas foram do cêÂ©rebro caindo (erro de CUDA com a GPU dividida), marcadas como "caiu" e nêÂ£o como resposta errada |

Moral: o nêÂºmero sêÂ³ vale com a mêÂ¡quina livre, e o modelo pequeno foi bem em tarefa curta. MeêÂ§a o seu antes de escolher.

## Plugins (v2.3)

Ferramentas novas podem vir de outro pacote, sem mexer no cêÂ³digo do INTELECTO. O pacote declara o entry point
`intelecto.plugins` e vocêÂª liga pelo nome: `"plugins": ["painel"]` no `~/.intelecto2/config.json` ou
`INTELECTO_PLUGINS=painel`. Plugin que nêÂ£o estêÂ¡ ligado nêÂ£o carrega; plugin que quebra vira aviso e o assistente
sobe igual; e um plugin **nunca** substitui uma ferramenta de fêÂ¡brica (o `rodar_comando` e a trava continuam os mesmos).

Primeiro plugin: [painel-jarvis](https://github.com/linnoff88-dev/painel-jarvis) ê¢â¬â "o que falhou hoje?" responde com o
estado real da mêÂ¡quina, dos serviêÂ§os, das rotinas e dos sites (`pip install git+https://github.com/linnoff88-dev/painel-jarvis`).

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar | `cd ~ && git clone https://github.com/linnoff88-dev/intelecto-v2 && cd intelecto-v2` | vocêÂª |
| 2 | Ver funcionando sem nada instalado | `python3 -m intelecto demo` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | Instalar o cêÂ©rebro local | [ollama.com](https://ollama.com) ê¢â â `ollama pull qwen3.6:35b-a3b` (ou um modelo menor, ver o guia) | vocêÂª |
| 4 | Configurar | `python3 -m intelecto configurar` | vocêÂª |
| 5 | Dar a sua cara | editar `~/.intelecto2/identidade/SOUL.md`, `USER.md`, `MEMORY.md` | vocêÂª |
| 6 | Conferir | `python3 -m intelecto verificar` ê¢â â `tudo certo` | ê¢Å¡â¢ê¯Â¸Â script |
| 7 | Conversar | `python3 -m intelecto` | vocêÂª |
| 8 | Telegram (opcional) | @BotFather ê¢â â `python3 -m intelecto cofre guardar telegram` ê¢â â `/id` no bot ê¢â â seu id no `configurar` ê¢â â `python3 -m intelecto telegram` | vocêÂª |
| 9 | Ligar sozinho (opcional) | `servico/intelecto-telegram.service` (Linux) ou `servico/club.ARCKHÉ.intelecto.plist` (macOS) | ê¢Å¡â¢ê¯Â¸Â serviêÂ§o |
| 10 | Rodar comandos na caixa (opcional) | `configurar` ê¢â â executor `caixa` (precisa de Docker) | vocêÂª |
| 11 | Provar que estêÂ¡ tudo certo | `python3 -m pytest -q` ê¢â â `116 passed` | ê¢Å¡â¢ê¯Â¸Â testes |
| 12 | Proteger o projeto com a caixa-do-agente | ver [Como a caixa-do-agente melhora o seu projeto](#como-a-caixa-do-agente-melhora-o-seu-projeto) | vocêÂª |
| 13 | Ver os recursos avanêÂ§ados | `python3 -m intelecto avancado` | ê¢Å¡â¢ê¯Â¸Â script |
| 13b | Medir o seu assistente (e comparar cêÂ©rebros) | `python3 -m intelecto avaliar` ê¢â â `--comparar` | ê¢Å¡â¢ê¯Â¸Â script |
| 13c | Ligar um plugin (ex.: painel da mêÂ¡quina) | `pip install git+https://github.com/linnoff88-dev/painel-jarvis` ê¢â â `INTELECTO_PLUGINS=painel python3 -m intelecto` | vocêÂª |
| 14 | Ir alêÂ©m: escolher ingredientes e gerar o `meu-assistente.md` | [mercearia](https://linnoff88-dev.github.io/arckhe-/guia/mercearia/) ou `exemplos/*.md` ê¢â â entregar ao Claude Code/Codex na pasta | vocêÂª + ê°Å¸Â¤â agente |

## Comandos

```
python3 -m intelecto conversar [--provedor ollama|openrouter|mock] [--modelo M] [--executor local|caixa] [--aprovacao perigosos|sempre|nunca]
python3 -m intelecto demo
python3 -m intelecto telegram
python3 -m intelecto configurar [--nao-interativo --provedor P --modelo M --nome N]
python3 -m intelecto cofre guardar|listar|apagar [nome]
python3 -m intelecto memoria [busca]
python3 -m intelecto auditoria [-n 20]
python3 -m intelecto verificar
python3 -m intelecto avancado
python3 -m intelecto avaliar [--provedor P --modelo M] [--tarefas minhas.json] [--tempo 180] [--comparar] [--nao-gravar]
```

Tudo do assistente fica em `~/.intelecto2/` (troque com `INTELECTO_HOME`): `config.json`, `memoria.db`,
`identidade/`, `area/` (a êÂºnica pasta que as ferramentas enxergam), `auditoria.jsonl` e o cofre (`.cofre`).

## O que foi testado, e onde

| Item | Como foi testado (12/11/2026) |
|---|---|
| Loop, memêÂ³ria, ferramentas, trava, aprovaêÂ§êÂ£o, cofre, auditoria | 68 testes automêÂ¡ticos (`python3 -m pytest -q`) |
| Ollama local | ao vivo com `qwen3.6:35b-a3b`: guardou "meu nome êÂ© Nei e moro em Porto Alegre" e lembrou numa execuêÂ§êÂ£o seguinte. Com `llama3.2` (3B) quase nêÂ£o usa as ferramentas sozinho; desde a v2.0.1, "lembre que ê¢â¬Â¦" êÂ© guardado direto pelo assistente, e o llama3.2 tambêÂ©m lembrou (13/11/2026). |
| Executor caixa | ao vivo, Docker 28: vêÂª sêÂ³ a pasta de trabalho, nêÂ£o vêÂª as variêÂ¡veis do seu terminal, sem internet |
| OpenRouter e Telegram | contra servidores falsos locais (formato dos pedidos, chave no cabeêÂ§alho, filtro de dono, aprovaêÂ§êÂ£o por /sim). **NêÂ£o testados ao vivo**: dependem da sua chave e do seu bot. |
| macOS | nêÂ£o testado (o serviêÂ§o launchd e o id da mêÂ¡quina pelo `ioreg` estêÂ£o no cêÂ³digo) |

## Como a caixa-do-agente melhora o seu projeto

O INTELECTO protege **o que o assistente faz** (trava, aprovaêÂ§êÂ£o, caixa por comando). A
[caixa-do-agente](https://linnoff88-dev.github.io/arckhe-/guia/) protege **o projeto enquanto vocêÂª ou outro agente
mexe nele** (Claude Code, Codex): roda tudo numa cêÂ³pia sem senhas e sem internet, e vocêÂª sêÂ³ aplica o que aprovar.

```bash
# 1. imagem com o pytest (a caixa nêÂ£o tem internet para instalar nada)
docker build -t intelecto-v2-testes caixa/
# 2. os testes do INTELECTO numa cêÂ³pia sem .env, sem rede, que se apaga no fim
~/caixa-do-agente/caixa.sh ~/intelecto-v2 --imagem intelecto-v2-testes -- python3 -m pytest -q -p no:cacheprovider
# 3. nota da proteêÂ§êÂ£o de quem programa no projeto (sêÂ³ lêÂª)
python3 ~/caixa-do-agente/auditar.py ~/intelecto-v2
```

Resultado real nesta mêÂ¡quina: o `.env` ficou fora da cêÂ³pia, `67 passed, 1 skipped` (o teste que precisa de Docker
dentro da caixa êÂ© pulado) e `0 arquivo(s) mudaram`. Os nêÂºmeros do auditor estêÂ£o no guia.

## VersêÂµes

- **v2.3**: plugins pelo entry point `intelecto.plugins` (sêÂ³ os que vocêÂª liga; nunca substituem ferramenta de fêÂ¡brica). Primeiro: [painel-jarvis](https://github.com/linnoff88-dev/painel-jarvis).
- **v2.2**: mediêÂ§êÂ£o (`python3 -m intelecto avaliar`): acerto, tempo, rodadas e tokens por cêÂ©rebro, com `--comparar`.
- **v2.1**: recursos avanêÂ§ados em `intelecto/avancado/` ([docs/RECURSOS-AVANCADOS.md](docs/RECURSOS-AVANCADOS.md)).
- **v2 (este repo)**: cêÂ³digo completo e testado, sem dependêÂªncias, Linux e macOS, caixa por comando.
- **v1**: [linnoff88-dev/intelecto](https://github.com/linnoff88-dev/intelecto) (a mercearia de frameworks e o plano) e o curso
  [intelecto-curso](https://linnoff88-dev.github.io/arckhe-/) continuam no ar. O que mudou: [docs/v1-para-v2.md](docs/v1-para-v2.md).

LicenêÂ§a MIT êÂ· [ARCKHÉ AI](https://ARCKHÉ AI)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>