# Jornada dos Agentes — do chat ao criador de agentes

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Do chat ao criador de agentes](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html)

## O que é

Este repositório reúne os exercícios da série ARCKHÉ AI "Do chat ao criador de agentes". São quatro sequências, em ordem: usar o agente no terminal, montar um assistente pessoal pelo Telegram, colocar tarefas numa fila que roda sozinha e automatizar redes sociais com aprovação sua. Serve para quem já usa o chat da IA e quer que ela trabalhe por conta própria. Cada exercício tem um "pronto quando" que diz se você terminou. Você precisa de um computador, do terminal e do Claude Code ou do Codex.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/**

## As 4 sequências

A ordem importa: sem a sequência 1, as outras não ficam de pé. Sem milagre: o sistema precisa rodar correto antes de rodar sozinho.

| # | Sequência | Exercícios | Base |
|---|---|---|---|
| 1 | Do chat para o terminal (OSWork) | [exercicios/01-oswork.md](exercicios/01-oswork.md) | [curso](https://linnoff88-dev.github.io/arckhe-jornada-agentes/oswork-quick/) · [área](https://linnoff88-dev.github.io/arckhe-jornada-agentes/oswork/) |
| 2 | Crie o seu Jarvis (INTELECTO) | [exercicios/02-jarvis.md](exercicios/02-jarvis.md) | [INTELECTO](https://linnoff88-dev.github.io/arckhe-jornada-agentes/intelecto/) · [curso](https://linnoff88-dev.github.io/arckhe-jornada-agentes/intelecto-curso/) · [área](https://linnoff88-dev.github.io/arckhe-jornada-agentes/jarvis/) |
| 3 | Filas de agentes (arckheccbot) | [exercicios/03-filas.md](exercicios/03-filas.md) | [guia](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) · [curso](https://linnoff88-dev.github.io/arckhe-jornada-agentes/arckheccbot.html) |
| 4 | Redes sociais no automático | [exercicios/04-redes.md](exercicios/04-redes.md) | [reel7etapas](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) · [promoavatar](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) · [promoavatar3](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) · [finviral](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) · [saudeviral](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) · [advviral](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html) |

Página da série: https://linnoff88-dev.github.io/arckhe-jornada-agentes/do-chat-ao-agente/

## Fila caseira

`ferramentas/fila-caseira.sh` é uma fila mínima para entender a ideia antes do arckheccbot: cada arquivo em `entrada/` vira uma tarefa, a resposta vai para `feito/`, o erro vai para `falhou/`, e uma rodada interrompida retoma de onde parou.

```bash
mkdir -p fila/entrada
echo "Resuma em 5 linhas o que é uma fila de tarefas." > fila/entrada/01.md
echo "Liste 3 riscos de deixar um agente rodando sozinho." > fila/entrada/02.md
./ferramentas/fila-caseira.sh fila          # motor padrão: claude
./ferramentas/fila-caseira.sh fila codex    # ou o Codex
```

## Vídeos

Cinco vídeos (abertura + um por sequência), cada um com a sua página explicativa em [serie/](https://linnoff88-dev.github.io/arckhe-jornada-agentes/serie/jornada-ia/) (PT/EN/ES). Roteiros: [videos/roteiros.md](videos/roteiros.md).

## Estrutura

```
exercicios/            exercícios em PT (en/ e es/ traduzidos)
ferramentas/           fila-caseira.sh
guia/                  página do guia (PT, en/, es/)
videos/roteiros.md     roteiros dos 5 vídeos
```

---

Tudo aberto e gratuito no **[ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-jornada-agentes/guia/index.html)**.
