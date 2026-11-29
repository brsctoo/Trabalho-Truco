# Casos de uso — Truco Paulista

## UC-001 — Criar sala

**Objetivo:** Criar sala.

**Ator principal:** Anfitrião.

**Pré-condições:** O usuário informa um apelido válido.

**Fluxo principal:**

1. Usuário informa o apelido e solicita uma sala.
2. Sistema cria uma sala com código e coloca o anfitrião no primeiro assento.
3. Sistema mostra o código e as vagas.

**Fluxo alternativo ou exceção:** Apelido inválido: informar o erro e manter o formulário.

**Pós-condições:** Sala em espera com um participante.

**Referências:** RF-001, RN-001, CT-001.

---

## UC-002 — Entrar na sala

**Objetivo:** Entrar na sala.

**Ator principal:** Jogador.

**Pré-condições:** O jogador possui o código da sala e um apelido.

**Fluxo principal:**

1. Jogador informa o código e o apelido.
2. Sistema busca uma sala em espera e verifica vagas e apelido.
3. Sistema ocupa a próxima vaga e mostra os participantes.

**Fluxo alternativo ou exceção:** Sala inexistente, cheia ou já iniciada, ou apelido repetido: informar o motivo.

**Pós-condições:** Jogador associado a um assento.

**Referências:** RF-002, RN-001, CT-002.

---

## UC-003 — Iniciar partida

**Objetivo:** Iniciar partida.

**Ator principal:** Anfitrião.

**Pré-condições:** A sala está em espera e tem quatro jogadores.

**Fluxo principal:**

1. Anfitrião solicita o início.
2. Sistema valida a ocupação e forma duplas pelos assentos alternados.
3. Sistema zera o placar e aciona o UC-009 para abrir a primeira mão.

**Fluxo alternativo ou exceção:** Sala incompleta ou solicitante sem permissão: a sala continua em espera.

**Pós-condições:** Partida ativa com primeira mão pronta.

**Referências:** RF-003, RN-001, RN-002, RNF-001, fluxos relacionados UC-009, CT-003.

---

## UC-004 — Jogar carta

**Objetivo:** Jogar carta.

**Ator principal:** Jogador.

**Pré-condições:** A partida está ativa, é a vez do jogador e o jogo espera uma carta.

**Fluxo principal:**

1. Jogador seleciona uma carta da própria mão.
2. Sistema valida o turno e a carta, registra a jogada e atualiza a mesa.
3. Sistema passa a vez se a rodada estiver incompleta. Após a quarta jogada válida, aciona o UC-010.

**Fluxo alternativo ou exceção:** Carta fora da mão, jogada fora do turno ou pedido pendente: rejeitar sem mudar o estado.

**Pós-condições:** Jogada registrada e mesa atualizada.

**Referências:** RF-004, RN-003, RN-004, RN-005, RN-008, RNF-001, RNF-002, RNF-003, RNF-004, RNF-005, fluxos relacionados UC-010, CT-004.

---

## UC-005 — Pedir truco

**Objetivo:** Pedir truco.

**Ator principal:** Jogador.

**Pré-condições:** É a vez do jogador, a mão vale 1 e não há pedido pendente.

**Fluxo principal:**

1. Antes de jogar, o jogador pede Truco (3).
2. Sistema mantém o valor aceito em 1 e registra o pedido de 3 e a dupla que deve responder.
3. Sistema pausa as jogadas e mostra o pedido.

**Fluxo alternativo ou exceção:** Pedido fora do turno, após um Truco aceito ou com pedido pendente: rejeitar sem alterar a mão.

**Pós-condições:** Partida aguarda resposta da dupla adversária.

**Referências:** RF-005, RN-006, RNF-004, fluxos relacionados UC-006, CT-005.

---

## UC-006 — Responder ao pedido de truco

**Objetivo:** Aceitar, correr ou aumentar diante de um pedido pendente.

**Ator principal:** Jogador da dupla desafiada.

**Pré-condições:** Há um pedido pendente dirigido à sua dupla.

**Fluxo principal:**

1. A dupla desafiada escolhe **aceitar**, **correr** ou **aumentar**. Em Doze, só pode aceitar ou correr.
2. Sistema valida o pedido e aplica a primeira resposta válida.
3. **Aceitar:** registra o valor proposto e libera o turno interrompido. **Correr:** encerra a mão e aciona o UC-011 para pontuar a dupla autora pelo último valor aceito. **Aumentar:** aciona o UC-012 e mantém a negociação aberta.

A escala é **Truco (3) → Seis → Nove → Doze**. Se uma dupla pede Seis e a outra corre, a dupla que pediu ganha **3 pontos**, o último valor aceito.

**Fluxo alternativo ou exceção:** Resposta de outra dupla, pedido encerrado ou aumento acima do limite: rejeitar a ação.

**Pós-condições:** Pedido resolvido ou novo aumento pendente.

**Referências:** RF-006, RN-006, RN-007, RN-008, RNF-002, RNF-003, RNF-004, RNF-005, fluxos relacionados UC-011, UC-012, CT-006.

---

## UC-007 — Consultar mesa e placar

**Objetivo:** Consultar mesa e placar.

**Ator principal:** Jogador.

**Pré-condições:** Jogador está vinculado à partida.

**Fluxo principal:**

1. Jogador abre ou atualiza a mesa.
2. Sistema verifica o vínculo e monta a visão do jogador.
3. Tela mostra a mesa, o turno, o valor da mão e o placar.

**Fluxo alternativo ou exceção:** Jogador sem vínculo: negar acesso à mesa.

**Pós-condições:** Visão atual exibida.

**Referências:** RF-007, RN-003, RNF-001, RNF-004, CT-007.

---

## UC-008 — Consultar resultado final

**Objetivo:** Consultar resultado final.

**Ator principal:** Jogador.

**Pré-condições:** O jogador pertence à partida encerrada.

**Fluxo principal:**

1. Jogador abre o resultado.
2. Sistema consulta o resultado registrado.
3. Tela mostra as duplas, o placar e a vencedora.

**Fluxo alternativo ou exceção:** Partida em andamento ou sem vínculo: informar indisponibilidade.

**Pós-condições:** Resultado apresentado.

**Referências:** RF-008, RN-008, RNF-006, fluxos relacionados UC-011, CT-008.

---

## UC-009 — Distribuir cartas

**Objetivo:** Distribuir cartas.

**Acionamento:** Fluxo interno acionado automaticamente pelo sistema.

**Pré-condições:** Há quatro assentos e a partida acaba de iniciar ou continua após o encerramento de uma mão.

**Fluxo principal:**

1. Embaralhar as 40 cartas e separar três cartas distintas para cada assento.
2. Revelar uma carta restante como vira e iniciar a mão com valor aceito 1.
3. Sortear quem abre a primeira mão. Da segunda em diante, usar o assento seguinte ao de abertura da mão anterior.
4. Abrir a primeira rodada e registrar seu turno inicial. Somente o titular do assento recebe a visão das próprias cartas.

**Fluxo alternativo ou exceção:** Se a partida estiver encerrada, nenhuma mão é criada.

**Pós-condições:** Nova mão pronta, com vira pública e turno inicial registrado.

**Referências:** RF-009, RN-002, RNF-001, RNF-003, fluxos relacionados UC-003, UC-011, CT-009.

---

## UC-010 — Resolver rodada e mão

**Objetivo:** Resolver rodada e mão.

**Acionamento:** Fluxo interno acionado automaticamente pelo sistema.

**Pré-condições:** A rodada recebeu uma jogada válida de cada assento no UC-004.

**Fluxo principal:**

1. Comparar as quatro cartas considerando a vira, as manilhas e a ordem de força.
2. Registrar a dupla vencedora da rodada ou o empate entre duplas no maior valor.
3. Aplicar as regras de desempate da mão. Se a mão continuar, abrir a rodada seguinte com quem jogou a carta vencedora ou, em empate, com quem abriu a rodada anterior.
4. Se a mão terminar, registrar sua vencedora ou o empate e acionar o UC-011.

**Fluxo alternativo ou exceção:** Uma rodada incompleta fica aberta. A tentativa de reaplicar uma resolução concluída não altera o estado.

**Pós-condições:** Próxima rodada aberta ou resultado da mão apurado.

**Referências:** RF-010, RN-003, RN-004, RN-005, RNF-003, fluxos relacionados UC-004, UC-011, CT-010.

---

## UC-011 — Atualizar placar e verificar fim da partida

**Objetivo:** Atualizar placar e verificar fim da partida.

**Acionamento:** Fluxo interno acionado automaticamente pelo sistema.

**Pré-condições:** A mão terminou por resolução no UC-010 ou por corrida no UC-006.

**Fluxo principal:**

1. Se houver uma dupla vencedora, somar a ela o valor aceito. Na corrida, a vencedora é a dupla autora do pedido pendente. Em empate da mão, manter os pontos.
2. Se a dupla alcançar ou ultrapassar 12 pontos, persistir o placar final e a vencedora para o UC-008 e bloquear novas ações de jogo.
3. Se a partida continuar, acionar o UC-009.

**Fluxo alternativo ou exceção:** Se a mão já estiver encerrada, não contabilizar novamente.

**Pós-condições:** Placar atualizado uma única vez e partida encerrada ou próxima mão aberta.

**Referências:** RF-011, RN-008, RN-007, RNF-003, RNF-006, fluxos relacionados UC-006, UC-008, UC-009, UC-010, CT-011.

---

## UC-012 — Aumentar o valor da mão

**Objetivo:** Aumentar o valor da mão.

**Acionamento:** Jogador da dupla desafiada, por meio do UC-006.

**Pré-condições:** Há um pedido pendente em 3, 6 ou 9, e o jogador da dupla desafiada escolhe aumentar no UC-006.

**Fluxo principal:**

1. Validar o pedido pendente, o vínculo do respondente e o próximo valor da escala.
2. Aceitar o valor em disputa e registrar o pedido anterior como respondido por aumento.
3. Criar a contraproposta de Seis, Nove ou Doze com as duplas autora e desafiada trocadas.
4. Manter o turno suspenso até uma resposta ao novo pedido.

**Fluxo alternativo ou exceção:** Em Doze só cabe aceitar ou correr. Rejeitar aumento fora da escala, de outra dupla ou sobre pedido já respondido.

**Pós-condições:** Novo pedido pendente e valor aceito atualizado para o valor da proposta anterior.

**Referências:** RF-012, RN-006, RN-007, RNF-002, RNF-003, RNF-004, fluxos relacionados UC-006, CT-012.
