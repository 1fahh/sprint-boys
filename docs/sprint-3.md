# Sprint 3 (24/11 a 01/12)

**Meta:** só o criador controla a sala, histórico das estimativas e teste com alguém de fora.

## Daily (19:10, 10 min, Sala)
Resumo do que foi feito, conforme o histórico do repositório e do board.

| Pessoa | O que fez | Impedimento |
| --- | --- | --- |
| Gustavo | Definiu a regra do criador e do histórico; aceitou os pull requests #22 (histórias 9 e 10) e #24 (bug #23); testou no celular com o Gustavinho; moveu os cartões para Pronto em 28/11 | Nenhum |
| Carlos | Conduziu as cerimônias; fechou as métricas das 3 Sprints | Nenhum |
| Enzo | Implementou as histórias 9 e 10 (PR #22, 25/11) e a correção da edição da história (PR #24, 25/11); testou à mão no site | Nenhum |

## Review
| Cartão | Pontos | Passou? | Observação |
| --- | --- | --- | --- |
| 9. Só quem criou a sala libera, revela e abre nova rodada | 3 | [x] sim  [ ] não | O servidor recusa quem não criou a sala; pull request #22 aceito em 25/11 |
| 10. Consultar o histórico das estimativas | 5 | [x] sim  [ ] não | Rodada, história e pontos confirmados; pull request #22 aceito em 25/11 |

Fora do plano: bug #23 (só o facilitador edita a história), corrigido no pull request #24, aceito em 25/11.

Teste com alguém de fora: o Gustavinho entrou na sala, votou e viu os votos revelados no celular, sem travar. Nenhum problema novo entrou no backlog. Nenhuma história voltou para o backlog.

## Erro da IA desta Sprint
A IA especificou que o histórico mostraria a data e a carta sugerida como pontuação final. O código entregue mostra rodada, história e pontos confirmados pelo facilitador, sem data. O Gustavo conferiu no código antes de aceitar.

## Retrospectiva final
- A ação da Sprint 2 ("definir a regra e os critérios no Planning e mover o cartão no dia em que muda de coluna") foi cumprida? **Em parte.** A regra e os critérios das histórias 9 e 10 foram escritos no Planning de 24/11 e o código foi mergeado em um dia. Os cartões só foram movidos para Pronto no board em 28/11, três dias depois do aceite.
- O que repetir: definir a regra e os critérios de cada história no Planning (as histórias 9 e 10 foram implementadas em um dia depois disso).
- O que mudar: mover os cartões no dia em que mudam de coluna, e não todos no último dia.
- Ação para os próximos projetos (dono e prazo): escrever a regra e os critérios no Planning e mover cada cartão no dia em que muda de coluna. Gustavo (regras no Planning), Carlos (cobrar o board na Daily) e Enzo (mover os próprios cartões ao commitar). Verificação: burndown caindo em degraus e Cycle Time medido por cartão.
