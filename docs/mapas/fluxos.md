# Mapa de fluxos

Fluxo planejado para a mesa de quatro jogadores. Veja no [README](../../Readme.md#projeto-e-aplicação) o que mudou no aplicativo.

## Preparar a mesa

**Anfitrião e convidados**

1. O anfitrião cria a sala e compartilha o código (UC-001).
2. Os convidados entram com apelidos distintos (UC-002).
3. Com quatro jogadores, o anfitrião inicia e o sistema monta as duplas (UC-003).
4. O sistema distribui três cartas por assento, revela a vira e registra o turno inicial (UC-009).

## Jogar uma mão

**Jogador da vez**

1. A mesa mostra o turno e o placar (UC-007). O jogador da vez seleciona uma carta da própria mão (UC-004).
2. A cada jogada válida, o sistema avança o turno ou, após a quarta carta, resolve a rodada e verifica o resultado da mão (UC-010).
3. Se a mão terminar, contabiliza o valor aceito para a vencedora ou mantém o placar em caso de empate (UC-011).
4. Com placar abaixo de 12 para ambas as duplas, abre a próxima mão com o assento de abertura seguinte (UC-009).

## Negociar o truco

**Jogador da vez e dupla desafiada**

1. O jogador da vez pede Truco (3). A mesa aguarda a resposta (UC-005).
2. A dupla desafiada aceita, corre ou aumenta (UC-006). Aceitar aplica o valor proposto e retoma o turno. Correr encerra a mão e aciona o UC-011.
3. Aumentar aceita o valor em disputa e passa a decisão para a outra dupla (UC-012). A escala é Truco (3) → Seis → Nove → Doze. Em Doze, só cabe aceitar ou correr.
4. Se uma dupla pede Seis e a outra corre, a autora de Seis recebe 3 pontos, o último valor aceito (UC-011).

## Ver o resultado

1. Ao atingir ou ultrapassar 12 pontos, o sistema encerra a partida e grava a vencedora e o placar final (UC-011).
2. O jogador consulta o resultado persistido (UC-008).
