# Truco Paulista

Mesa privada de Truco Paulista para jogar pelo navegador. O anfitrião cria uma sala, compartilha o convite e inicia quando todos os lugares estão ocupados. Na versão atual, dá para jogar em duelo 1x1 ou em duplas 2x2.

A especificação está no [Trabalho-Truco](https://github.com/brsctoo/Trabalho-Truco). O código do jogo está no [Trabalho-Truco-App](https://github.com/brsctoo/Trabalho-Truco-App).

## Como funciona uma partida

Cada jogador começa a mão com três cartas. A vira define a manilha, e o jogador da vez baixa uma carta. Quando todos jogam, a mesa resolve a rodada. A vencedora da mão ganha os pontos que estavam aceitos. A primeira dupla ou jogador que chegar a **12 ou mais** vence a partida.

A mão começa valendo um ponto. A sequência de pedidos é **Truco (3) → Seis → Nove → Doze**. Enquanto houver um pedido pendente, as jogadas ficam suspensas. Se alguém pede Seis e o outro lado corre, quem pediu recebe **3 pontos**, o valor já aceito.

## Documentação

| Documento | Conteúdo |
|---|---|
| [Usuários e objetivos](docs/mapas/usuarios-e-objetivos.md) | Papéis do anfitrião, dos jogadores e do sistema. |
| [Mapa de dados](docs/mapas/dados.md) | Entidades da mesa e informações visíveis a cada jogador. |
| [Mapa de fluxos](docs/mapas/fluxos.md) | Da criação da sala ao resultado. |
| [Casos de uso](docs/casos-de-uso/casos-de-uso.md) | Atores, condições, fluxos e exceções dos 12 UCs. |
| [Requisitos funcionais](docs/requisitos-funcionais/requisitos-funcionais.md) | Entradas, saídas e critérios de aceite. |
| [Regras de negócio](docs/regras-de-negocio/regras-de-negocio.md) | Turno, força das cartas, empates, pedidos e pontos. |
| [Requisitos não funcionais](docs/requisitos-nao-funcionais/requisitos-nao-funcionais.md) | Privacidade, desempenho, consistência, uso da mesa e persistência. |
| [Testes](#testes) | Como verificar o banco, o backend e a interface. |

## Projeto e aplicação

Os mapas, os requisitos e os diagramas registram o projeto original da mesa **2x2**. Os diagramas de sequência usam **Tela**, **Controller**, **Service** e **Repository** para mostrar responsabilidades. Na aplicação, o frontend web chama as rotas da API, o serviço coordena as jogadas e o motor resolve as regras. O repositório acessa o SQLite.

| Ponto | Projeto documentado | Aplicação conferida |
|---|---|---|
| Formação da mesa (RN-001, UC-003) | Quatro jogadores, nos pares 1/3 e 2/4. | 2x2 e duelo 1x1. A sala precisa preencher a capacidade escolhida, e a rodada fecha quando todos os assentos daquela sala jogam. |
| Aumentos (RN-006, RN-007, UC-005, UC-006, UC-012) | Aumento como contraproposta a um pedido pendente. Aceitar encerra a negociação daquela mão. | Depois de aceitar, o lado que aceitou pode propor o próximo aumento na sua vez, inclusive em uma rodada posterior da mesma mão. |
| Mão na escura (RN-003, RN-008, UC-004, UC-007) | Os jogadores veem as próprias cartas antes de jogá-las. | Em 11 a 11, a mão vale um ponto, com vira visível, cartas fechadas até a jogada e pedidos bloqueados. Se empatar, a próxima mão segue na escura. |

## Como rodar

Siga o [guia de execução do Trabalho-Truco-App](https://github.com/brsctoo/Trabalho-Truco-App/blob/main/README.md#como-rodar). Ele mostra como preparar o SQLite, iniciar a API e abrir a interface do jogo.

## Testes

A branch `main` do aplicativo inclui as suítes de banco, backend e navegador. Use o mesmo clone da aplicação para seguir os guias de [banco e migrações](https://github.com/brsctoo/Trabalho-Truco-App/blob/main/database/README.md), [API e testes do backend](https://github.com/brsctoo/Trabalho-Truco-App/blob/main/backend/README.md) e [testes de navegador](https://github.com/brsctoo/Trabalho-Truco-App/blob/main/e2e/README.md).

Os UCs e RFs usam **CT-001 a CT-012** como referências aos cenários planejados dos fluxos de mesmo número.

## Diagramas

- Casos de uso — [PlantUML](docs/diagramas/casos-de-uso/codigos/diagrama-casos-de-uso.puml) · [PNG](docs/diagramas/casos-de-uso/pngs/diagrama-casos-de-uso.png) · [PDF](docs/diagramas/casos-de-uso/pdfs/diagrama-casos-de-uso.pdf)
- Classes do domínio — [PlantUML](docs/diagramas/classe/geral/codigos/dominio_geral.puml) · [PNG](docs/diagramas/classe/geral/pngs/dominio_geral.png) · [PDF](docs/diagramas/classe/geral/pdfs/dominio_geral.pdf)

| Caso de uso | Classes de projeto | Sequência |
|---|---|---|
| UC-001 — Criar sala | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc001.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc001.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc001.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/criar_sala.puml) · [PNG](docs/diagramas/sequencias/pngs/criar_sala.png) · [PDF](docs/diagramas/sequencias/pdfs/criar_sala.pdf) |
| UC-002 — Entrar na sala | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc002.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc002.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc002.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/entrar_na_sala.puml) · [PNG](docs/diagramas/sequencias/pngs/entrar_na_sala.png) · [PDF](docs/diagramas/sequencias/pdfs/entrar_na_sala.pdf) |
| UC-003 — Iniciar partida | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc003.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc003.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc003.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/iniciar_partida.puml) · [PNG](docs/diagramas/sequencias/pngs/iniciar_partida.png) · [PDF](docs/diagramas/sequencias/pdfs/iniciar_partida.pdf) |
| UC-004 — Jogar carta | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc004.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc004.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc004.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/jogar_carta.puml) · [PNG](docs/diagramas/sequencias/pngs/jogar_carta.png) · [PDF](docs/diagramas/sequencias/pdfs/jogar_carta.pdf) |
| UC-005 — Pedir truco | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc005.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc005.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc005.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/pedir_truco.puml) · [PNG](docs/diagramas/sequencias/pngs/pedir_truco.png) · [PDF](docs/diagramas/sequencias/pdfs/pedir_truco.pdf) |
| UC-006 — Responder ao pedido de truco | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc006.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc006.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc006.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/responder_ao_pedido.puml) · [PNG](docs/diagramas/sequencias/pngs/responder_ao_pedido.png) · [PDF](docs/diagramas/sequencias/pdfs/responder_ao_pedido.pdf) |
| UC-007 — Consultar mesa e placar | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc007.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc007.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc007.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/consultar_mesa.puml) · [PNG](docs/diagramas/sequencias/pngs/consultar_mesa.png) · [PDF](docs/diagramas/sequencias/pdfs/consultar_mesa.pdf) |
| UC-008 — Consultar resultado final | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc008.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc008.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc008.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/consultar_resultado.puml) · [PNG](docs/diagramas/sequencias/pngs/consultar_resultado.png) · [PDF](docs/diagramas/sequencias/pdfs/consultar_resultado.pdf) |
| UC-009 — Distribuir cartas | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc009.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc009.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc009.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/distribuir_cartas.puml) · [PNG](docs/diagramas/sequencias/pngs/distribuir_cartas.png) · [PDF](docs/diagramas/sequencias/pdfs/distribuir_cartas.pdf) |
| UC-010 — Resolver rodada e mão | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc010.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc010.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc010.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/resolver_rodada_e_mao.puml) · [PNG](docs/diagramas/sequencias/pngs/resolver_rodada_e_mao.png) · [PDF](docs/diagramas/sequencias/pdfs/resolver_rodada_e_mao.pdf) |
| UC-011 — Atualizar placar e verificar fim da partida | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc011.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc011.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc011.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/atualizar_placar.puml) · [PNG](docs/diagramas/sequencias/pngs/atualizar_placar.png) · [PDF](docs/diagramas/sequencias/pdfs/atualizar_placar.pdf) |
| UC-012 — Aumentar o valor da mão | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc012.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc012.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc012.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/aumentar_valor_da_mao.puml) · [PNG](docs/diagramas/sequencias/pngs/aumentar_valor_da_mao.png) · [PDF](docs/diagramas/sequencias/pdfs/aumentar_valor_da_mao.pdf) |

Os diagramas de sequência modelam os 12 casos de uso do projeto. Os UC-009 a UC-011 são acionados pelo sistema. O UC-012 detalha a contraproposta do UC-006.

## Participantes
**Bruno Rafael Comin Scheffel** - ra145098\
**José Luís Peres de Sousa** - ra145095
