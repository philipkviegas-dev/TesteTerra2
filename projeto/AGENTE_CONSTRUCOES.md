# Agente de construções

Pedido do Philip: um agente que fica criando conceitos de construções e variações, cria o sprite, aplica o uso e tudo que as IAs precisam para torná-las usáveis; ao terminar entrega os arquivos e volta a conceituar.

## Esteira
1. Conceito escrito em `conceitos/construcoes/AAAA-MM-DD-nome.md` (função, variações por era/clima/dono, o que a IA vive e perde).
2. Sprite por era/clima/dono em `PXS.<nome>` (cidade em pixels, [S54]–[S56]).
3. Uso: entradas em `OBRA`, `USO_OBRA`, `ESP_INFO/ESP_ID`, verbos da Fábula (`FAB`, `FAB_RULES`, `VIDA`), efeitos, dono, perdas e linha no Livro (`espLivro`).
4. Entrega ao Claude principal, que verifica no navegador (0 erros de console) e commita.

## Regras
- Subagentes: haiku, esforço baixo.
- Cada novidade precisa dar algo a viver e a perder à IA do habitante.
- Rodadas feitas: 1) termas/estufa/salina; 2) vigia/enfermaria/cisterna + comércio do sal.
- Agendamento (decidido em 2026-12-01): roda na nuvem, sempre, modelo haiku. Rotina `trig_01H89HVAYjRMbFMr9AYfmkfG` (https://claude.ai/code/routines/trig_01H89HVAYjRMbFMr9AYfmkfG), disparo de hora em hora (cron `43 * * * *`, mínimo da plataforma). Cada rodada cria uma branch `construcoes/AAAA-MM-DD-HHMM` (nunca push no main); se ainda houver branch `construcoes/*` não mesclada, a rodada se encerra sem fazer nada (sem sobreposição). O Philip revisa, testa e mescla a branch; para pausar, desligar a rotina no link acima.
