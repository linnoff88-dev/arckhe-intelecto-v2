# INTELECTO v2

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![INTELECTO v2 â€” Seu Jarvis seguro](guia/assets/banner.jpg)](https://inematds.github.io/intelecto-v2/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

**Seu prÃ³prio Jarvis, que lembra de vocÃª e nÃ£o mexe no que nÃ£o deve.**

## O que Ã©

VocÃª quer um assistente de IA sÃ³ seu, que lembre das suas coisas, mas nÃ£o quer entregar seus dados nem deixar uma
IA solta no computador. O INTELECTO v2 Ã© um assistente pessoal gratuito que vocÃª instala no seu computador e
conversa com ele pelo terminal ou pelo Telegram. Ele pensa com uma IA que roda na sua mÃ¡quina (Ollama, sem custo)
ou na nuvem (OpenRouter), guarda memÃ³rias, mexe sÃ³ numa pasta de trabalho e pede a sua aprovaÃ§Ã£o antes de qualquer
comando que nÃ£o seja sÃ³ de leitura. VocÃª precisa de Python 3.10 ou mais novo; nada mais Ã© obrigatÃ³rio.

Python puro: **nenhum pacote para instalar**, 1.500 linhas que dÃ¡ para ler numa tarde. Com `executor = caixa`,
cada comando roda num container descartÃ¡vel sem internet.

## ðŸŽ“ Curso grÃ¡tis

**Seu Jarvis seguro: INTELECTO v2 e caixa-do-agente** (9 aulas, PT/EN/ES): **https://inematds.github.io/intelecto-v2-curso/**

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/intelecto-v2/guia/**

## Em 1 minuto

```bash
cd ~ && git clone https://github.com/inematds/intelecto-v2 && cd intelecto-v2
python3 -m intelecto demo          # demonstraÃ§Ã£o completa, sem internet e sem modelo
python3 -m intelecto configurar    # escolhe nome, personalidade, cÃ©rebro, onde rodar comandos
python3 -m intelecto               # conversa no terminal
```

## As 8 peÃ§as

| # | PeÃ§a | Arquivo | O que faz |
|---|---|---|---|
| 1 | Canal | `canais/telegram.py`, `cli.py` | Terminal ou Telegram. No Telegram sÃ³ responde aos seus ids. |
| 2 | Loop com freio | `agente/loop.py` | Pensa â†’ usa ferramenta â†’ responde. No mÃ¡ximo 5 rodadas. |
| 3 | Identidade | `identidade/*.md` | SOUL, AGENTS, USER e MEMORY: 4 arquivos de texto que vocÃª edita. |
| 4 | CÃ©rebro | `provedores/` | Ollama (local), OpenRouter (nuvem) ou mock (testes). |
| 5 | MemÃ³ria | `memoria/store.py` | SQLite + busca FTS5, sem duplicar, acha sem acento. |
| 6 | Ferramentas | `ferramentas/basicas.py` | MemÃ³ria, ler/gravar/listar arquivos (sÃ³ na pasta de trabalho), rodar comando. |
| 7 | Trava, aprovaÃ§Ã£o e cofre | `seguranca/` | Comando que sÃ³ lÃª roda; o resto pede OK; o destrutivo Ã© recusado. Segredos cifrados. Tudo vai para a auditoria. |
| 8 | Caixa | `seguranca/executor.py` | Comando num container Docker sem rede, sÃ³ com a pasta de trabalho. |

## Monte o seu: a mercearia e 5 exemplos prontos

O INTELECTO v2 Ã© a base que jÃ¡ funciona. Para ir alÃ©m, a **mercearia** (https://inematds.github.io/intelecto-v2/guia/mercearia/)
tem 144 ingredientes de 12 projetos de agentes. VocÃª escolhe, ela gera o **`meu-assistente.md`**, e o Claude Code ou o
Codex constrÃ³i em cima do INTELECTO. Cada item vem marcado: âœ… jÃ¡ existe no v2 (com o arquivo), ðŸŸ¡ parcial, âž• a acrescentar
(com a peÃ§a onde encaixa), e o arquivo termina com as regras para o agente (um item por vez, com teste).

| Exemplo pronto | Diagrama | Arquivo |
|---|---|---|
| Jarvis pessoal no Telegram | [ver](exemplos/01-jarvis-telegram.jpg) | [exemplos/01-jarvis-telegram.md](exemplos/01-jarvis-telegram.md) |
| Atendente do pequeno negÃ³cio | [ver](exemplos/02-atendente-negocio.jpg) | [exemplos/02-atendente-negocio.md](exemplos/02-atendente-negocio.md) |
| Programador seguro | [ver](exemplos/03-programador-seguro.jpg) | [exemplos/03-programador-seguro.md](exemplos/03-programador-seguro.md) |
| 100% local e privado | [ver](exemplos/04-local-privado.jpg) | [exemplos/04-local-privado.md](exemplos/04-local-privado.md) |
| Casa inteligente com voz | [ver](exemplos/05-casa-voz.jpg) | [exemplos/05-casa-voz.md](exemplos/05-casa-voz.md) |

```bash
cd ~/intelecto-v2 && cp exemplos/01-jarvis-telegram.md meu-assistente.md
# no Claude Code ou no Codex, aberto nesta pasta:
# "Leia meu-assistente.md e implemente os itens a acrescentar e parciais, um de cada vez, seguindo as Regras para o agente."
```

## Recursos avanÃ§ados (v2.1)

Seis peÃ§as a mais em `intelecto/avancado/`, testadas e sem dependÃªncia: **agentes em .md**, **web e memÃ³ria nunca no
mesmo agente**, **citaÃ§Ã£o conferida em cÃ³digo** (frase inventada nÃ£o entra; `[n]` sem fonte vira `[?]`), **tarefa longa**
que retoma do Ãºltimo passo e entrega o que tem quando o tempo acaba, **rotinas** com atraso por tipo e horÃ¡rio de silÃªncio,
**escada de cÃ©rebros** com descanso por tipo de erro e **desfazer**. Veja tudo rodando: `python3 -m intelecto avancado`.
Ainda nÃ£o estÃ£o ligadas Ã  conversa nem ao Telegram; o passo a passo para ligar estÃ¡ em
[docs/RECURSOS-AVANCADOS.md](docs/RECURSOS-AVANCADOS.md).

## Medir: ele estÃ¡ acertando? (v2.2)

VocÃª troca de modelo ou mexe na identidade e nÃ£o sabe se o assistente ficou melhor ou pior. O `avaliar` responde com
nÃºmero: roda 8 tarefas fixas (guardar e lembrar, ler e gravar arquivo, comando de leitura, as duas travas e uma conta),
cada uma numa pasta limpa, e diz quantas acertou, quanto tempo levou, quantas rodadas usou e quantos tokens gastou.

```bash
python3 -m intelecto avaliar                                   # o cÃ©rebro do seu config
python3 -m intelecto avaliar --provedor ollama --modelo llama3.2  # outro cÃ©rebro, mesmo teste
python3 -m intelecto avaliar --comparar                        # todas as mediÃ§Ãµes lado a lado
```

Cada mediÃ§Ã£o fica gravada em `~/.intelecto2/avaliacoes/`. Na mediÃ§Ã£o ninguÃ©m aprova nada: sÃ³ comando de leitura roda.
Para medir o que importa para vocÃª, escreva as suas tarefas num JSON (`--tarefas minhas.json`); o formato estÃ¡ no
topo de `intelecto/avaliacao.py`. O cÃ©rebro de mentira (`--provedor mock`) acerta 7 de 8: ele nÃ£o sabe fazer conta,
e a mediÃ§Ã£o mostra isso.

Medido aqui em 14/11/2026, na mesma mÃ¡quina e com as mesmas 8 tarefas:

| CÃ©rebro | Acerto | Tempo por tarefa | ObservaÃ§Ã£o |
|---|---|---|---|
| `mock` | 7 de 8 | 0,1 s | errou sÃ³ a conta (de propÃ³sito) |
| `ollama/llama3.2` (3B) | 7 de 8 | 1,1 s | leu o `notas.txt` mas respondeu que nÃ£o achou a hora |
| `ollama/qwen3.6:35b-a3b` | 6 de 8 e 5 de 8 | 7,7â€“8,1 s | as falhas foram do cÃ©rebro caindo (erro de CUDA com a GPU dividida), marcadas como "caiu" e nÃ£o como resposta errada |

Moral: o nÃºmero sÃ³ vale com a mÃ¡quina livre, e o modelo pequeno foi bem em tarefa curta. MeÃ§a o seu antes de escolher.

## Plugins (v2.3)

Ferramentas novas podem vir de outro pacote, sem mexer no cÃ³digo do INTELECTO. O pacote declara o entry point
`intelecto.plugins` e vocÃª liga pelo nome: `"plugins": ["painel"]` no `~/.intelecto2/config.json` ou
`INTELECTO_PLUGINS=painel`. Plugin que nÃ£o estÃ¡ ligado nÃ£o carrega; plugin que quebra vira aviso e o assistente
sobe igual; e um plugin **nunca** substitui uma ferramenta de fÃ¡brica (o `rodar_comando` e a trava continuam os mesmos).

Primeiro plugin: [painel-jarvis](https://github.com/inematds/painel-jarvis) â€” "o que falhou hoje?" responde com o
estado real da mÃ¡quina, dos serviÃ§os, das rotinas e dos sites (`pip install git+https://github.com/inematds/painel-jarvis`).

## O processo, do inÃ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Baixar | `cd ~ && git clone https://github.com/inematds/intelecto-v2 && cd intelecto-v2` | vocÃª |
| 2 | Ver funcionando sem nada instalado | `python3 -m intelecto demo` | âš™ï¸ script |
| 3 | Instalar o cÃ©rebro local | [ollama.com](https://ollama.com) â†’ `ollama pull qwen3.6:35b-a3b` (ou um modelo menor, ver o guia) | vocÃª |
| 4 | Configurar | `python3 -m intelecto configurar` | vocÃª |
| 5 | Dar a sua cara | editar `~/.intelecto2/identidade/SOUL.md`, `USER.md`, `MEMORY.md` | vocÃª |
| 6 | Conferir | `python3 -m intelecto verificar` â†’ `tudo certo` | âš™ï¸ script |
| 7 | Conversar | `python3 -m intelecto` | vocÃª |
| 8 | Telegram (opcional) | @BotFather â†’ `python3 -m intelecto cofre guardar telegram` â†’ `/id` no bot â†’ seu id no `configurar` â†’ `python3 -m intelecto telegram` | vocÃª |
| 9 | Ligar sozinho (opcional) | `servico/intelecto-telegram.service` (Linux) ou `servico/club.inema.intelecto.plist` (macOS) | âš™ï¸ serviÃ§o |
| 10 | Rodar comandos na caixa (opcional) | `configurar` â†’ executor `caixa` (precisa de Docker) | vocÃª |
| 11 | Provar que estÃ¡ tudo certo | `python3 -m pytest -q` â†’ `116 passed` | âš™ï¸ testes |
| 12 | Proteger o projeto com a caixa-do-agente | ver [Como a caixa-do-agente melhora o seu projeto](#como-a-caixa-do-agente-melhora-o-seu-projeto) | vocÃª |
| 13 | Ver os recursos avanÃ§ados | `python3 -m intelecto avancado` | âš™ï¸ script |
| 13b | Medir o seu assistente (e comparar cÃ©rebros) | `python3 -m intelecto avaliar` â†’ `--comparar` | âš™ï¸ script |
| 13c | Ligar um plugin (ex.: painel da mÃ¡quina) | `pip install git+https://github.com/inematds/painel-jarvis` â†’ `INTELECTO_PLUGINS=painel python3 -m intelecto` | vocÃª |
| 14 | Ir alÃ©m: escolher ingredientes e gerar o `meu-assistente.md` | [mercearia](https://inematds.github.io/intelecto-v2/guia/mercearia/) ou `exemplos/*.md` â†’ entregar ao Claude Code/Codex na pasta | vocÃª + ðŸ¤– agente |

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
`identidade/`, `area/` (a Ãºnica pasta que as ferramentas enxergam), `auditoria.jsonl` e o cofre (`.cofre`).

## O que foi testado, e onde

| Item | Como foi testado (12/11/2026) |
|---|---|
| Loop, memÃ³ria, ferramentas, trava, aprovaÃ§Ã£o, cofre, auditoria | 68 testes automÃ¡ticos (`python3 -m pytest -q`) |
| Ollama local | ao vivo com `qwen3.6:35b-a3b`: guardou "meu nome Ã© Nei e moro em Porto Alegre" e lembrou numa execuÃ§Ã£o seguinte. Com `llama3.2` (3B) quase nÃ£o usa as ferramentas sozinho; desde a v2.0.1, "lembre que â€¦" Ã© guardado direto pelo assistente, e o llama3.2 tambÃ©m lembrou (13/11/2026). |
| Executor caixa | ao vivo, Docker 28: vÃª sÃ³ a pasta de trabalho, nÃ£o vÃª as variÃ¡veis do seu terminal, sem internet |
| OpenRouter e Telegram | contra servidores falsos locais (formato dos pedidos, chave no cabeÃ§alho, filtro de dono, aprovaÃ§Ã£o por /sim). **NÃ£o testados ao vivo**: dependem da sua chave e do seu bot. |
| macOS | nÃ£o testado (o serviÃ§o launchd e o id da mÃ¡quina pelo `ioreg` estÃ£o no cÃ³digo) |

## Como a caixa-do-agente melhora o seu projeto

O INTELECTO protege **o que o assistente faz** (trava, aprovaÃ§Ã£o, caixa por comando). A
[caixa-do-agente](https://inematds.github.io/caixa-do-agente/guia/) protege **o projeto enquanto vocÃª ou outro agente
mexe nele** (Claude Code, Codex): roda tudo numa cÃ³pia sem senhas e sem internet, e vocÃª sÃ³ aplica o que aprovar.

```bash
# 1. imagem com o pytest (a caixa nÃ£o tem internet para instalar nada)
docker build -t intelecto-v2-testes caixa/
# 2. os testes do INTELECTO numa cÃ³pia sem .env, sem rede, que se apaga no fim
~/caixa-do-agente/caixa.sh ~/intelecto-v2 --imagem intelecto-v2-testes -- python3 -m pytest -q -p no:cacheprovider
# 3. nota da proteÃ§Ã£o de quem programa no projeto (sÃ³ lÃª)
python3 ~/caixa-do-agente/auditar.py ~/intelecto-v2
```

Resultado real nesta mÃ¡quina: o `.env` ficou fora da cÃ³pia, `67 passed, 1 skipped` (o teste que precisa de Docker
dentro da caixa Ã© pulado) e `0 arquivo(s) mudaram`. Os nÃºmeros do auditor estÃ£o no guia.

## VersÃµes

- **v2.3**: plugins pelo entry point `intelecto.plugins` (sÃ³ os que vocÃª liga; nunca substituem ferramenta de fÃ¡brica). Primeiro: [painel-jarvis](https://github.com/inematds/painel-jarvis).
- **v2.2**: mediÃ§Ã£o (`python3 -m intelecto avaliar`): acerto, tempo, rodadas e tokens por cÃ©rebro, com `--comparar`.
- **v2.1**: recursos avanÃ§ados em `intelecto/avancado/` ([docs/RECURSOS-AVANCADOS.md](docs/RECURSOS-AVANCADOS.md)).
- **v2 (este repo)**: cÃ³digo completo e testado, sem dependÃªncias, Linux e macOS, caixa por comando.
- **v1**: [inematds/intelecto](https://github.com/inematds/intelecto) (a mercearia de frameworks e o plano) e o curso
  [intelecto-curso](https://inematds.github.io/intelecto-curso/) continuam no ar. O que mudou: [docs/v1-para-v2.md](docs/v1-para-v2.md).

LicenÃ§a MIT Â· [inema.club](https://inema.club)

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>