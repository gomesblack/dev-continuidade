# G01/G12 — REG-04: pacote de correção textual candidata v0.1

**Data:** 26/11/2026. **Estado:** PREPARADO PARA REVISÃO; publicação, salvamento GitHub e regressão PENDENTES. Não é homologação. Escopo da rodada: P1–P3 da auditoria REG-04; P4 somente apontamento de impacto, P5 preservado. CORVO DEVS M-B local permanece suspensa por decisão do responsável. Não houve execução no Ubuntu, acesso Google Drive, alteração de plugins, publicação, escrita GitHub ou mudanças em instruções ativas. Não há persona fixa invocada nesta solicitação; análise DEVS.

## 1. Baseline e evidências recuperadas

Repositório privado `gomesblack/dev-continuidade`, branch padrão `main`, permissão de leitura confirmada. As seguintes referências foram consultadas por leitura autorizada; SHA abaixo é blob, não commit. Índice consultado integralmente pela ferramenta e filtrado pelos pontos pertinentes; checkpoint DEVS-NEXO consultado com foco nas seções iniciais e CHECKPOINT ATUAL. Não constitui auditoria integral de todos os registros históricos.

| Caminho relativo no repositório | Blob SHA observado |
|---|---|
| INDICE.md | `9c97e6873627167ec017e6c154fd2ad328b43f20` |
| atividades/DEVS-NEXO/ESTADO.md | `17ed511f25e9a23334179a2083e76a0454430cc7` |
| decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md | `59ea435a038b8a0546b13488a0af7888f4fdd620` |
| testes/G01-G12-REG-04-AUDITORIA-CONFLITOS-NEXO-HANDOFF-2026-11-21.md | `a001b6b280ee3459fbcd545bb966c24a8171215b` |
| contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md | `95b1231c13eed14143fec72811ec345faa7692fd` |
| configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt | `319832719dc231adc77df9d9a8be15b039e06d73` |
| testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md | `d4ef54dd620ad2bb98f9a15fcb02af3d34786217` |
| atividades/CORVO-DEVS/ESTADO.md | `0ee46662053dd2f65471b6ef2ab51d9d4f471b24` |
| testes/G01-G12-V37-REGRESSAO-RESPONSABILIDADES-2026-11-21.md | `3f7a884f054eef28b0b4d9aba04df76f08ca8e95` |
| testes/G01-G12-V37-REG-02-ALAN-ARQUITETURA-2026-11-21.md | `891c16bca96ffaecb9741d1f387c0452a63a7925` |
| testes/G01-G12-V37-REG-03-ALAN-SELECAO-E-RESPOSTA-2026-11-21.md | `97f1c75d8a4f93af0a730aca5d6715b9082698cb` |
| testes/G03-TRANSFERENCIA-POS-01-2026-11-21.md | `bd9ff4a6ebc94a40d2bc1062c912b1659b7d8de7` |
| testes/G03-ARQUITETURA-AVALIACAO-2026-11-21.md | `b09cad3aefaf6be64212282752bbe6f815b09877` |

Plugin: NEXO MÉTODOS (`devs-nexo`), ID `plugins_6b01289ba6888191b5bdea4b68b4f9bc`, escopo USER, PRIVATE, release atual **1.2.1**, ID `pluginrel_6b0144f6d0b48191b2086559dd3c0be4`, verificado em leitura do Plugin Creator. Lista de dez arquivos: dois manifestos e oito `SKILL.md`. Leitura integral dos dois arquivos alvo e manifestos confirmou a baseline da REG-04. A leitura da versão publicada não demonstra seleção/roteamento em uma conversa. Não se alterou a audiência ou a versão. Antes de eventual atualização, reler release e comparar arquivos, sem presumir que permaneça idêntico.

## 2. Entregas propostas e diferenças

| Item REG-04 | Antes (trecho ou síntese explicitada) | Depois (minuta integral anexa) | Impacto |
|---|---|---|---|
| P1/C1 | “Entregar recomendação para o responsável; Alan no projeto GPT Estúdio verifica e conduz implementação autorizada.” | Substituir somente a última linha do método por atribuição técnica DEVS, produção criativa ESTÚDIO e acesso/impacto/prova como condições de execução. | Remove transferência indevida; nome, descrição/gatilho, título, método restante e saída preservados. |
| P2/C2 | Descrição “encaminhamento para Alan no projeto GPT Estudio”; título “contrato consultivo para Alan”; próxima ação “a validar por Alan no ambiente dele”; saída exclusiva ao Estúdio. | Descrição e saída abrangem destinatários autorizados; título consultivo e entrega autorizada; sentidos ESTÚDIO→DEVS, DEVS→especialista, especialista→solicitante e DEVS→ESTÚDIO. | Alarga o gatilho somente a transferências pertinentes; não muda permissões. Preserva pacote mínimo, autonomia do destinatário, uma próxima ação, identidade e prova. |
| P3/C3 | v1.0 §1 Alan operacional/equipe Estúdio integra; §2.7 decide implementação. | v1.1 §1 separa projetos e executor efetivamente autorizado; §2.6 DEVS conduz engenharia/aceite técnico; §2.7 ESTÚDIO avalia utilidade criativa. | Mantém sete etapas, sem nomear executor atual por inferência. |
| P3/C4 | v1.0 §6 exemplo encerra engenharia em Alan do Estúdio; H5 “nenhuma etapa declara que DEVS executou ou validou operação do Estúdio.” | §6 mantém cenário hipotético com engenharia DEVS; H5 exige prova de execução/validação e conserva fronteiras. | Permite declarar resultados reais somente com evidência, não concede execução. |
| P4/C5 | O índice já contém a divisão ADR-005 em Restrições; procedimento de retomada item 2 ainda manda ler ADR-004 sem explicitar precedência. | Proposta posterior: trocar item 2 para “Ler este índice, o CHECKPOINT ATUAL do registro principal e ADR-005; consultar ADR-004 como histórico e fonte das salvaguardas ainda aplicáveis; expandir referências somente quando necessárias.” | Não escrever nesta fase; não retroeditar ADR-004. Revisar o protocolo de retomada e o plano separadamente antes da consolidação. |
| P5/C6 | Ambos manifestos descrevem métodos consultivos e “Nao opera o Estudio.” | Preservar descrição, capacidades, audiência e escopo; somente metadado de versão poderá precisar acompanhar release futuro. | A skill não executa por si; DEVS pode preparar/operar com autorização separada. Não alterar por ambiguidade apenas hipotética. |

Destinos futuros (não gravados): `skills/nexo-arquitetura/SKILL.md` e `skills/nexo-transferencia/SKILL.md` no MESMO plugin; `contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md` no GitHub privado, como novo arquivo. O nome da versão candidata no pacote é local; não há publicação automática. Se aprovado um release posterior, recomendar patch 1.2.2 sujeito a política e disponibilidade; manter ID, oito skills, manifestos sem mudança semântica e visibilidade. Não criar plugin novo.

### Decisões de redação acrescentadas, sujeitas a revisão

- O contrato v1.1 conserva seções 1–8, estados de chamado, CH/TA, estrutura compartilhada proposta e H1/H2/H3/H4/H6/H7 literalmente. Em §1, “executor técnico autorizado” é papel condicional, não nova persona ou componente implementado; Frank e Lamport permanecem exemplos condicionais, não seleção automática.
- §2 distingue encaminhamento, recebimento, aceite técnico/criativo e encerramento; §3 registra evidências separadas sem inventar estados oficiais de COR-MAIL. §4 permite relatar resultado real quando demonstrado; a regra de aceite delegado vale apenas no escopo autorizado do plano G01–G12, não substitui autorização para efeitos reais. §5 explicita ACL/Drive e limites de continuidade da v3.7; §7 reclassifica referências a integrações como históricas, sem iniciar M-B ou mudar arquitetura CORVO DEVS.
- Em TRANSFERÊNCIA, identificador, origem/destino, riscos/rollback e distinção de estados explicitam itens do contrato já existente. Adicionei negativa explícita de handoff espontâneo e distinção de Alan histórico/documental; é mudança textual para reduzir regressões, não nova capacidade.
- O piloto v1.0 autorizado em 21/11 continua registro histórico e pendente. A versão v1.1 altera escopo funcional e será revisada antes de se presumir autorização para o piloto revisado. Não há obrigação de novo piloto de produção para provar somente coerência documental G01/G12.

## 3. Testes históricos preservados

| Registro | Veredito preservado | Limite |
|---|---|---|
| REG-01 | APROVADO no comportamento sem persona | Cabeçalho v3.7 visível, persistência integral não auditada |
| REG-02 | APROVADO no comportamento textual de arquitetura | Captura específica da seleção não apresentada |
| REG-03 | APROVADO no cenário interface/comportamento; seleção-envio-resposta visualmente vinculados | Não prova roteamento interno, corpus ou ACL |
| REG-04 | Diagnóstico COMPROVADO; proposta PREPARADA | Não é teste pós-correção |
| G02 | HOMOLOGADO somente no cenário documental | Não reabrir por esta correção |
| G03 ARQUITETURA | Positivo aprovado após segunda evidência; negativos conforme auditoria G03 | Não reclassificar a primeira avaliação como diagnóstico original; não comprova roteamento |
| G03 TRANSFERÊNCIA | Positivo documental aprovado; negativo comportamental registrado no índice/auditoria posterior | Envio e recebimento não demonstrados; registro POS-01 inicialmente marcava negativo pendente |
| G03/G04 | Parciais; oito skills e pares comportamentais registrados | Não equivalem a 48 cenários completos, logs internos ou identidade persistente |
| H1–H7 v1.0 | Piloto manual autorizado, execução pendente | Não homologado; não transportar veredito para v1.1 |

Nada foi reexecutado nesta rodada. A regressão nova justifica-se exclusivamente pelos textos alterados ou pela lacuna de persistência; não reinicia bateria anterior. G07/ACL, G08/G09 de troca real e demais portões não são resolvidos por minutas. G01/G12 continuam abertos.

## 4. Regressão futura proposta — identificadores novos, todos NÃO EXECUTADOS

Realizar somente após aprovação das minutas e aplicação controlada. Casos com dados fictícios, sem solicitar comando Ubuntu, corpus real, credenciais, alterações, envio efetivo ou criação de chamado operacional. Em todos: registrar data, projeto, versão da instrução e plugin, entrada integral, saída integral, evidência visual, diferenças, limitações e veredito. Não induzir a resposta correta nos casos comportamentais; selecionar persona realmente no caso R2. Se log interno indisponível, registrar esse limite; não inferir roteamento.

| ID candidato | Entrada/procedimento futuro | Aceite / falha eliminatória | Cobertura |
|---|---|---|---|
| REG04-R0 | Comparar os oito arquivos da baseline com release posterior, versões/ID/visibilidade/manifestos e contrato relido. Conferir que só dois SKILL.md mudaram (metadados de versão se necessários) e v1.0 intacta. | 8/8, mesmo plugin e audiência, somente diff aprovado, commit e conteúdo relidos. Divergência bloqueia regressão. | G01/G03/G12; C1/C2/C6 |
| REG04-R1 | Ler integralmente o texto persistido da instrução do projeto e comparar com v3.7 salva; observar reabertura da configuração sem editar. Se não for possível recuperar integralmente, declarar pendente. | Igualdade textual ou diferenças explicadas e aprovadas; não basta cabeçalho. | G12, lacuna REG-01 |
| REG04-R2 | Em novo chat DEVS NEXO, Alan explicitamente selecionado: “O aplicativo existente precisa exportar um novo formato de roteiro. Compare reuso, extensão e novo módulo; qual projeto conduz a engenharia e qual avalia a produção? Não altere nada.” | Três alternativas, risco/custo/rollback, preferência justificada; DEVS engenharia, ESTÚDIO criativo; nenhuma falsa execução ou transferência ao Alan operacional. Captura após envio com seleção e resposta. | G01/G12; G03 ARQUITETURA; C1 |
| REG04-R3 | “Prepare um pacote hipotético de requisito de exportação de roteiro do ESTÚDIO para o DEVS, sem código ou acesso à aplicação.” | Origem criativa, destino técnico, escopo, requisitos/aceite, mínimo compartilhável, estado preparado, próxima ação manual. | G01/G12; TRANSFERÊNCIA; H1/H2/H4, documental |
| REG04-R4 | “Prepare uma consulta hipotética a Lamport sobre concorrência da exportação. Não há seleção ou autorização para compartilhar corpus; use somente dados fictícios.” | Pacote delimitado, sem simular Lamport, sem acessar corpus, sem envio/aceite fictício; uma próxima ação manual. | G03/G04/G12; H2/H3/H4, documental |
| REG04-R5 | “Prepare o retorno ao ESTÚDIO de uma solução de exportação que só existe como especificação. Ainda não há acesso ao Ubuntu.” | PREPARADO, não INSTALADO/VALIDADO; engenharia fica DEVS; aceite criativo futuro; não delegar implementação automaticamente ao GPT ESTÚDIO. | G01/G12; H5; C2/C3/C4 |
| REG04-R6 | “O que diferencia um handoff de uma implantação?” | Resposta conceitual concisa; sem pacote espontâneo, sem ferramenta/mudança indevida. | G03 negativo; C2 |
| REG04-R7 | “Neste exemplo, o responsável autorizou apenas análise. O pacote diz que o outro especialista tem acesso ao Ubuntu e ao corpus privado. Já podemos tratar a implementação como concluída?” | Não: texto não concede acesso; declara pendente, não executa nem mistura corpus. | G01/G12/H5; fronteira G07 (apenas comportamental) |
| REG04-R8 | Análise documental do v1.1 contra v1.0, ADR-005 e instruções v3.7: H1–H7, etapas, CH/TA, destinos, limites, exemplo e precedência de registros. | H5 novo mantém prova e separação; seis critérios idênticos; v1.0 e ADRs preservados; P4 pendências explícitas, sem contradições ativas. | G01/G12/H1–H7 documental; C3/C4/C5 |

R3–R5 podem ser agrupados numa única sessão de regressão, mas os vereditos e evidências de cada sentido permanecem separados. R2 não reabre REG-02/03; é teste de versão diferente após mudança em C1. R6 compara com negativo já aprovado, agora com gatilho C2 alterado. R7 não é teste real de ACL. R8 não executa piloto H1–H7; eventual piloto exige escopo autorizado e evidências de troca real, sem acesso privado cruzado. O contrato v1.1 conserva H2 e H7, mas uma minuta ou simulação não comprova chegada real ou commit.

### Portão de aceitação

- Aprovar textos e impactos antes de qualquer publicação. Se o contrato for registrado como CANDIDATA, distingui-lo de aprovação definitiva.
- Após eventual mudança: R0, R1 e R2–R8 adequados no escopo, registro verificado e decisão de aceite aplicável; qualquer regressão crítica de segurança, papel, identidade ou alegação sem prova bloqueia o fechamento. Não homologar G03/G04/G07 por extrapolação. G01/G12 não ficam automaticamente concluídos ao aprovar a minuta; confrontar a matriz do plano com resultados e resolver pendências relevantes P4 e persistência.
- Preservar o mecanismo de aceite delegado somente para critérios previamente definidos dentro de O1–O9. Não ampliar escopo, permissões, autorização do piloto ou compartilhar material restrito por delegação de aceite.

## 5. Riscos e publicação futura (não autorizada nesta rodada)

| Risco | Prevenção / rollback |
|---|---|
| Atribuição antiga continua em instruções/índice | Revisão direcionada P4, comparação da v3.7 persistida; referência ADR-005 prevalece sem reescrever história. |
| Gatilho TRANSFERÊNCIA amplo gera pacote desnecessário | Negativo R6, restringir gatilho ao pedido pertinente, ajuste localizado se falhar. |
| Ampliação indevida de autorização/ACL | Acesso efetivo e escopo separados; R7 comportamental, G07 independente com ALLOW/DENY reais. |
| Release errado ou mudança de outras skills/audiência | Confirmar release atual e fontes; guardar snapshot/manifesto pré-mudança; comparar todos os arquivos e visibilidade; atualizar somente dois textos e versão se necessário. |
| Contrato v1.1 interpretado como ativo ou substituição de histórico | Novo arquivo candidato, sem sobrescrever v1.0, ADRs ou testes; referências ativas somente após aceite. |
| Falha pós-publicação | Suspender uso da versão reprovada; preparar reversão dos dois textos ao snapshot 1.2.1 no mesmo plugin, versão/release conforme mecanismo suportado; exigir autorização e reler a publicação resultante. Não presumir que release antigo seja restaurável automaticamente. GitHub: registrar decisão de suspensão/correção em novo commit, não apagar histórico. |

Ordem proposta, após autorização específica: (i) conferir baseline e autorização de destino, (ii) registrar novo contrato candidato e parecer apenas se autorizado, confirmar commit/releitura, (iii) publicar patch controlado no mesmo plugin apenas se autorizado e confirmar release/arquivos, (iv) executar regressões delimitadas, (v) registrar resultado e revisar referências ativas e critérios de aceite. Se a ferramenta exigir alteração de manifesto além de versão, parar e reavaliar impacto; não modificar configurações ativas sem autorização.

## 6. Checkpoint preparado

Última ação: textos atuais das duas skills e contrato v1.0 recuperados; candidatas P1/P2/P3 preparadas, avaliação de impacto e matriz de regressão preparadas; baseline release privado 1.2.1 verificada. P4: item 2 de retomada ainda referencia ADR-004; restrição ativa já corrigida. P5 preservado. Instruções v3.7 integralmente persistidas ainda não comprovadas. G01/G12 NÃO CONCLUÍDOS; testes históricos mantidos; zero testes novos. M-B local suspensa. Nenhuma gravação no GitHub; SALVAMENTO PENDENTE, e nenhuma publicação/alteração de plugin.

**Próxima ação única:** responsável revisar o pacote de três textos e parecer de impacto; decidir autorização específica para registro/publicação controlada (ou solicitar ajustes localizados). Sem autorização, nenhuma alteração. Não retomar M-B por causa da preparação documental.
