# Roadmap e pendências

## Perguntas em aberto
- (Resolvida) Rodadas do agente de construções: automáticas na nuvem, de hora em hora, haiku; ver AGENTE_CONSTRUCOES.md.

## Próximo
- Ritmo 0,5 s/dia: com população grande o teto de 14 ms por quadro limita a velocidade real; considerar simulação mais leve (passos maiores/amostragem) e conferir rotinas que contam atualizações ou tempo de relógio (duelos, balões de fala).
- Calendário: idade/eras contam ciclos (`day`) e não anos de 365 dias; decidir se vale rotular idades como "ciclos de vida" ou reescalar a vida.
- Ensinar o Arquiteto (retreino) a reconhecer vigia/farol, enfermaria e cisterna.
- O farol só dá alerta de desastre: falta um sistema de naufrágio para ele ter função de navegação.
- Moradia: casa alugada (`n.lar`) ainda dorme no acampamento (o imóvel não tem posição no desenho). Mostrar na ficha se a pessoa dorme ao relento/casa lotada.
- Riqueza: testar custos com moeda ativa na cidade (a simulação headless não chega à era da moeda).
- Casas dos fundadores perto do acampamento (opcional).
- Bug antigo: `world.disc.has is not a function` ao carregar estado antigo antes de `startAt`.
- Conferir de perto a aparência das tendas e do sono dentro da casa (só validado por dados e erros de console).

## Ideias dos vídeos ainda não aplicadas
- Modo de episódios curtos.
- Mundos gêmeos.

## Esteira de construções (ver AGENTE_CONSTRUCOES.md)
- Já entregues: termas, estufa, salina, vigia, enfermaria, cisterna.
- Próximas rodadas: novos conceitos em `conceitos/construcoes/`, guiados pelo que a vida dos habitantes revelar que falta.
