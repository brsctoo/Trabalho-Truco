# Requisitos não funcionais — Truco Paulista

Os critérios abaixo definem como verificar o sistema. Consulte os [comandos de teste](../../Readme.md#testes) para reproduzir as verificações disponíveis.

## RNF-001 — Privacidade da mão

**Categoria:** Privacidade.

**Descrição:** A resposta da API para um jogador contém sua mão e os dados públicos, sem as cartas ainda não jogadas dos demais.

**Verificação:** Em testes com quatro jogadores, inspecionar as quatro respostas e confirmar que cada uma contém apenas a mão do solicitante.

**Referências:** UC-003, UC-004, UC-007, UC-009.

---

## RNF-002 — Resposta das ações

**Categoria:** Desempenho.

**Descrição:** A API deve processar jogadas e respostas a pedidos em até 500 ms no percentil 95 no ambiente local de teste.

**Verificação:** Medir 100 ações válidas em fluxo com quatro clientes e registrar ambiente e p95.

**Referências:** UC-004, UC-006, UC-012.

---

## RNF-003 — Consistência das ações

**Categoria:** Consistência.

**Descrição:** Ações repetidas ou concorrentes devem produzir uma única mudança válida de estado.

**Verificação:** Enviar duas jogadas para o mesmo turno e duas respostas ao mesmo pedido. Verificar que somente uma ação de cada par altera o estado.

**Referências:** UC-004, UC-006, UC-009, UC-010, UC-011, UC-012.

---

## RNF-004 — Clareza da mesa

**Categoria:** Usabilidade.

**Descrição:** A mesa deve mostrar de quem é a vez, o valor da mão, o pedido pendente e o placar.

**Verificação:** Durante a partida, conferir turno, valor da mão, pedido e placar nas etapas em que aparecem.

**Referências:** UC-004, UC-005, UC-006, UC-007, UC-012.

---

## RNF-005 — Uso em telas diferentes

**Categoria:** Acessibilidade e layout.

**Descrição:** A mesa deve funcionar com teclado e em larguras de 360 px e 1280 px.

**Verificação:** Concluir o fluxo de jogar e responder ao truco por teclado nas duas larguras, sem rolagem horizontal da página.

**Referências:** UC-004, UC-006.

---

## RNF-006 — Persistência do resultado

**Categoria:** Persistência.

**Descrição:** Uma partida encerrada deve manter o resultado após reiniciar a API.

**Verificação:** Encerrar uma partida, reiniciar a API e consultar novamente o mesmo placar e a mesma vencedora.

**Referências:** UC-008, UC-011.
