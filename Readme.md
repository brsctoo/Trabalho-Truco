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

Use **Git**, **PowerShell** e **Python 3.11 ou superior** com SQLite 3.35 ou superior. Execute os comandos na pasta da aplicação.

### Terminal 1 — Banco e API

```powershell
git clone --branch develop https://github.com/brsctoo/Trabalho-Truco-App.git
Set-Location Trabalho-Truco-App
py -3 -m venv .venv
$python = '.\.venv\Scripts\python.exe'
& $python -m pip install -r requirements.txt
& $python database/migrate.py .\truco.sqlite3
$env:TRUCO_DB = Join-Path (Get-Location) 'truco.sqlite3'
& $python -m uvicorn backend.api:app --host 127.0.0.1 --port 8000
```

Deixe a API rodando. O banco é o arquivo `truco.sqlite3` aberto pela própria aplicação. A documentação interativa da API fica em [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

### Terminal 2 — Interface

Abra outro PowerShell na pasta `Trabalho-Truco-App`.

```powershell
& .\.venv\Scripts\python.exe -m http.server 5173 --bind 127.0.0.1 --directory frontend
```

Abra [http://127.0.0.1:5173](http://127.0.0.1:5173). Na tela inicial, escolha **Duelo 1x1** ou **Duplas 2x2**, informe o apelido e crie a sala. Copie o convite e abra em uma aba nova para cada convidado, com apelidos diferentes. Quando todos os lugares estiverem ocupados, volte à aba do anfitrião e clique em **Iniciar partida**. Use Tab e Enter ou Espaço para jogar pelo teclado.

Esses comandos usam endereços locais. Para testar no mesmo computador, use duas abas no 1x1 ou quatro no 2x2.

## Testes

Na raiz da aplicação, com o ambiente virtual criado, rode primeiro as suítes de banco e backend:

```powershell
$python = '.\.venv\Scripts\python.exe'
& $python -m pip install -r requirements-dev.txt
& $python database/test_database.py -v
& $python -m pytest -q -s tests
```

Se a pasta `e2e` ainda não estiver na `develop`, clone a branch `test/fluxos-do-jogo` em outra pasta para rodar a suíte integrada:

```powershell
git clone --branch test/fluxos-do-jogo https://github.com/brsctoo/Trabalho-Truco-App.git Trabalho-Truco-App-E2E
Set-Location Trabalho-Truco-App-E2E
py -3 -m venv .venv
```

Na cópia que contém e2e, rode:

```powershell
$python = '.\.venv\Scripts\python.exe'
& $python -m pip install -r requirements-dev.txt 'playwright>=1.52,<2'
& $python -m playwright install chromium
& $python -m pytest -q e2e
```

Os testes de navegador sobem seus próprios servidores e usam dados descartáveis. A suíte do backend inclui a medição de latência do RNF-002 e a verificação do placar após reiniciar a API.

Os UCs e RFs usam **CT-001 a CT-012** como referências aos cenários planejados dos fluxos de mesmo número. Na aplicação, as verificações ficaram agrupadas nas suítes de banco, backend e navegador.

Guias da aplicação: [banco e migrações](https://github.com/brsctoo/Trabalho-Truco-App/blob/develop/database/README.md), [API e contrato](https://github.com/brsctoo/Trabalho-Truco-App/blob/develop/backend/README.md) e [validação integrada](https://github.com/brsctoo/Trabalho-Truco-App/blob/test/fluxos-do-jogo/e2e/README.md).

## Diagramas

- Casos de uso — [PlantUML](docs/diagramas/casos-de-uso/codigos/diagrama-casos-de-uso.puml) · [PNG](docs/diagramas/casos-de-uso/pngs/diagrama-casos-de-uso.png) · [PDF](docs/diagramas/casos-de-uso/pdfs/diagrama-casos-de-uso.pdf)
- Classes do domínio — [PlantUML](docs/diagramas/classe/geral/codigos/dominio_geral.puml) · [PNG](docs/diagramas/classe/geral/pngs/dominio_geral.png) · [PDF](docs/diagramas/classe/geral/pdfs/dominio_geral.pdf)

| Caso de uso | Classes de projeto | Classes da implementação | Sequência |
|---|---|---|---|
| UC-001 — Criar sala | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc001.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc001.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc001.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc001_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc001_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc001_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/criar_sala.puml) · [PNG](docs/diagramas/sequencias/pngs/criar_sala.png) · [PDF](docs/diagramas/sequencias/pdfs/criar_sala.pdf) |
| UC-002 — Entrar na sala | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc002.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc002.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc002.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc002_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc002_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc002_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/entrar_na_sala.puml) · [PNG](docs/diagramas/sequencias/pngs/entrar_na_sala.png) · [PDF](docs/diagramas/sequencias/pdfs/entrar_na_sala.pdf) |
| UC-003 — Iniciar partida | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc003.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc003.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc003.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc003_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc003_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc003_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/iniciar_partida.puml) · [PNG](docs/diagramas/sequencias/pngs/iniciar_partida.png) · [PDF](docs/diagramas/sequencias/pdfs/iniciar_partida.pdf) |
| UC-004 — Jogar carta | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc004.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc004.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc004.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc004_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc004_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc004_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/jogar_carta.puml) · [PNG](docs/diagramas/sequencias/pngs/jogar_carta.png) · [PDF](docs/diagramas/sequencias/pdfs/jogar_carta.pdf) |
| UC-005 — Pedir truco | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc005.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc005.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc005.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc005_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc005_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc005_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/pedir_truco.puml) · [PNG](docs/diagramas/sequencias/pngs/pedir_truco.png) · [PDF](docs/diagramas/sequencias/pdfs/pedir_truco.pdf) |
| UC-006 — Responder ao pedido de truco | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc006.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc006.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc006.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc006_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc006_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc006_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/responder_ao_pedido.puml) · [PNG](docs/diagramas/sequencias/pngs/responder_ao_pedido.png) · [PDF](docs/diagramas/sequencias/pdfs/responder_ao_pedido.pdf) |
| UC-007 — Consultar mesa e placar | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc007.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc007.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc007.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc007_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc007_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc007_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/consultar_mesa.puml) · [PNG](docs/diagramas/sequencias/pngs/consultar_mesa.png) · [PDF](docs/diagramas/sequencias/pdfs/consultar_mesa.pdf) |
| UC-008 — Consultar resultado final | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc008.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc008.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc008.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc008_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc008_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc008_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/consultar_resultado.puml) · [PNG](docs/diagramas/sequencias/pngs/consultar_resultado.png) · [PDF](docs/diagramas/sequencias/pdfs/consultar_resultado.pdf) |
| UC-009 — Distribuir cartas | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc009.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc009.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc009.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc009_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc009_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc009_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/distribuir_cartas.puml) · [PNG](docs/diagramas/sequencias/pngs/distribuir_cartas.png) · [PDF](docs/diagramas/sequencias/pdfs/distribuir_cartas.pdf) |
| UC-010 — Resolver rodada e mão | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc010.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc010.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc010.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc010_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc010_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc010_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/resolver_rodada_e_mao.puml) · [PNG](docs/diagramas/sequencias/pngs/resolver_rodada_e_mao.png) · [PDF](docs/diagramas/sequencias/pdfs/resolver_rodada_e_mao.pdf) |
| UC-011 — Atualizar placar e verificar fim da partida | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc011.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc011.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc011.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc011_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc011_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc011_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/atualizar_placar.puml) · [PNG](docs/diagramas/sequencias/pngs/atualizar_placar.png) · [PDF](docs/diagramas/sequencias/pdfs/atualizar_placar.pdf) |
| UC-012 — Aumentar o valor da mão | [PlantUML](docs/diagramas/classe/projeto/codigos/classe_uc012.puml) · [PNG](docs/diagramas/classe/projeto/pngs/classe_uc012.png) · [PDF](docs/diagramas/classe/projeto/pdfs/classe_uc012.pdf) | [PlantUML](docs/diagramas/classe/implementacao/codigos/classe_uc012_implementado.puml) · [PNG](docs/diagramas/classe/implementacao/pngs/classe_uc012_implementado.png) · [PDF](docs/diagramas/classe/implementacao/pdfs/classe_uc012_implementado.pdf) | [PlantUML](docs/diagramas/sequencias/codigos/aumentar_valor_da_mao.puml) · [PNG](docs/diagramas/sequencias/pngs/aumentar_valor_da_mao.png) · [PDF](docs/diagramas/sequencias/pdfs/aumentar_valor_da_mao.pdf) |

Os diagramas de implementação usam os módulos Python e os modelos JSON selecionados por fluxo. A referência é o backend de `origin/develop`, conferido contra a cópia local em `6a743d4`. O UC-012 ocorre em `Servico._responder` quando a resposta é `aumentar`. A aplicação também permite iniciar um novo aumento pela operação `pedir` após um aceite, nas condições da tabela de projeto e aplicação.

Os diagramas de sequência modelam os 12 casos de uso do projeto. Os UC-009 a UC-011 são acionados pelo sistema. O UC-012 detalha a contraproposta do UC-006.
