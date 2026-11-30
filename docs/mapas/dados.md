# Mapa de dados

## Entidades e responsabilidades

| Entidade | Dados principais | Relação |
|---|---|---|
| Sala | Código, estado | Recebe de um a quatro jogadores e dá origem a até uma partida. |
| Jogador | Apelido, número do assento, papel na sala | Participa de uma sala. Ao iniciar a partida, integra uma dupla. |
| Partida | Estado, turno atual, vencedora | Tem duas duplas e uma ou mais mãos depois de iniciada. |
| Dupla | Número, pontuação | Tem dois jogadores. |
| Mão | Número, assento de abertura, vira, valor aceito, estado e dupla vencedora quando houver | Contém até três rodadas, as cartas distribuídas e os pedidos. |
| Distribuição | Jogador, carta, estado da carta | Liga a carta à mão e ao jogador que a recebeu. |
| Rodada | Número, assento de abertura, estado e dupla vencedora quando houver | Recebe até quatro jogadas. |
| Carta | Valor, naipe | Identifica uma carta do baralho padrão. |
| Jogada | Ordem, jogador, carta jogada | Registra uma carta de uma distribuição em uma rodada. |
| Pedido | Valor aceito antes do pedido, valor proposto, dupla autora, dupla desafiada, respondente, resposta e estado | Pertence a uma mão e informa qual dupla responde. |

## Relações e visibilidade

- A sala reúne os jogadores. Quando a partida começa, cada jogador passa a integrar uma dupla.
- A mão reúne a distribuição, a vira, as rodadas e os pedidos. Cada jogada usa uma carta da distribuição daquele jogador.
- A vira e as cartas já jogadas são públicas. Só o dono vê as cartas que ainda tem na mão.
- A partida encerrada conserva o placar final e a dupla vencedora para consulta posterior.
