# Projeto Ilha Viva

Simulador de vida estilo Tomodachi Life em que "tudo é possível" e cada habitante decide a própria vida.
O jogo inteiro é `ilha-viva.html` (um arquivo). Este diretório reúne o que foi decidido e feito, para não depender de conversas antigas.

## Documentos
| Arquivo | Conteúdo |
|---|---|
| [DECISOES.md](DECISOES.md) | Regras de design do Philip (o que não se muda sem perguntar) |
| [HISTORICO.md](HISTORICO.md) | O que foi construído, em ordem, com o commit de cada etapa |
| [ROADMAP.md](ROADMAP.md) | Pendências, ideias e perguntas em aberto |
| [AGENTE_CONSTRUCOES.md](AGENTE_CONSTRUCOES.md) | Como funciona a esteira conceito → sprite → uso → entrega |
| [../CLAUDE.md](../CLAUDE.md) | Instruções para o Claude Code (treino das IAs, mapa do código) |

## Como testar
- Servidor local: configuração `ilha-viva` em `.claude/launch.json` (python http.server, porta 8765).
- Abrir `http://localhost:8765/ilha-viva.html`; no console, `startAt(<região>)` inicia o jogo (recebe um objeto de região, ex. `MAP.regions.find(r=>r&&!r.sea&&r.res)`).
- Build de teste para outras pessoas: `build-teste/ilha-viva-build-teste.html`.

## Convenções de trabalho
- Português do Brasil sempre.
- Commits locais com `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`; o push é do Philip.
- Subagentes: sempre modelo haiku, esforço baixo.
- Toda novidade deve dar à IA do personagem algo a viver e a perder (memória `regra-viver-e-temer-perder`).
- Ao criar um setor novo no HTML: numerar `[Sxx]` e acrescentar ao índice no topo do script.
