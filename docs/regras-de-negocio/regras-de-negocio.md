# Regras de negócio — Truco Paulista

Regras do projeto da mesa de quatro jogadores. O [README](../../Readme.md#projeto-e-aplicação) aponta as extensões do aplicativo.

## RN-001 — Sala e participantes

A sala começa em espera. Aceita quatro jogadores, com apelidos distintos na sala. Só o anfitrião inicia a partida completa. As duplas são formadas pelos assentos 1 e 3, e 2 e 4.

**Requisitos:** RF-001, RF-002, RF-003.

---

## RN-002 — Baralho e distribuição

Use 40 cartas, sem 8, 9, 10 e curingas. Cada jogador recebe três cartas e uma carta restante é revelada como vira. O primeiro jogador da primeira mão é sorteado. Nas mãos seguintes, a abertura passa ao próximo assento na ordem da mesa.

**Requisitos:** RF-003, RF-009.

---

## RN-003 — Turno e visibilidade

Só o jogador da vez joga uma carta, da própria mão, uma vez por rodada. O turno avança na ordem dos assentos. Cada jogador vê suas cartas e as informações públicas da mesa. A próxima rodada começa com o jogador da carta vencedora ou, em caso de empate, com quem abriu a rodada anterior.

**Requisitos:** RF-004, RF-007, RF-010.

---

## RN-004 — Força das cartas

Das comuns, a ordem da mais forte para a mais fraca é 3, 2, A, K, J, Q, 7, 6, 5, 4. A manilha é o próximo valor na ordem crescente, passando de 3 para 4. Manilhas superam as cartas comuns. Entre manilhas, a ordem é paus, copas, espadas e ouros. O naipe não desempata cartas comuns.

**Requisitos:** RF-004, RF-010.

---

## RN-005 — Resultado da rodada e da mão

A carta mais forte vence a rodada. Se as duas duplas empatarem na maior força, a rodada empata.

- Duas vitórias da mesma dupla encerram a mão.
- Se a primeira rodada empatar, vence a primeira dupla que ganhar uma das seguintes.
- Quem ganha a primeira leva a mão se a segunda empatar.
- Se cada dupla ganhar uma das duas primeiras e a terceira empatar, vence quem ganhou a primeira.
- Três empates encerram a mão sem pontos.

**Requisitos:** RF-004, RF-010.

---

## RN-006 — Pedido de truco

A mão começa valendo 1. O jogador da vez pode abrir a negociação pedindo Truco (3) antes de jogar, desde que a mão ainda valha 1 e não haja pedido pendente. Durante a negociação, a sequência de propostas é Truco (3) → Seis → Nove → Doze. A dupla desafiada pode propor o próximo valor ao responder. Enquanto houver pedido pendente, ninguém joga. Na regra planejada, aceitar sem contraproposta encerra a negociação da mão.

**Requisitos:** RF-005, RF-006, RF-012.

---

## RN-007 — Resposta ao pedido

Qualquer integrante da dupla desafiada pode responder. Vale a primeira resposta válida. Aceitar aplica o valor proposto e retoma o turno interrompido. Correr encerra a mão e dá à dupla que pediu o último valor aceito. Aumentar aceita o valor em disputa e envia uma contraproposta no próximo valor à outra dupla. Em Doze só cabe aceitar ou correr. Se uma dupla pede Seis e a outra corre, a autora do pedido ganha 3 pontos, pois Truco (3) foi o último valor aceito.

**Requisitos:** RF-006, RF-011, RF-012.

---

## RN-008 — Placar e fim da partida

A dupla vencedora da mão recebe o valor aceito, salvo a mão empatada, em que ninguém pontua. A primeira dupla a atingir ou ultrapassar 12 vence. O sistema registra o placar final e bloqueia novas jogadas e pedidos.

**Requisitos:** RF-004, RF-006, RF-008, RF-011.

## Referências adotadas

- [Regulamento de Truco Paulista do VI JUFFS](https://site-antigo-2025.uffs.edu.br/pastas-ocultas/bd/pro-reitoria-de-assuntos-estudantis/arquivos/regulamento-truco-paulista/%40%40download/file)
- [Regulamento de Truco da OAB-SP/CAASP](https://www.caasp.org.br/siteold/JAP/doc/Regulamentos/Truco/Regulamento.pdf)

As regras de sala digital, abertura de mão, retomada de turno e etapas de negociação adotadas estão explícitas acima.
