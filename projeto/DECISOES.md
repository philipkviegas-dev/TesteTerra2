# Decisões de design (respeitar)

## Mundo e tempo
- Ritmo: 1 dia = 0,5 s a 1× (`SIM_UPS`); velocidades 0,001×, 0,01×, 0,5×, 1×, 3×, 8×, 20×, 50× (as altas ficam limitadas pelo orçamento de 14 ms por quadro). Teclas 1–8.
- Todos os habitantes começam iguais; a personalidade nasce das interações. Só eventos externos mudam a sensibilidade.
- Calendário real: o ano tem 365 dias (estações de ~91); cada dia é um ciclo completo manhã/tarde/noite (o `day` do código); a barra mostra "Dia X · Estação · Ano Y". Idade, eras e história seguem contando ciclos (`day`), não anos do calendário. Regiões com área para 60 pessoas; mapa com 2 continentes, capacidade de mais de 1 milhão.
- Cada pessoa é um indivíduo mesmo longe da câmera ("Livro do Mundo", fichas compactas).
- Culturas começam iguais (dos 10 fundadores) e divergem; há leis, regimes, diplomacia, guerras e secessões.
- A história leva ao menos 5 mil anos até os dias de hoje (`ERA_ANOS` soma 5050; já atendido).

## Começo sem construção humana
- No início não existe nenhuma construção; os primeiros habitantes decidem como e onde construir moradia e locais de convivência (`buildOwnHouse`, `buildPonto`).
- Quem não tem casa pronta dorme no acampamento (`centro`), à vista. Quem tem casa pronta (ou a do cônjuge/pais) dorme dentro dela (`casaDe`). `casaA/B/C` não são mais destino de ninguém.
- Casa tem lotação máxima pelo tamanho (`casaCap`); quem não cabe ou não tem casa dorme ao relento: risco de ataque/doença, menor com fogo, abrigo e defesas, maior no inverno/chuva e para crianças. Criança longe dos pais corre mais risco de morrer; os pais sentem medo e vão buscá-la (`criancaSo`, `filhosSos`).
- Lotação depende da sociedade (`casaCap`): sem dinheiro/propriedade a casa é coletiva e apertada (3/4/6/10/16, hub +6; família, crianças primeiro). Com propriedade (`moeda`) a casa é de quem a possui: dorme nela o dono e quem ele convida (`convidado`: cônjuge, filhos menores, pais idosos; filhos adultos/outros parentes se generoso); quem não tem casa fica na rua. Capacidades crescem com a era: 4/6/12/30/80, e na era moderna (eletricidade ou últimas 3 eras) 4/8/30/120/400 (prédio comporta centenas), hub +20.
- Custo e riqueza [S60]: tudo tem custo (`custo`, `pagaCusto`). Antes da moeda paga-se em comida (limite 6 por pessoa); depois, em moedas. Casa, ponto de encontro e obras custam; obra sem financiamento anda mais devagar (`obraFinancia`, `p.fin`). Classes sociais por patrimônio (miséria→elite, Gini no Livro, aba "Riqueza e custos"); 3+ anos de pobreza crônica dão risco de morte por miséria e empurram a crimes patrimoniais conforme a época (`crimePobreza`): furto de comida (sem moeda); furto de bolsa e assalto de estrada (moeda até o Renascimento); arrombamento, roubo e furto de loja (era industrial e moderna); golpe, fraude e assalto (era digital).
- Alvo do crime por pobreza: após 3 anos seguidos na pobreza há chance anual de crime. Região com classes média/rica: a vítima é alguém de classe média ou rica. Região pobre (maioria em miséria/pobreza): a vítima é quem aparenta ter mais ou os iguais (patrimônio ≥ 80% do dele).
- Antes da moeda a riqueza em comida usa média móvel dos últimos anos (a despensa oscila com a fome) e piso de referência 4. Com propriedade, amigos e conhecidos necessitados podem ser abrigados conforme a bondade do dono (`hospedagem`); família continua com prioridade.
- Civilizações pouco desenvolvidas: tendas (3 variações: couro, pele, folhas), depois cabanas (descoberta "abrigo"), casas, sobrados e prédios.
- Câmera livre na cidade (arrastar, setas/WASD, tecla C, botão Livre).

## Medo e autopreservação
- Lá fora é perigoso: o medo cresce com a distância do acampamento, a noite, sustos e tensão; cai com fogo, abrigo, lança, leis, grupo e familiaridade.
- Distância real cansa, dá fome e pode matar; cansaço, fome e distância pesam nas decisões; quem está longe e exausto volta ao acampamento.
- Outros povos, raças e criaturas hostis por perto aumentam o medo de se afastar.

## IAs do jogo
- O formato de entrada dos modelos de texto não muda sem mudar também o JS (`netPredict`, `deuzPredict`, `arqPredict`, `menteFeat`).
- O Arquiteto aprende obras novas por retreino (ver ROADMAP).

## Visual
- Todo sprite de construção (`PXS.*`) deve ser bem maior que um habitante: altura mínima 16 px (habitante ~9 px). Novos sprites seguem essa regra.
- Nuvens de tela desligadas na cidade (andavam junto com a câmera).
- Voltar do mapa para a cidade leva a câmera direto ao alvo (sem efeito de rebobinar).
