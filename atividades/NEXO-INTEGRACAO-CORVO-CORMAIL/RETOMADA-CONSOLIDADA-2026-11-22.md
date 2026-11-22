# RETOMADA CONSOLIDADA — CORVO GUARDIÃO, COR-MAIL E ÁREAS ISOLADAS
**Data-base:** 22/11/2026  
**Estado:** CONTINUIDADE DOCUMENTAL REGISTRADA; COMPONENTES PARCIAIS; SISTEMA INTEGRADO NÃO HOMOLOGADO  
**Âmbito:** DEVS/NEXO; sem migração para o Estúdio; sem novas permissões ou operações produtivas.

> **LEIA PRIMEIRO ESTE DOCUMENTO NA PRÓXIMA CONVERSA OU NO GEMINI/NOTEBOOK.** Ele consolida o estado para evitar repetir inspeções, auditorias e testes já documentados. Consulte os registros técnicos de origem **somente** quando surgir mudança, contradição ou lacuna que afete uma decisão. O arquivo contém evidências históricas e decisões de arquitetura, não uma garantia de que programas e serviços permanecem iguais no Ubuntu.

## 1. O que o responsável decidiu agora

- Interromper a sucessão de testes e **organizar primeiro um conceito de arquitetura mais claro**, com apoio externo no Gemini/Notebook, antes de implementá-lo.
- Construir/organizar **uma área isolada para cada especialista**, começando por Alan, sem reconstruir o que já existe. O repositório historicamente criado `gomesblack/alan-estudio-isolado` não deve ser presumido inexistente nem recriado sem inventário e nova autorização.
- O **NEXO DEVS** é a área compartilhada de desenvolvimento; `gomesblack/dev-continuidade` continua como registro **privado documental de continuidade**, não como base operacional de e-mails ou depósito de corpus de todos os especialistas.
- Um especialista pode ter **acesso de leitura recorrente previamente autorizado a sua própria área**, sem incomodar o responsável a cada arquivo. O Corvo verifica a política a cada operação, nega outro especialista por padrão e solicita autorização para escrita ou ampliação de escopo, quando não coberta por concessão específica.
- Comunicação entre especialistas: COR-MAIL com **mensagens privadas** e **threads compartilhadas por atividade e participantes autorizados** (ex.: Alan ↔ Lamport ↔ terceiro na mesma tarefa, com encaminhamento por etapas). A participação no NEXO não concede leitura de toda conversa. Comunicação entre projetos (ex.: Alan → Frank) necessita política explícita.
- A área individual é pensada como **sala de trabalho**: Alan (identidade, método, conhecimento e memória), caderno/notas, agenda, tarefas e seu “computador” lógico (terminal, workspace, cliente COR-MAIL). O Corvo permanece **externo** ao ambiente, como barreira de acesso a recursos protegidos.
- **Não depender somente da ativação do plugin**: identidade/instruções documentais devem ser carregadas por um runtime autenticado, e o RAG fornece contexto e conhecimento; RAG sozinho **não ativa/força persona** nem comprova a identidade do executor. “Consciência” é uma metáfora para método/instruções, não atributo real de IA.
- **Visualização ainda em debate:** foram produzidas imagens diagramáticas no chat. Houve várias correções do responsável sobre terminal, posição do Corvo e caminhos; **nenhum desenho visual posterior foi aprovado como especificação técnica definitiva**. A arquitetura-base v1.0 está preservada e qualquer atualização deve ser versionada e aprovada.

## 2. Modelo funcional a consolidar ANTES de programar

```text
RESPONSÁVEL / POLÍTICAS / DECISÕES HUMANAS (Discord quando necessário)
          |
          v
CORVO GUARDIÃO EXTERNO — autentica executor, confere ACL/escopo,
nega por padrão, autoriza execução sobre GitHub e audita
          |
          +----> REPOSITÓRIO INDIVIDUAL ALAN (privado)
          +----> REPOSITÓRIO INDIVIDUAL LAMPORT (futuro/condicional)
          +----> DEV-CONTINUIDADE (registro compartilhável autorizado)

ÁREA ISOLADA DO ESPECIALISTA ALAN
  identidade/método/instruções | conhecimento/RAG | memória de trabalho
  caderno | agenda | rascunhos | projetos | tarefas
  COMPUTADOR LÓGICO
     terminal / interface de comandos
     workspace de edição
     cliente COR-MAIL <----> SERVIÇO COR-MAIL ÚNICO (externo ao computador)
                                   |-- caixa privada por identidade
                                   |-- caixa compartilhada por atividade NEXO DEVS
                                   '-- SQLite autoritativo + ACL/threads/auditoria

ÁREA ISOLADA LAMPORT / outros: mesmos tipos de componentes,
mas identidades, permissões, conhecimento e repositórios separados.
```

**Fronteiras que não devem ser confundidas:** (1) terminal é interface de ferramentas, não credencial nem autoridade; (2) o Corvo não é um programa que precise morar no terminal do Alan, mas toda via efetiva de acesso a repositório protegido precisa passar por controle obrigatório; (3) um plugin/conector GitHub direto que tenha permissão no mesmo repositório CONTORNA o Corvo — deve ser removido/restringido esse caminho antes de alegar isolamento; (4) COR-MAIL tem cliente dentro da área, porém servidor e SQLite autoritativo são **únicos**, não um banco independente para cada pasta; (5) especialistas não recebem acesso SQL bruto por serem participantes; toda leitura de mensagens passa pelo serviço com ACL; (6) COR-MAIL **não precisa de credencial ampla GitHub** para enviar mensagens e somente uma publicação documental especificamente autorizada utilizaria o executor governado.

**Repositório privado por especialista é recomendado** porque pastas de um único repositório GitHub não oferecem ACL nativa de leitura separada por especialista. A permissão precisa ser vinculada a **identidade de execução tecnicamente autenticada**, não ao nome de persona na mensagem ou à seleção visual no ChatGPT.

## 3. CORVO GUARDIÃO — evidências APROVADAS já registradas

**Registro-fonte principal:** [PILOTO-03C](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md). O início desse arquivo contém checkpoint mais recente; suas seções intermediárias e finais têm histórico de fases anteriores. NÃO tratar marcadores antigos como estado atual.

### Discord e SQLite: piloto real de decisão FICTÍCIA
- Bot criado pelo responsável no Discord: **Corvo Guardião**, aplicação ID `1573911237044207646`. Token e identificador do dono foram mantidos em arquivos locais privados; não transcrever nem mover credenciais.
- Piloto com Discord real conectado: DM enviada, comando `/corvo_teste`, botões Aprovar/Negar, resposta a expiração; persistência e releitura SQLite, inclusive após Ctrl+C e reinício, `quick_check=ok`. Auditoria documentou **2 aprovações, 1 negação, 1 pendência vencida e 0 pendências válidas** no banco histórico `aprovacoes.sqlite`. O teste de duplo consumo concorrente não foi efetivamente demonstrado (duas abas mostraram a mesma decisão, sem dois cliques concorrentes).
- O operador instalou `corvo-gateway-core.mjs` no Ubuntu com retorno `INSTALADO / HASH OK / PERMISSÃO 600 / SINTAXE OK / AUTOTESTE OFFLINE OK / BOT ORIGINAL INTACTO`. O módulo tinha lógica `deny-by-default`, identidade via adaptador, intenção congelada, nonce, expiração, estados atômicos, auditoria; **executor GitHub e OAuth real NÃO validados**.
- Um piloto posterior, conforme checkpoint **mais recente no topo** do arquivo PILOTO-03C, instalou entrada e adaptador Discord no Ubuntu; o bot conectou e enviou duas solicitações **fictícias** com SQLite **separado** `gateway-piloto.sqlite`. IDs correlacionados à DM e banco: `ba8a3760-312b-4610-8730-baee48de8cbf` → `APPROVED`; `2888309c-bbae-446a-846f-0cd36dca4f19` → `DENIED`. Auditoria `REQUESTED → APPROVED/DENIED`, `INTEGRIDADE: OK`, `PERSISTÊNCIA DO PILOTO: OK`; serviço encerrado. **Isto comprova a ponte Discord ↔ Gateway no ensaio, não a liberação GitHub.**
- A instalação compartilhada GitHub `184241271` foi restringida pelo responsável para permitir somente `gomesblack/dev-continuidade`; a fixture do repositório `gomesblack/alan-estudio-isolado` retornou `HTTP 404 NOT_FOUND` nesta instalação, com leitura do índice DEVS permitida. Essa é mitigação de escopo do **conector atual**, **não autenticação por persona** nem controle de todas as possíveis rotas.

### Avanços MAIS RECENTES mostrados neste chat (não constavam no checkpoint histórico)
- O responsável mostrou no terminal uma sessão cliente JSON-RPC/MCP: `initialize` resultou em `protocolVersion: 2025-11-25` e `serverInfo.name: corvo-piloto`; `tools/call` para `solicitar_fixture` retornou solicitação `4c4e2ecd-2457-443d-9878-3e3158fdfe36` como **PENDING**, e `consultar_pedido` para o mesmo ID retornou **APPROVED**; operação declarada `read_file` no recurso fictício `pilot/fixture/fixture.txt`. **Evidência: captura de terminal do responsável**, não é log completo de envio de DM ou prova de leitura no GitHub real.
- Nessa saída apareceram vários erros JSON-RPC `-32700 Parse error`, inclusive entre mensagens válidas; isso motivou uma **correção localizada** no adaptador `$HOME/.local/share/corvo-guardiao/corvo-mcp-stdio.mjs`: ignorar linhas vazias antes do `JSON.parse` no `input.on('line', ...)`.
- O responsável executou comando Python de patch com **pré-condição de padrão único, backup, validação de sintaxe `node --check`, modo preservado e substituição atômica**. Saída fornecida: `CORRECAO MCP: APLICADA`, `SINTAXE: OK`, `BACKUP: corvo-mcp-stdio.mjs.bak.o2yl2v53`, `ORIGINAL DO ESTUDIO: NAO ALTERADO`. **Observação:** a colagem do heredoc no terminal ficou visualmente truncada, mas as linhas de sucesso foram apresentadas; não há teste pós-patch do fluxo MCP completo nesta conversa.
- Um ID MCP `a8f07b3b-c79b-4831-8812-cafc20784fd0` foi recuperado de referência anterior como `PENDING`; não correlacioná-lo com o `4c4e2ecd...` nem tratá-lo como autorização atual. Sua validade temporal e desfecho **não foram verificados neste chat**.
- **Status correto:** entrada MCP local e ferramenta fictícia tiveram comportamento observado no terminal; não houve neste chat prova conjunta de OAuth de especialista, despacho Discord para esse ID, controle obrigatório sobre conector GitHub, execução GitHub autorizada, revogação produtiva ou concorrência sob carga. NÃO REINSTALAR nem recomeçar testes sintéticos apenas para reproduzir o que já está documentado.

## 4. COR-MAIL-01 — avaliação existente, NÃO HOMOLOGADA

**Registro técnico-fonte:** [COR-MAIL-01/ESTADO.md](../COR-MAIL-01/ESTADO.md). Documento já contém análise das rotas `src/app.mjs`, `src/mail-production-authority.mjs`, `src/mail-trusted-host.mjs`, `src/mail-durable.mjs` e Stage 05 — **não repetir essas buscas de rotina**.

- Objetivo funcional: identidades reais distintas, Entrada/Enviados/Arquivados, mensagens privadas e threads compartilhadas, assinatura/autenticação, ACL, revogação, SQLite durável, auditoria, recuperação e comunicação A→B→A sem transporte manual pelo operador.
- Segundo código apresentado no histórico, `src/app.mjs` chama `requireProductionMailAuthority()` quando correio produtivo é habilitado; `src/mail-production-authority.mjs` exibia `throw new Error('MAIL_VERIFIED_AUTHORITY_REQUIRED')`. **Ativação produtiva BLOQUEADA**, não remover guarda por conveniência.
- Stage 05 demonstrado por código usa `DatabaseSync(':memory:')`, identidades **sintéticas**, SQLite compartilhado no teste; sete cenários estavam definidos no script, mas o registro não traz log de execução de todos. **Não comprova persistência pós-reinício ou autenticação real entre plugins**.
- Cinco grupos de bloqueio permanecem PENDENTES na prova disponível: **B1** autoridade autenticadora e gravação devem usar estado transacional coerente; **B2** assinatura Ed25519 individual ponta a ponta na interface; **B3** exigência incontornável da revalidação/effect fence; **B4** consentimento e revogação de outorgante; **B5** migração, backup, recuperação, durabilidade e `MAIL_COMMIT_UNKNOWN`.
- Patch 06 relatado instalado/testado parcialmente; Patch 07 apenas candidato sem prova de instalação. **Sem ativação COR-MAIL real neste chat**, sem edição do Estúdio, sem comprovante de troca de e-mails entre duas sessões reais.
- **A definição de caixas evoluiu conceitualmente:** `private/<principal_id>` e `shared/nexo-devs/<activity_id>`, participantes por thread/atividade. A passagem de etapa não amplia ACL automaticamente; comunicação A→Frank de outro projeto exige ponte/política nova. SQLite autoritativo guarda mensagens, repositório GitHub guarda somente continuidade e publicações classificadas, jamais mensagens privadas.
- Assinatura Ed25519 = autenticidade/integridade, **não criptografia de confidencialidade**. Política de criptografia de dados em trânsito/repouso e gestão de chaves precisa ser fechada antes de alegar sigilo produtivo.

## 5. Arquitetura v1.0 registrada e conceito visual ainda aberto

**Arquivo-base criado, commit e releitura conferidos neste chat:** [arquitetura v1.0](../../arquitetura/ARQUITETURA-ESPACO-ESPECIALISTA-COR-MAIL-v1.0.md); já indexada em `INDICE.md`. **Estado: DESENHO REGISTRADO, NÃO IMPLEMENTADO.**

- Pastas propostas para Alan: `identidade/`; `conhecimento/corpus/`, `conhecimento/rag/`, `conhecimento/modelos/`; `materiais/caderno/`, `materiais/agenda/`, `materiais/rascunhos/`; `trabalho/projetos/`, `trabalho/tarefas/`; `integracoes/cor-mail/`, `integracoes/corvo/`; `continuidade/`. **Não foram criadas por este desenho**.
- Evolução conceitual narrada após a v1.0: Alan como sujeito da sala digital, com identidade documental, método, contexto, conhecimento/memória, criatividade condicionada ao modelo e objetivos; computador com **terminal como interface de comandos**, workspace de edição e cliente COR-MAIL. O **serviço** COR-MAIL e SQLite ficam separados, com acesso autenticado do cliente. Corvo **externo**, autorizando caminhos para recursos GitHub; não é necessário hospedá-lo dentro do terminal da persona.
- **ATENÇÃO:** o desenho de figuras sucessivas foi contestado pelo responsável (cores excessivas, conexões ambíguas, mistura de servidor/cliente, localização do Corvo e GitHub). Nenhuma figura deve ser adotada como esquema definitivo. O usuário levará uma proposta conceitual nova ao Gemini/Notebook e poderá propor a **v1.1**, sujeita à aprovação expressa.
- Questão de segurança a não perder: controlar “entrada” na área privada não é suficiente se o terminal/workspace possuem outro token ou caminho direto ao GitHub; o ponto de autorização deve mediar **todas** as rotas efetivas. Não atribuir ao COR-MAIL acesso arbitrário ao GitHub para encaminhar mensagens.

## 6. Índice de evidências — evite auditoria e testes repetidos

| Recurso | O que já está comprovado documentalmente | O que NÃO se pode afirmar |
| --- | --- | --- |
| Discord Corvo protótipo | DM, botões aprovar/negar, expiração, SQLite persistente e reinício; IDs e contagens registrados no PILOTO-03C | Controle de GitHub ou autenticação de persona |
| Gateway Core v0.1 | Instalado no Ubuntu segundo saída do operador, SHA/permissão/sintaxe/autoteste offline OK | OAuth real, acesso autorizado a recurso protegido |
| Piloto Discord ↔ Gateway | Duas decisões fictícias correlacionadas com DM/SQLite (IDs acima) | Execução GitHub real ou operação produtiva |
| Cliente MCP stdio | `initialize`, pedido fictício PENDING, consulta APPROVED; correção de linha vazia aplicada segundo saída | Ponte completa OAuth/Discord/GitHub ou sucesso pós-patch |
| GitHub compartilhado | Leitura continuidade permitida; Alan isolado HTTP 404 no conector restrito | ACL automática por nome de persona, isolamento de todo caminho |
| COR-MAIL | Código analisado e bloqueios históricos explícitos | Caixa privada operacional entre dois plugins reais, homologação, confidencialidade ponta a ponta |
| Estrutura de especialista | Requisitos e arquitetura-base v1.0 gravados | “Computador”, agenda, memória independente ou persona ativada pela mera presença de arquivos |

**Política de não repetição:** não refazer testes de botões, SQLite sintético, instalação do Core, leitura da fixture ou buscas do mail só para “pegar contexto”. Apenas verificar **diferença de versão/estado** do componente diretamente ligado à próxima alteração aprovada; dados antigos são provas com escopo e data, não certificação perpétua.

## 7. Riscos/pendências efetivos

1. O isolamento por identidade depende de credenciais realmente vinculadas a executor, regras de acesso por repositório e bloqueio de bypass. Não assumir que o plugin ChatGPT transmite identidade autenticada ao Gateway.
2. Política de leitura automática da área individual e escrita sob Discord aprovada **somente no desenho**; o Core v0.1 histórico pede decisão por operação.
3. Fronteira COR-MAIL compartilhada versus privada, entrada/saída por etapas, persitência/recuperação e comunicação entre projetos não estão homologadas. Não abrir o banco produtivo nem iniciar servidor sem autorização e cópia de segurança.
4. Ambiente “computador” de cada especialista pode ser workspace + ferramentas e runtime, **não precisa ser VM por padrão**; terminal sem sandbox pode atravessar limites se credenciais e permissões não forem restritas.
5. O acesso do plugin de persona não é comprovado por menção textual; o material interno do plugin não foi transferido para o GitHub e não deve ser copiado para o repositório de continuidade.
6. O serviço local depende de Ubuntu ligado e processo/túnel quando aplicável; não há comprovação de disponibilidade 24 horas.

## 8. Procedimento de retomada/transferência

**Ao iniciar um novo chat ou estudo no Gemini/Notebook**, abrir ESTE arquivo, ler as seções 1–7 e consultar as fontes ligadas conforme o assunto, sem repetir a investigação completa. Tratar como um **checkpoint de planejamento e auditoria histórica**: as partes validadas permanecem registradas, sem reivindicar que ainda estão rodando. O responsável pode desenvolver uma arquitetura alternativa; comparar com este baseline e preparar uma revisão de mudanças, sem editar silenciosamente `v1.0`.

**ONDE ESTAMOS:** desenho-base e avaliações preservados; vários fluxos Discord/MCP fictícios validados de forma parcial; COR-MAIL produtivo ainda bloqueado; nova árvore conceitual em estudo.  
**OBJETIVO:** especialidades em ambientes isolados com conhecimento, memória e ferramentas, comunicação privada/compartilhada COR-MAIL e acesso GitHub controlado pelo Corvo.  
**COMPROVADO:** resultados estritos do quadro §6, detalhados nas fontes originais.  
**PENDENTE:** reconciliação final da arquitetura, autenticação por executor, fronteiras técnicas, integração real, fechamento dos bloqueios COR-MAIL e homologação.  
**PRÓXIMA AÇÃO ÚNICA:** o responsável formula/organiza no Gemini/Notebook o **novo desenho conceitual de fronteiras e fluxo**. Quando retornar, confrontar essa proposta com este checkpoint e a v1.0; **não executar instalação, testes sintéticos repetidos, migrações, criação de repositórios ou alterações em plugins** antes de uma decisão explícita.

## 9. Referências canônicas
- [Índice DEVS](../../INDICE.md)
- [Corvo / PILOTO-03C completo](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md)
- [Contrato Gateway MCP/Discord v0.1](../../contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md)
- [COR-MAIL — estado principal e bloqueios](../COR-MAIL-01/ESTADO.md)
- [Arquitetura-base dos ambientes v1.0](../../arquitetura/ARQUITETURA-ESPACO-ESPECIALISTA-COR-MAIL-v1.0.md)

**Controle de integridade da continuidade:** não houve alteração do Estúdio neste ato, nem criação de outro repositório, servidor, túnel, token, credencial, corpus, dataset ou banco produtivo. Este checkpoint é um registro técnico de continuidade, NÃO aprovação operacional do sistema.
