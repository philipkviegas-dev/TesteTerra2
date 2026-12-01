# Histórico (do mais recente ao mais antigo)

## Esta etapa
- Ritmo do tempo: a 1× um dia (ciclo manhã/tarde/noite) dura 0,5 s (antes ~53 s); vida, economia e história escalam junto porque contam dias. Novas velocidades 0,5× (1 s/dia), 0,01× (50 s/dia) e 0,001× (8 min 20 s/dia); o simulador roda em passos de até 4 por quadro, com teto de 14 ms.
- Escala dos sprites: todas as obras da cidade em pixels ficam com no mínimo 16 px de altura (habitante adulto tem ~9 px); cabana, casas, paliçada, pomar, iglu, curral, horta, ponte, estrada, salina etc. foram ampliados ou ganharam torre/mastro/espantalho.
- Calendário honesto: o contador de dias passou a contar ciclos manhã/tarde/noite; ano = 365 dias, estações de ~91 dias, chuva por meio-dia; idade e eras continuam contando ciclos.
- Crime por pobreza escolhe a vítima conforme a região: média/rica em região com classes; quem tem mais ou os iguais em região pobre.
- Calibragem pré-moeda: a comida entra no patrimônio como média móvel (`_pf`) e o piso de referência caiu para 4; Gini de ~0,75 para ~0,3–0,55.
- Hospedagem por generosidade (`hospedagem`): com propriedade, quem não tem casa da família pode dormir na casa de amigo (relação alta) ou, se o anfitrião é bondoso, de conhecido necessitado; gera laço e memória nos dois.
- Pobreza leva a crimes patrimoniais por época (`crimePobreza`).
- Custo e riqueza [S60]: custo em comida (pré-moeda) ou moedas; casa/ponto/obras pagos; classes sociais, Gini, pobreza crônica (risco de morte, furto), ficha e aba "Riqueza e custos" no Livro.
- Lotação corrigida: primitivo = casa coletiva apertada; com propriedade, só dono e convidados dormem na casa, e prédios modernos comportam centenas (até 400).
- Moradia e perigo: lotação máxima por tamanho da casa (3/4/6/10/16), quem não cabe dorme ao relento; dormir sem teto dá chance de ataque na noite e de doença (e morte); criança longe dos pais morre mais, e os pais temem, pensam e vão buscá-la.
- Tempo: calendário real (Dia · Estação · Ano), estações com nomes reais, chuva por blocos de 2 dias, aviso de troca de estação; ritmo da simulação igual (ano = ciclo).
- Câmera/profundidade: prédios de lugar encaixados no tile (âncora y+2 como as casas), obras largas ordenadas mais à frente (+1,4), lote rural exatamente no tile vizinho (12×6 px).
- `3cbbf9a` Sono ligado à casa construída: dono/cônjuge/filhos dormem dentro da casa pronta na cidade (`casaDe`); sem casa, no acampamento.
- `57c671b` Fim da "casa invisível": alvo de movimento e nascimento passam a ser o acampamento; tendas com 3 variações.
- `4fd3fca` Vigia/farol, enfermaria e cisterna (agente de construções): obras, usos (vigiar, tratar, abastecer), sprites por era, alerta de desastre, doença e seca no Livro.
- `2f413dd` Comércio do sal e da colheita da estufa: preço por escassez no Livro, rotas de caravana, falta de sal que dói.
- `6197fe3` Manchetes grandes na tela, ranking de povos e verbos da Fábula (banhar, estufar, salgar, zelar).
- `06c8bf5` Ameaça de outros povos/raças/criaturas aumenta o medo de se afastar.
- `aa448b2` Nuvens de tela desligadas; câmera vai direto ao alvo ao voltar do mapa.
- `3ddad7a` Autopreservação: distância cansa, dá fome e pode matar.
- `43a4599` Medo do desconhecido [S59].
- `d7f76c4` Termas, estufa e salina (1ª rodada do agente de construções); Arquiteto retreinado com as 3 classes.
- `3f3eb3c` Começo sem construção humana; câmera livre na cidade.

## Base anterior (resumo)
- Mapa da cidade 64× maior (400×272 tiles), regiões fundidas (capacidade até 4000), terra/propriedade/hipoteca/aluguel/leis no Livro, prédios isométricos, mercado estatístico para população distante, brigas e batalhas visuais, ambiente (mar, céu, dia/noite, biomas, rios, pontes, moinhos, usina).
- Kit de treino das IAs (`treinar_pequenos.py`, `treinar_linguagem.py`, exportação para Ollama): ver CLAUDE.md e LEIA-ME.txt.

## Material de apoio já levantado
- Análise de vídeos de referência: aplicadas as manchetes e o ranking de tribos. Não aplicadas: modo de episódios curtos e mundos gêmeos.
