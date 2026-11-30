# Banco de dados (Neon, Postgres)

Os comandos para criar as tabelas estão em `db/schema.sql`. Em um banco já criado, rodar uma vez no SQL Editor do Neon `db/migracao-sprint-2.sql` (colunas `open` e `creator`) e `db/migracao-sprint-3.sql` (tabela `history`), antes do deploy.

## rooms
| Coluna | Tipo | Significado |
| --- | --- | --- |
| code | text (chave) | Código da sala, 4 letras |
| story | text | História da rodada |
| revealed | boolean | Votos revelados |
| round | integer | Número da rodada |
| open | boolean | Votação liberada na rodada atual (Sprint 2, história 7) |
| creator | text | Nome de quem criou a sala, o facilitador (Sprints 2 e 3, histórias 7 e 9); salas antigas ficam sem criador |
| created_at | timestamptz | Quando foi criada |

## players
| Coluna | Tipo | Significado |
| --- | --- | --- |
| room_code | text | Sala (apaga junto com a sala) |
| name | text | Nome do jogador (chave junto com a sala) |
| vote | text | Voto da rodada |
| joined_at | timestamptz | Quando entrou |

## history (Sprint 3, história 10)
| Coluna | Tipo | Significado |
| --- | --- | --- |
| room_code | text | Sala (apaga junto com a sala) |
| round | integer | Número da rodada confirmada (chave junto com a sala) |
| story | text | História daquela rodada |
| points | integer | Pontos finais confirmados pelo facilitador |
| created_at | timestamptz | Quando a rodada foi confirmada |

Uma linha entra em `history` quando o facilitador confirma os pontos de uma rodada. Se ele confirmar de novo na mesma rodada, a linha é atualizada, e o histórico não é apagado ao abrir nova rodada.
