# Requisitos não funcionais — Truco Paulista

## RNF-001 — Privacidade da mão

**Descrição:** A resposta da API para um jogador contém sua mão e os dados públicos, sem as cartas ainda não jogadas dos demais.

**Verificação:** Em testes com quatro jogadores, inspecionar as quatro respostas e confirmar que cada uma contém apenas a mão do solicitante.

**Status:** Planejado.

**Referências:** UC-003, UC-004, UC-007, UC-009. Verificação no [plano de testes](../testes/plano-de-testes.md#cenários-não-funcionais).

---

## RNF-002 — Resposta das ações

**Descrição:** A API deve processar jogadas e respostas a pedidos em até 500 ms no percentil 95 no ambiente local de teste.

**Verificação:** Medir 100 ações válidas em fluxo com quatro clientes e registrar ambiente e p95.

**Status:** Planejado.

**Referências:** UC-004, UC-006, UC-012. Verificação no [plano de testes](../testes/plano-de-testes.md#cenários-não-funcionais).

---

## RNF-003 — Consistência das ações

**Descrição:** Ações repetidas ou concorrentes devem produzir uma única mudança válida de estado.

**Verificação:** Enviar duas jogadas para o mesmo turno e duas respostas ao mesmo pedido. Verificar que somente uma ação de cada par altera o estado.

**Status:** Planejado.

**Referências:** UC-004, UC-006, UC-009, UC-010, UC-011, UC-012. Verificação no [plano de testes](../testes/plano-de-testes.md#cenários-não-funcionais).

---

## RNF-004 — Clareza da mesa

**Descrição:** A mesa deve mostrar de quem é a vez, o valor da mão, o pedido pendente e o placar.

**Verificação:** Verificar, durante uma partida de teste, se os quatro indicadores aparecem nas etapas correspondentes.

**Status:** Planejado.

**Referências:** UC-004, UC-005, UC-006, UC-007, UC-012. Verificação no [plano de testes](../testes/plano-de-testes.md#cenários-não-funcionais).

---

## RNF-005 — Uso em telas diferentes

**Descrição:** A mesa deve funcionar com teclado e em larguras de 360 px e 1280 px.

**Verificação:** Concluir o fluxo de jogar e responder ao truco por teclado nas duas larguras, sem rolagem horizontal da página.

**Status:** Planejado.

**Referências:** UC-004, UC-006. Verificação no [plano de testes](../testes/plano-de-testes.md#cenários-não-funcionais).

---

## RNF-006 — Persistência do resultado

**Descrição:** Uma partida encerrada deve manter o resultado após reiniciar a API.

**Verificação:** Encerrar uma partida, reiniciar a API e consultar novamente o mesmo placar e a mesma vencedora.

**Status:** Planejado.

**Referências:** UC-008, UC-011. Verificação no [plano de testes](../testes/plano-de-testes.md#cenários-não-funcionais).
