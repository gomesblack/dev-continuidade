# CHECKPOINT DE RETOMADA — CORVO GUARDIÃO E COR-MAIL-01

**Data da consolidação:** 22/11/2026  
**Versão deste registro:** revisão de escopo 2 — substitui o texto anteriormente amplo deste mesmo arquivo, preservado no histórico Git.  
**Escopo exclusivo:** estado do Corvo Guardião (PILOTO-03C, Discord, Gateway/MCP, GitHub) e COR-MAIL-01.  
**Situação global:** **NÃO HOMOLOGADO**. Não houve, nesta revisão, alteração no Ubuntu, Estúdio, plugins, tokens, GitHub Apps, bancos de produção ou permissões.

> **PONTO DE ENTRADA DO PRÓXIMO CHAT:** leia este checkpoint para conhecer início, resultados já auditados e parada das duas frentes. **Não repita auditorias, buscas, testes sintéticos ou reinstalações somente para reconstruir contexto.** Consulte o registro técnico original em caso de discrepância, mudança posterior de versão/código ou evidência ainda não existente. Evidências de 22/11/2026 são históricas e delimitadas; não garantem que processos continuem ativos.

## 1. Regras de evidência e continuidade

- **CONFIRMADO POR SAÍDA/CAPTURA APRESENTADA:** comportamento observado pelo responsável no Discord, terminal e/ou consulta SQLite, com escopo e data especificados abaixo. Não é execução independente no computador pelo assistente.
- **CONFIRMADO POR RELEITURA NO GITHUB:** existência e conteúdo do registro técnico e contrato no repositório privado de continuidade. Commit de documento não demonstra funcionamento da aplicação.
- **RELATADO EM REGISTROS ANTERIORES:** existência/instalação/testes anteriores documentados, sem que todos os logs tenham sido reproduzidos neste chat.
- **PROPOSTO/PENDENTE:** requisitos, arquitetura ou código não operado e observado no cenário real relevante.
- Auditoria documental completa **não autoriza dispensar validação da funcionalidade ainda não testada**. Nova verificação somente se a implementação mudar, houver inconsistência ou for necessário um critério de aceite ainda sem prova.
- A identidade textual “Alan”, seleção de persona/plugin ou repositório permitido por uma instalação compartilhada **não demonstram vínculo de identidade criptograficamente autenticada**.
- **Limite:** registros do DEVS são documentação, não repositório de mensagens privadas, tokens, corpus de especialistas ou código produtivo do Estúdio. Proibido acesso ao Google Drive. Um comando Ubuntu por rodada, com finalidade e riscos, resultado colado via Ctrl+V; não solicitar segredos.

---

## 2. CORVO GUARDIÃO — início, percurso auditado e ponto exato de parada

### 2.1. Início: falha de isolamento PILOTO-03C

**Problema originário, 21/11:** uma conversa independente, sem persona selecionada, leu material de teste do repositório privado de Alan por um conector GitHub compartilhado. O requisito era impedir consulta cruzada indevida, não apenas exigir uma aprovação visual.

**Medida aplicada e verificada em 22/11:** o responsável restringiu a instalação GitHub `184241271` para listar somente `gomesblack/dev-continuidade`. Leitura de `INDICE.md` por essa instalação foi permitida; tentativa de ler `gomesblack/alan-estudio-isolado/testes/ALAN-FIXTURE-READ-01.md` retornou **HTTP 404 / NOT_FOUND**, não 403. **Conclusão delimitada:** escopo desse conector restringido; não valida ACL por especialista nem outras credenciais/rotas. NÃO ampliar essa instalação por suposição.

**Registro originário:** [PILOTO-03C de isolamento](../../testes/PILOTO-03C-ALAN-ISOLAMENTO-INDEPENDENTE-2026-11-21.md); [registro detalhado do Corvo](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md).

### 2.2. Bot real Discord: decisões para solicitação FICTÍCIA

- O responsável criou a aplicação Discord **Corvo Guardião**, ID `1573911237044207646` (não confundir com o nome do Estúdio). O script local de referência foi `$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs` e sua operação demonstrou autenticação Discord, DM real, comando `/corvo_teste`, botões **Aprovar/Negar** e retorno.
- Testes documentados de decisões **fictícias**, NÃO de recursos GitHub: aprovação, negação, expiração após aproximadamente cinco minutos, encerramento Ctrl+C, reinício e consultas SQLite em modo de leitura. Dados em `$HOME/.local/share/corvo-guardiao/aprovacoes.sqlite`; saída de auditoria final registrada: **APROVADOS 2, NEGADOS 1, PENDENTES EXPIRADOS 1, PENDENTES VÁLIDOS 0**. Também houve `quick_check=ok` e preservação dos estados após encerramento/reinício, conforme capturas/saídas anteriores.
- Duas abas exibiram atualização de uma aprovação; **não foi observado envio de duas decisões concorrentes ao mesmo pedido**, logo não declarar prova de corrida/duplo consumo real.
- Script original registrado com SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`, conforme preparação/inspeção histórica; não usar esse hash para alegar estado atual sem nova alteração.
- Discord é **canal de decisão humana**, não substitui autenticação do executor, autorização de recurso nem barreira no endpoint GitHub.

### 2.3. Gateway Core e piloto Discord conectado

- O responsável enviou saída do Ubuntu para o módulo `$HOME/.local/share/corvo-guardiao/corvo-gateway-core.mjs`: `GATEWAY CORE: INSTALADO`, `HASH: OK`, `PERMISSAO: 600`, `SINTAXE: OK`, `AUTOTESTE OFFLINE: OK`, `BOT ORIGINAL: INTACTO`, `MCP/GITHUB: AINDA NAO INTEGRADOS`. SHA-256 histórico do módulo `80a7af5c88c9f3bf0f4d7d2940196f4776b8acfe3a7ffc1d0eb0f02ea4cf1263`. Teste offline prova somente propriedades sintéticas do módulo.
- A etapa posterior instalou a entrada/adapter Discord do piloto no Ubuntu, com Node v24.21.0, sem substituir o bot original, segundo o checkpoint mais recente do PILOTO-03C. O SQLite do Gateway `gateway-piloto.sqlite` é **separado** do banco legado `aprovacoes.sqlite`.
- Com Discord efetivamente conectado, solicitações de leitura **fictícias** para `pilot/fixture/fixture.txt` tiveram ID correlacionado com DM e SQLite:
  - `ba8a3760-312b-4610-8730-baee48de8cbf` → **APPROVED**, auditoria `REQUESTED → APPROVED`.
  - `2888309c-bbae-446a-846f-0cd36dca4f19` → **DENIED**, auditoria `REQUESTED → DENIED`.
- A saída auditada nessa etapa registrou `INTEGRIDADE: OK` e `PERSISTÊNCIA DO PILOTO: OK`; o processo foi encerrado. **Isso é validação da ponte de decisão Discord ↔ Gateway para recurso sintético**, não leitura/escrita no GitHub.

### 2.4. Avanço da interface MCP mostrado NESTE CHAT

A captura fornecida pelo responsável mostrou sessão JSON-RPC/MCP do servidor local `corvo-piloto`:
- `initialize` respondeu com `protocolVersion: 2025-11-25`, `serverInfo.name: corvo-piloto`. Chamada `tools/call` de `solicitar_fixture` retornou `request_id=4c4e2ecd-2457-443d-9878-3e3158fdfe36` e **PENDING** para operação declarada `read_file`, repositório fictício `pilot/fixture`, caminho `fixture.txt`.
- Chamada subsequente `tools/call` de `consultar_pedido`, para o **mesmo ID**, retornou **APPROVED**. A captura demonstra que o cliente MCP conseguiu consultar esse estado, **não demonstra execução da leitura GitHub nem o evento Discord correspondente nessa mesma captura**.
- Entre as respostas apareceram repetidamente `error.code=-32700`, `message="Parse error"`. Não ignorar esse defeito observado na apresentação histórica.

**Correção localizada executada no Ubuntu e confirmada por saída do responsável:**
- Arquivo `$HOME/.local/share/corvo-guardiao/corvo-mcp-stdio.mjs`.
- Patch de tratamento de linha vazia na entrada `input.on('line', ...)`: `if (line.trim() === '') return;` antes de interpretar JSON.
- O comando fornecido condicionava a substituição a padrão original único, criava backup no mesmo diretório, validava sintaxe `node --check` e preservava o modo. Saída apresentada: `CORRECAO MCP: APLICADA`; `SINTAXE: OK`; `BACKUP: corvo-mcp-stdio.mjs.bak.o2yl2v53`; `ORIGINAL DO ESTUDIO: NAO ALTERADO`. Colagem do terminal mostrou anomalia visual de heredoc, mas a saída de sucesso apareceu.
- **Último resultado comprovado nesta frente:** patch aplicado e sintaxe OK **segundo terminal**, ainda sem execução pós-patch documentada de sessão MCP completa. Não repetir instalação nem solicitar novo piloto sintético somente para reconstruir contexto.
- Um pedido histórico adicional `a8f07b3b-c79b-4831-8812-cafc20784fd0` foi referido como `PENDING` em contexto anterior, **sem consulta de desfecho nesta conversa**. Não tratá-lo como autorização válida, nem misturar com `4c4e2ecd...`.

### 2.5. O que está validado e o que falta

**VALIDADO NO ESCOPO DOS TESTES REGISTRADOS:** bot conectado e mensagens Discord, aprovar/negar/expirar em fixture, persistência e integridade dos bancos de piloto relatadas nas saídas, módulo Core instalado com autoteste offline, cliente MCP demonstrando pedido/consulta de fixture, e patch local com `node --check`; conector GitHub compartilhado restrito por repositório.

**NÃO VALIDADO:** identidade OAuth de executor real vinculada ao plugin/cliente e sessão; regra de leitura recorrente pré-autorizada da própria área; fronteira do Corvo obrigatória para todas as rotas GitHub; credenciais GitHub exclusivas do executor protegido; solicitação → decisão Discord → execução GitHub real no mesmo ID; revogação; erro de caminho/escopo por outra persona em execução real; concorrência real; disponibilidade de servidor/túnel; resultado do MCP **após** o patch.

**PONTO DE PARADA CORVO:** `corvo-mcp-stdio.mjs` recebeu correção para ignorar linhas vazias e passou na sintaxe conforme retorno do terminal. Há fluxo de decisão fictícia e persistência já registrados. **Próxima intervenção técnica, SOMENTE após decisão do responsável:** verificar o contrato e a fronteira segura de identidade/GitHub e a versão efetiva do adaptador que será modificada, priorizando uma única inspeção direcionada em vez de repetir testes antigos. **NÃO declarar Corvo homologado.**

---

## 3. COR-MAIL-01 — início, percurso auditado e ponto exato de parada

### 3.1. Início e finalidade original

Foi concebido para comunicação interna entre **identidades de executores/especialistas distintas**, com Entrada/Enviados/Arquivados, mensagens e threads, assinatura/autenticação Ed25519, ACL, revogação, SQLite durável, auditoria e respostas recuperáveis sem transporte manual pelo operador. O código histórico reside no Estúdio existente `/home/gomes/Documentos/Estudio/app/driver`. Não se cria aplicação paralela por inferência.

**Fonte canônica já auditada documentalmente:** [COR-MAIL-01/ESTADO.md](../COR-MAIL-01/ESTADO.md), que preserva trechos e avaliações; ler esse registro sem pedir novamente logs já fornecidos.

### 3.2. Código e verificações já documentadas

- `src/app.mjs`: no código apresentado, `createApp({..., mailRuntime=null})` somente integra correio quando `mailRuntime?.enabled === true`, chamando `requireProductionMailAuthority()` **antes** de abrir o banco; `createDurableMailService({db,trustedHost:mailHost,requireEffectFence:true})` ao habilitar. A inicialização direta com `STUDIO_MAIL_ENABLED=1` esbarra na guarda; sem configuração mantém correio desligado.
- `src/mail-production-authority.mjs` tinha o bloqueio explícito `throw new Error('MAIL_VERIFIED_AUTHORITY_REQUIRED')`. **Não remover essa trava** para simular ativação.
- `src/mail-trusted-host.mjs` recebe `db` no construtor e realiza verificações de identidade/política; não há prova de que toda instância de produção compartilhe o mesmo estado transacional.
- `src/mail-durable.mjs` tem default `requireEffectFence=false` segundo busca apresentada; no caminho `app.mjs` o parâmetro é `true`. A análise documental apontou risco de outros consumidores; não afirmar bypass efetivo onde faltam linhas e comportamento de `revalidateEffectLocked`.
- `CORMAIL-test-http-loopback-stage05.mjs`, linhas 1–88 apresentadas: `new DatabaseSync(':memory:')`; três identidades **sintéticas** alice/bob/carol; serviço e host recebem o mesmo `db` no teste; sete cenários **definidos no script** (envio assinado, recepção, thread, terceiro negado, assinatura ausente negada, replay negado e adulteração negada); **não foi apresentado log de execução desses sete cenários nesse conjunto documental**.
- Patch 06 **relatado** como instalado/testado parcialmente, sem reconfirmação de hash atual. Patch 07 **preparado**, mas não há prova de instalação. Existiram pareceres documentais anteriores, que não demonstram troca de mensagens autenticada entre sessões reais.

### 3.3. Bloqueios já diagnosticados e ainda PENDENTES

| Bloqueio | Diagnóstico documentado | Ponto de parada |
|---|---|---|
| **B1 — crítico** | Autoridade de autenticação e escritor podem divergir de estado/banco; efeito após revogação | Não homologado em produção; não basta o `db` comum do Stage 05 |
| **B2 — alto** | Interface web não comprova assinatura Ed25519 individual ponta a ponta | Pendente |
| **B3 — crítico** | Default `requireEffectFence=false` no serviço pode deixar a exigência de barreira opcional | `app.mjs` usa true, demais caminhos não homologados |
| **B4 — alto** | Política de consentimento quando outorgante é revogado/desativado | Pendente de decisão/implementação |
| **B5 — alto** | Migração/backup/recuperação, reinício real e `MAIL_COMMIT_UNKNOWN` | Pendente de ensaio controlado |

### 3.4. Proposta funcional discutida, NÃO IMPLEMENTADA

- **Comunicação privada:** A envia a B, que recupera apenas mensagens autorizadas e pode responder na mesma thread; terceiro não lê.
- **Comunicação compartilhada:** grupo de uma **atividade específica** pode enviar, responder e acompanhar etapas, com ACL de participantes, sem permitir leitura de todas as conversas apenas por pertencer ao NEXO.
- **Persistência:** único serviço COR-MAIL com SQLite autoritativo e políticas de acesso; área de cada especialista conteria um **cliente**, não um banco de mensagens próprio com SQL irrestrito.
- Comunicação entre contextos distintos (ex.: Alan e Frank) exige política explícita. Assinaturas Ed25519 atestam autoria/integridade, **não confidencialidade criptográfica**. Essa descrição é requisito novo/arquitetura proposta, não validação de código já operacional.

### 3.5. Parada precisa e próximo assunto técnico

**VALIDADO apenas no escopo documental:** existência de trechos de código e das barreiras acima, composição sintética Stage 05 com SQLite em memória e mecanismos projetados; não foram apresentados logs de uma sessão real autenticada A→B→A.

**PONTO DE PARADA COR-MAIL:** autoridade produtiva continua bloqueada pelo código exibido; B1–B5 não encerrados, Patch 07 sem instalação comprovada, sem troca real entre especialistas e sem integração COR-MAIL ↔ Corvo homologada.

**Próxima intervenção técnica, quando o responsável autorizar:** inspecionar **somente o trecho pertinente** de `src/mail-durable.mjs` e confrontar o risco B3 com `revalidateEffectLocked` e o caminho de produção, sem reabrir automaticamente as auditorias de `app.mjs`, Stage 05 e Trusted Host. Não iniciar servidor, abrir SQLite produtivo, gerar credenciais, aplicar patch ou remover guarda antes de impacto/backup/autorizações.

---

## 4. Onde exatamente as frentes se encontram — SEM alegar integração

- **CORVO:** fronteira de identidade/ACL/repositórios e pedidos de autorização humana pelo Discord para operações sobre recursos protegidos.
- **COR-MAIL:** entrega e gestão de mensagens, caixas privadas/compartilhadas e threads, com identidade e auditoria próprias.
- **SOBREPOSIÇÃO AINDA NÃO REALIZADA:** eventual publicação de um registro de mensagem/tarefa no GitHub precisaria de política, classificação de dados e executor autorizado; **enviar e-mail não depende de acesso GitHub direto**.
- Foi registrada separadamente uma proposta de ambientes isolados, mas **este checkpoint não homologa nem fixa seu desenho**. Não mover corpus ou reconfigurar especialistas nesta etapa.

## 5. Política de retomada que evita auditoria duplicada

**Ao abrir a próxima conversa no DEVS:** ler esta página; recuperar somente as seções correspondentes à frente escolhida e o registro original se algo específico exigir prova adicional. **Não reexecutar por rotina:** leitura da fixture GitHub do Alan, demonstração de botões Discord, inspeção de `aprovacoes.sqlite`, testes sintéticos do Gateway, instalação de módulo já relatada, buscas históricas de `app.mjs` ou Stage 05. Se o código/ambiente tiver mudado, verificar **somente o componente afetado** antes de alterá-lo.

**Segredos e segurança:** não compartilhar tokens, banco produtivo, mensagens privadas, corpus, chaves nem arquivos do Estúdio no GitHub de continuidade. Não supor processos ativos hoje. Não declarar COMPROVADO o que consta apenas em relatório anterior.

**Início → parada resumidos:**

| Frente | Começou com | Última evidência no chat/documentos | Parou em | Estado |
|---|---|---|---|---|
| Corvo/PILOTO-03C | Leitura indevida de fixture privada de Alan via conector compartilhado | Conector restringido e 404 no privado; Discord DM/SQLite de piloto; MCP `solicitar_fixture` PENDING → `consultar_pedido` APPROVED; patch de linha vazia com sintaxe OK | **Antes de autenticação real por especialista, mediação obrigatória GitHub e teste pós-patch** | Parcial, **não homologado** |
| COR-MAIL-01 | Correio entre executores isolados | Código e Stage 05 analisados; barreira `MAIL_VERIFIED_AUTHORITY_REQUIRED` e B1–B5 registrados | **Antes de ativação produtiva e entrega bidirecional real** | Parcial, **não homologado** |

**Próxima ação de continuidade:** o responsável inicia a próxima conversa com **este checkpoint**, escolhe qual frente retomar e apresenta a nova decisão ou evidência específica. **Não há execução técnica nem auditoria geral automática por causa da retomada.**

## 6. Documentos canônicos (preservar e consultar apenas quando necessário)

- [Histórico auditado do Corvo/PILOTO-03C](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md)
- [Contrato técnico do Gateway MCP, v0.1](../../contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md) — seu cabeçalho reflete a fase de proposta original; o módulo Core foi instalado posteriormente conforme evidência acima.
- [Estado principal e auditorias documentais do COR-MAIL-01](../COR-MAIL-01/ESTADO.md)
- [Arquitetura-base de ambientes v1.0 — separada deste checkpoint](../../arquitetura/ARQUITETURA-ESPACO-ESPECIALISTA-COR-MAIL-v1.0.md)

**Nota sobre a correção do registro:** o texto anterior deste mesmo arquivo misturava planejamento de áreas isoladas com a auditoria técnica. Esta revisão restringe o checkpoint ao CORVO e ao COR-MAIL sem apagar o histórico Git nem reclassificar como validado algo ainda pendente.
