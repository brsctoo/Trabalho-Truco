# Requisitos funcionais — Truco Paulista

Estes requisitos registram o escopo planejado. O [README](../../Readme.md#projeto-e-aplicação) reúne as diferenças encontradas na aplicação.

## RF-001 — Criar sala

**Descrição:** Sistema cria uma sala com código e coloca o anfitrião no primeiro assento. Sistema mostra o código e as vagas.

**Ator:** Anfitrião.

**Pré-condições:** O usuário informa um apelido válido.

**Entrada:** Apelido do anfitrião.

**Saída:** Código, vagas e acesso do anfitrião.

**Critérios de aceite:**

- Sala em espera com um participante.
- Apelido inválido: informar o erro e manter o formulário.

**Referências:** UC-001, RN-001, CT-001.

---

## RF-002 — Entrar na sala

**Descrição:** Sistema busca uma sala em espera e verifica vagas e apelido. Sistema ocupa a próxima vaga e mostra os participantes.

**Ator:** Jogador.

**Pré-condições:** O jogador possui o código da sala e um apelido.

**Entrada:** Código da sala e apelido.

**Saída:** Assento, acesso e participantes.

**Critérios de aceite:**

- Jogador associado a um assento.
- Sala inexistente, cheia ou já iniciada, ou apelido repetido: informar o motivo.

**Referências:** UC-002, RN-001, CT-002.

---

## RF-003 — Iniciar partida

**Descrição:** Sistema valida a ocupação, forma duplas pelos assentos alternados, zera o placar e aciona o RF-009 para abrir a primeira mão.

**Ator:** Anfitrião.

**Pré-condições:** A sala está em espera e tem quatro jogadores.

**Entrada:** Sala e acesso do anfitrião.

**Saída:** Partida iniciada, vira, turno e mão própria.

**Critérios de aceite:**

- Partida ativa com primeira mão pronta.
- Sala incompleta ou solicitante sem permissão: a sala continua em espera.

**Referências:** UC-003, RN-001, RN-002, RNF-001, UC-009, CT-003.

---

## RF-004 — Jogar carta

**Descrição:** Sistema valida o turno e a carta, registra a jogada e atualiza a mesa. Sistema passa a vez ou aciona o RF-010 se os quatro já jogaram.

**Ator:** Jogador.

**Pré-condições:** A partida está ativa, é a vez do jogador e o jogo espera uma carta.

**Entrada:** Partida, carta e identidade do jogador.

**Saída:** Jogada registrada e visão atualizada da mesa.

**Critérios de aceite:**

- Jogada registrada e mesa atualizada.
- Carta fora da mão, jogada fora do turno ou pedido pendente: rejeitar sem mudar o estado.

**Referências:** UC-004, RN-003, RN-004, RN-005, RN-008, RNF-001, RNF-002, RNF-003, RNF-004, RNF-005, UC-010, CT-004.

---

## RF-005 — Pedir truco

**Descrição:** No turno do jogador, o sistema registra o pedido inicial de Truco (3) e a dupla que deve responder. O valor aceito permanece em 1 e as jogadas ficam suspensas.

**Ator:** Jogador.

**Pré-condições:** É a vez do jogador, a mão vale 1 e não há pedido pendente.

**Entrada:** Partida e identidade de quem pede.

**Saída:** Pedido de 3 pendente e dupla desafiada.

**Critérios de aceite:**

- Partida aguarda resposta da dupla adversária.
- Pedido fora do turno, após um Truco aceito ou com pedido pendente: rejeitar sem alterar a mão.

**Referências:** UC-005, RN-006, RNF-004, UC-006, CT-005.

---

## RF-006 — Responder ao pedido de truco

**Descrição:** Sistema valida a primeira resposta da dupla desafiada. Aceitar aplica o valor proposto e libera o turno. Correr encerra a mão e aciona o RF-011. Aumentar aciona o RF-012; em Doze, só é possível aceitar ou correr.

**Ator:** Jogador da dupla desafiada.

**Pré-condições:** Há um pedido pendente dirigido à sua dupla.

**Entrada:** Partida, pedido, resposta e identidade do jogador.

**Saída:** Mesa após a resposta.

**Critérios de aceite:**

- Pedido resolvido ou novo aumento pendente.
- Resposta de outra dupla, pedido encerrado ou aumento acima do limite: rejeitar a ação.

**Referências:** UC-006, RN-006, RN-007, RN-008, RNF-002, RNF-003, RNF-004, RNF-005, UC-011, UC-012, CT-006.

---

## RF-007 — Consultar mesa e placar

**Descrição:** Sistema verifica o vínculo e monta a visão do jogador. Tela mostra a mesa, o turno, o valor da mão e o placar.

**Ator:** Jogador.

**Pré-condições:** Jogador está vinculado à partida.

**Entrada:** Partida e identidade do jogador.

**Saída:** Mão própria e dados públicos da mesa.

**Critérios de aceite:**

- Visão atual exibida.
- Jogador sem vínculo: negar acesso à mesa.

**Referências:** UC-007, RN-003, RNF-001, RNF-004, CT-007.

---

## RF-008 — Consultar resultado final

**Descrição:** Sistema consulta o resultado registrado. Tela mostra as duplas, o placar e a vencedora.

**Ator:** Jogador.

**Pré-condições:** O jogador pertence à partida encerrada.

**Entrada:** Partida e identidade do jogador.

**Saída:** Duplas, placar e vencedora.

**Critérios de aceite:**

- Resultado apresentado.
- Partida em andamento ou sem vínculo: informar indisponibilidade.

**Referências:** UC-008, RN-008, RNF-006, UC-011, CT-008.

---

## RF-009 — Distribuir cartas

**Descrição:** Preparar a primeira mão ou a seguinte segundo a RN-002.

**Acionamento:** Fluxo interno acionado automaticamente pelo sistema.

**Pré-condições:** Há quatro assentos e a partida acaba de iniciar ou continua após o encerramento de uma mão.

**Critérios de aceite:**

- Embaralhar as 40 cartas e separar três cartas distintas para cada assento.
- Revelar uma carta restante como vira e iniciar a mão com valor aceito 1.
- Sortear quem abre a primeira mão. Da segunda em diante, usar o assento seguinte ao de abertura da mão anterior.
- Abrir a primeira rodada e registrar seu turno inicial. Somente o titular do assento recebe a visão das próprias cartas.
- Se a partida estiver encerrada, nenhuma mão é criada.

**Referências:** UC-009, RN-002, RNF-001, RNF-003, UC-003, UC-011, CT-009.

---

## RF-010 — Resolver rodada e mão

**Descrição:** Apurar a rodada completa e decidir se a mão terminou, de acordo com RN-003, RN-004 e RN-005.

**Acionamento:** Fluxo interno acionado automaticamente pelo sistema.

**Pré-condições:** A rodada recebeu uma jogada válida de cada assento no UC-004.

**Critérios de aceite:**

- Comparar as quatro cartas considerando a vira, as manilhas e a ordem de força.
- Registrar a dupla vencedora da rodada ou o empate entre duplas no maior valor.
- Aplicar as regras de desempate da mão. Se a mão continuar, abrir a rodada seguinte com quem jogou a carta vencedora ou, em empate, com quem abriu a rodada anterior.
- Se a mão terminar, registrar sua vencedora ou o empate e acionar o UC-011.
- Uma rodada incompleta fica aberta. A tentativa de reaplicar uma resolução concluída não altera o estado.

**Referências:** UC-010, RN-003, RN-004, RN-005, RNF-003, UC-004, UC-011, CT-010.

---

## RF-011 — Atualizar placar e verificar fim da partida

**Descrição:** Contabilizar a mão uma única vez e verificar se a vencedora atingiu a meta (RN-007 e RN-008).

**Acionamento:** Fluxo interno acionado automaticamente pelo sistema.

**Pré-condições:** A mão terminou por resolução no UC-010 ou por corrida no UC-006.

**Critérios de aceite:**

- Se houver uma dupla vencedora, somar a ela o valor aceito. Na corrida, a vencedora é a dupla autora do pedido pendente. Em empate da mão, manter os pontos.
- Se a dupla alcançar ou ultrapassar 12 pontos, persistir o placar final e a vencedora para o UC-008 e bloquear novas ações de jogo.
- Se a partida continuar, acionar o UC-009.
- Se a mão já estiver encerrada, não contabilizar novamente.

**Referências:** UC-011, RN-008, RN-007, RNF-003, RNF-006, UC-006, UC-008, UC-009, UC-010, CT-011.

---

## RF-012 — Aumentar o valor da mão

**Descrição:** Registrar uma contraproposta de Seis, Nove ou Doze (RN-006 e RN-007).

**Acionamento:** Jogador da dupla desafiada, por meio do UC-006.

**Pré-condições:** Há um pedido pendente em 3, 6 ou 9, e o jogador da dupla desafiada escolhe aumentar no UC-006.

**Critérios de aceite:**

- Validar o pedido pendente, o vínculo do respondente e o próximo valor da escala.
- Aceitar o valor em disputa e registrar o pedido anterior como respondido por aumento.
- Criar a contraproposta de Seis, Nove ou Doze com as duplas autora e desafiada trocadas.
- Manter o turno suspenso até uma resposta ao novo pedido.
- Em Doze só cabe aceitar ou correr. Rejeitar aumento fora da escala, de outra dupla ou sobre pedido já respondido.

**Referências:** UC-012, RN-006, RN-007, RNF-002, RNF-003, RNF-004, UC-006, CT-012.
