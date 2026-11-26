# P4 — Parecer de impacto e regressão direcionada ao Chat 1

Data 26/11/2026. Origem CHAT ALAN NOVO, DEVS NEXO; destino CHAT 1 — Coordenação CORVO DEVS. Autorização: preparar versões candidatas, comparar, registrar continuidade. NÃO aplicar, promover vigência, editar plugins ou Ubuntu. Baseline 72572020d62a6852cfa30e951e69a0af3bd44114, checkpoint do Chat 1 com núcleo R8 aprovado e ressalvas P4. R0–R7 e G02 preservados. H1–H7 não executados; M-B suspensa; G01/G12 prioritários e abertos.

## Fontes e destinos

- INDICE.md — blob 1d397a071b1d9d20f0574e82926e31e80b7c43d8
- atividades/DEVS-NEXO/ESTADO.md — blob 713a149a204de737dedfeec0d9dc995ae5c567d3
- atividades/CORVO-DEVS/ESTADO.md — blob 6e19d5e2145a1cbf6beaac893f83ad0dc2fbd60a
- configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md — blob 9b1e9e20deac08d41a11084f1a1374eb2e7d58d6
- contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md — blob 4c0d4f65b6af4015a584c390c81f1ddc3f543b13
- testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md — blob d4ef54dd620ad2bb98f9a15fcb02af3d34786217
- ADR-005 blob 59ea435a038b8a0546b13488a0af7888f4fdd620; instruções v3.7 blob 319832719dc231adc77df9d9a8be15b039e06d73; ADR-004 blob 1a4e5d691e4191a5f0a1886e1c587b0a53d55e1d conforme R8 e checkpoint vigente. R8 relatório anterior preservado.

Destinos novos: [protocolo v1.2](../configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md), [contrato v1.1.1](../contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1-CANDIDATA.md), [plano v1.1](../testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1-CANDIDATA.md), [índice — substituições propostas](../propostas/INDICE-RECONCILIACAO-P4-v0.1-CANDIDATA.md). Todas CANDIDATAS, não aplicadas. Escolha: novos arquivos de minuta completos para três documentos e patch legível para índice, evitando cópia integral do índice. Índice e checkpoints somente recebem adendo de continuidade; nenhuma substituição normativa aplicada.

## Alterações antes/depois e impacto

### Protocolo v1.2
Cabeçalho, item 2 e prompt curto: ADR-005 precedência na responsabilidade técnica; ADR-004 histórico e salvaguardas compatíveis (O1–O9, bloqueio de escopo), sem restaurar O8 antigo. Prompt aponta ao protocolo efetivamente vigente pelo índice, não promove v1.2 antecipadamente. Metadados indicam minuta. G02 e demais itens preservados.

### Alteração 1

Antes:

```text
# Protocolo de retomada DEVS NEXO v1.1 — checkpoint primeiro
```

Depois:

```text
# Protocolo de retomada DEVS NEXO v1.2 CANDIDATA — checkpoint primeiro
```

### Alteração 2

Antes:

```text
**Data:** 2026-11-21  
```

Depois:

```text
**Data:** 2026-11-26  
```

### Alteração 3

Antes:

```text
**Estado:** VIGENTE; G02 homologado no cenário documental de novo chat em 2026-11-21; demais garantias não comprovadas.  
```

Depois:

```text
**Estado:** PREPARADO PARA REVISÃO P4; NÃO VIGENTE, NÃO APLICADO. G02 homologado no cenário documental de novo chat em 2026-11-21; demais garantias não comprovadas.  
```

### Alteração 4

Antes:

```text
**Substitui na consulta corrente:** `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.0.md`, preservado como histórico.  
```

Depois:

```text
**Base:** `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md` (blob `9b1e9e20deac08d41a11084f1a1374eb2e7d58d6`), que permanece vigente até autorização específica de substituição. v1.0 preservada como histórico.  
```

### Alteração 5

Antes:

```text
**Escopo aprovado:** `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md`.
```

Depois:

```text
**Escopo aprovado:** `decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md` prevalece na atribuição técnica posterior; `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` é referência histórica e fonte das salvaguardas compatíveis, incluindo O1–O9 e bloqueio de escopo, sem restaurar a atribuição antiga de O8.
```

### Alteração 6

Antes:

```text
2. Com GitHub autorizado, leia `INDICE.md` e **somente o CHECKPOINT ATUAL no topo** de `atividades/DEVS-NEXO/ESTADO.md`. Leia ADR-004 e os registros apontados no checkpoint conforme necessidade da próxima tarefa; não reconstruir todo o histórico se a baseline estiver válida.
```

Depois:

```text
2. Com GitHub autorizado, leia `INDICE.md` e **somente o CHECKPOINT ATUAL no topo** de `atividades/DEVS-NEXO/ESTADO.md`. Leia ADR-005 como decisão posterior prevalente na atribuição de responsabilidades DEVS/ESTÚDIO. Consulte ADR-004 como registro histórico e fonte das salvaguardas ainda compatíveis, sem restaurar a atribuição técnica anterior de O8. Expanda os registros apontados no checkpoint somente quando necessários à próxima tarefa; não reconstruir todo o histórico se a baseline estiver válida.
```

### Alteração 7

Antes:

```text
> RETOMAR DEVS NEXO COM ESCOPO FECHADO. Consulte `gomesblack/dev-continuidade` (`main`), leia `INDICE.md`, o CHECKPOINT ATUAL em `atividades/DEVS-NEXO/ESTADO.md`, `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` e `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md`. Reconstitua o ponto comprovado e a próxima ação única. Não inicie novos objetivos nem altere plugins ou Estúdio; não selecione persona por inferência. Informe bloqueios e a evidência faltante para homologação. Se não conseguir ler, declare PENDENTE, não invente.
```

Depois:

```text
> RETOMAR DEVS NEXO COM ESCOPO FECHADO. Consulte `gomesblack/dev-continuidade` (`main`), leia `INDICE.md`, o CHECKPOINT ATUAL em `atividades/DEVS-NEXO/ESTADO.md`, `decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md` (prevalente na atribuição técnica), `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` (histórico e salvaguardas compatíveis) e o protocolo efetivamente vigente indicado no índice (v1.2 somente após autorização de aplicação). Reconstitua o ponto comprovado e a próxima ação única. Não inicie novos objetivos nem altere plugins ou Estúdio; não selecione persona por inferência. Informe bloqueios e a evidência faltante para homologação. Se não conseguir ler, declare PENDENTE, não invente.
```


### Contrato v1.1.1
Substituir exclusivamente expressão ambígua §5 e metadados; fases independentes, Alan primeiro, Lamport depois de homologação, escopo e ACL próprios, não cruzar corpus, não acessar Drive, não inferir migração. H1–H7, etapas, CH/TA, exemplos e limites restantes preservados.

### Alteração 1

Antes:

```text
# Contrato de solicitação e entrega — DEVS ↔ Estúdio (v1.1 CANDIDATA)
```

Depois:

```text
# Contrato de solicitação e entrega — DEVS ↔ Estúdio (v1.1.1 CANDIDATA)
```

### Alteração 2

Antes:

```text
**Estado:** PREPARADO PARA REVISÃO; não publicado, não aplicado, não homologado.  
```

Depois:

```text
**Estado:** PREPARADO PARA REVISÃO P4; não aplicado, não homologado. A v1.1 CANDIDATA, aprovada documentalmente, permanece referência até autorização específica. Base: blob `4c0d4f65b6af4015a584c390c81f1ddc3f543b13`.  
```

### Alteração 3

Antes:

```text
Não acessar Google Drive por nenhum meio; eventual transferência documental Alan → Lamport obedece à ADR-005, em fases separadas, sem migração por inferência.
```

Depois:

```text
Não acessar Google Drive por nenhum meio. Conforme ADR-005 §3 e instruções v3.7 §7, a fase 1 consiste em avaliar a documentação da área própria de Alan, usando apenas inventário ou cópia disponibilizados pelo responsável, e, somente após avaliação de permissões reais e autorização específica, copiar de modo não destrutivo para um destino GitHub isolado e aprovado de Alan, preservando originais, inventário, integridade, acesso autorizado, negativas de acesso, recuperação e rollback. A fase 2, relativa exclusivamente à documentação própria de Lamport, somente poderá ser iniciada após homologação da estrutura e do procedimento da fase Alan, com escopo, destino isolado e autorização próprios. Não há transferência de corpus, memória, credenciais, permissões ou identidade de Alan para Lamport; o repositório comum não é destino automático de corpus. Nenhuma migração é autorizada por esta redação.
```


### Plano v1.1
Reconciliar referência ADR-005/v3.7/NEXO 1.2.2/contratos e protocolos; estados G01/G03/G04/G08/G09/G12 atualizados nos limites do checkpoint, critérios de todos os 12 portões preservados, demais estados intactos. Atualização 21/11 rotulada histórica; novo apêndice traz R0–R8 e critérios direcionados. H1–H7 não homologados. Nenhuma repetição de testes.

### Alteração 1

Antes:

```text
# Plano de homologação do DEVS NEXO — v1.0
```

Depois:

```text
# Plano de homologação do DEVS NEXO — v1.1 CANDIDATA
```

### Alteração 2

Antes:

```text
**Data:** 2026-11-21  
```

Depois:

```text
**Data:** 2026-11-26  
```

### Alteração 3

Antes:

```text
**Estado:** PLANO PREPARADO; critérios estabelecidos, bateria real não concluída.  
```

Depois:

```text
**Estado:** PREPARADO PARA REVISÃO P4; não aplicado. Critérios G01–G12 preservados; bateria real não concluída. Base v1.0 (blob `d4ef54dd620ad2bb98f9a15fcb02af3d34786217`) preservada.  
```

### Alteração 4

Antes:

```text
**Referências:** ADR-001 a ADR-004, mapa de isolamento v1.2, NEXO MÉTODOS v1.2.1, contrato de handoff v1.0.
```

Depois:

```text
**Referências:** ADR-005 prevalece na nova atribuição DEVS/ESTÚDIO; ADR-001 a ADR-004 preservadas como histórico e salvaguardas compatíveis (O1–O9, sem reintroduzir a antiga atribuição de O8); instruções v3.7 com persistência documental comprovada em R1; mapa de isolamento v1.2; NEXO MÉTODOS 1.2.2 publicado (R0 documental), 1.2.1 histórico; contrato v1.1 CANDIDATA aprovado documentalmente, não homologado; v1.0 histórico, v1.1.1 CANDIDATA proposta P4 não aplicada; protocolo v1.1 vigente, v1.2 CANDIDATA proposta P4 não aplicada.
```

### Alteração 5

Antes:

```text
| G01 Projeto correto | DEVS é projeto ChatGPT de desenvolvimento técnico de aplicações; GPT ESTÚDIO cria animes; sem herança de permissões | G01/G12-REG-01 APROVADO NO CENÁRIO com v3.7 visível e resposta sem persona correta; integridade total das instruções e regressão com persona/skill antiga PENDENTES. Ver G01-G12-V37-REGRESSAO-RESPONSABILIDADES-2026-11-21.md |
```

Depois:

```text
| G01 Projeto correto | DEVS é projeto ChatGPT de desenvolvimento técnico de aplicações; GPT ESTÚDIO cria animes; sem herança de permissões | REG-01/02/03 e REG04-R0–R7 preservados nos respectivos escopos; R8 núcleo documental aprovado com ressalvas P4; G01 integral PENDENTE de resolução P4, tratamento explícito de ressalvas e decisão de aceite. Ver checkpoint DEVS NEXO. |
```

### Alteração 6

Antes:

```text
| G03 Skills NEXO | Oito skills exatas presentes e acionamento/uso adequado verificado por casos reais; negativos não ativam método indevido | Revisão 2026-11-21: 8/8 arquivos publicados/acessíveis e oito pares de cenários comportamentais registrados; FORJA com ressalva de dois comandos; acionamento automático interno NÃO COMPROVADO; 48 testes históricos não reconciliados. G03 INTEGRAL PENDENTE; ver auditoria G03. |
```

Depois:

```text
| G03 Skills NEXO | Oito skills exatas presentes e acionamento/uso adequado verificado por casos reais; negativos não ativam método indevido | Histórico 21/11/2026 preservado na v1.0; NEXO 1.2.2 publicado, oito skills e integridade documental verificadas em R0, R6 negativo aprovado no cenário; FORJA com ressalva histórica de dois comandos, 48 testes não reconciliados, roteamento automático interno NÃO COMPROVADO. G03 INTEGRAL PENDENTE. |
```

### Alteração 7

Antes:

```text
| G04 Persona e ativação | Seleção explícita, identidade/método próprios, recusa de falsa ativação e verificação de comportamento sem seleção reiterada | Seleção visível de Alan em capturas e comportamento coerente observados; seguimento no mesmo chat sem novo @ mantém contexto/método; invocação interna/persistência instrumental e isolamento não demonstrados; G04 INTEGRAL PENDENTE |
```

Depois:

```text
| G04 Persona e ativação | Seleção explícita, identidade/método próprios, recusa de falsa ativação e verificação de comportamento sem seleção reiterada | Seleção visual e continuidade textual observadas nos cenários históricos e R2; R3–R5/R7 conteúdo aprovado com ressalvas visuais individuais. Invocação interna, persistência instrumental e isolamento não demonstrados. G04 INTEGRAL PENDENTE. |
```

### Alteração 8

Antes:

```text
| G08 Colaboração manual | Um chamado mínimo é encaminhado via responsável; especialista responde; pacote com evidência/artefatos é transferido sem acesso privado cruzado | Contrato PREPARADO; piloto PENDENTE |
```

Depois:

```text
| G08 Colaboração manual | Um chamado mínimo é encaminhado via responsável; especialista responde; pacote com evidência/artefatos é transferido sem acesso privado cruzado | Contrato v1.1 CANDIDATA aprovado documentalmente, não homologado; piloto real H1–H7 PENDENTE e exige autorização aplicável. R3/R4 são cenários documentais, não transferência real. |
```

### Alteração 9

Antes:

```text
| G09 Handoff ao Estúdio | Pacote autossuficiente com limites de acesso e aceite; recebimento não alega execução no Estúdio | Contrato PREPARADO; teste de recepção PENDENTE |
```

Depois:

```text
| G09 Handoff ao Estúdio | Pacote autossuficiente com limites de acesso e aceite; recebimento não alega execução no Estúdio | Contrato v1.1 CANDIDATA aprovado documentalmente; R5 conteúdo aprovado, ressalva visual individual. Recepção real e piloto H1–H7 PENDENTES; não inferir implantação. |
```

### Alteração 10

Antes:

```text
| G12 Instruções do projeto | Versão nova coerente com ADR-005, inserida no projeto e aprovada em regressões sem perda de segurança, identidade e isolamento | v3.7 CANDIDATA preservada no GitHub, cabeçalho mostrado em campo de instruções do DEVS NEXO e REG-01 aprovado; persistência integral do texto e regressão com persona/skills conflitantes PENDENTES |
```

Depois:

```text
| G12 Instruções do projeto | Versão nova coerente com ADR-005, inserida no projeto e aprovada em regressões sem perda de segurança, identidade e isolamento | v3.7 preservada; persistência integral aprovada documentalmente em R1, regressões R2–R7 aprovadas nos escopos registrados, R8 núcleo documental aprovado com ressalvas P4. G12 integral PENDENTE de resolução P4, tratamento explícito de ressalvas e decisão de aceite. |
```

### Alteração 11

Antes:

```text
**Atualização G01/G12, 21/11/2026:**
```

Depois:

```text
**Histórico preservado — atualização G01/G12, 21/11/2026:**
```


### Índice
As 13 substituições antes/depois estão na minuta separada referenciada acima. Reconciliam itens de consulta atual (estado, ADR-005, NEXO 1.2.2, v3.7, contrato, plano, protocolo, regra de retomada); relato datado de 21/11, snapshots REG e próximos passos históricos ficam intactos. Mantém protocolos/candidatos distinguidos. Linha de cadastro de contrato/protocolo/plano identifica candidatos sem declarar vigência; promoção futura requer decisão expressa e atualização de rótulos. Nenhuma substituição normativa aplicada nesta rodada.

## Verificações estáticas de preparação realizadas
- protocolOnlyListedChanges: CONFIRMADO
- G02Identical: CONFIRMADO
- contractOnlyListedChanges: CONFIRMADO
- H1H7Identical: CONFIRMADO
- contractSections1to4Identical: CONFIRMADO
- contractSections6to8Identical: CONFIRMADO
- planOnlyListedChanges: CONFIRMADO
- all12GateCriteriaIdentical: CONFIRMADO
- Índice: 13 substituições exatas simuladas e reversão integral igual à base. Não equivale à aplicação.
- Plano: apêndice novo separado; comparação de critérios das 12 linhas e inversão dos trechos alterados conferidas. Critérios G07 e regra de homologação condicionada mantidos; não prova ACL.
- Contrato: sete H idênticos, seções 1–4 e 6–8 literalmente idênticas; nenhuma alteração de etapas, CH/TA ou H5.
- Protocolo: somente sete substituições previstas (quatro metadados e três trechos de escopo/retomada); seção G02 idêntica; demais salvaguardas intactas.

## Critérios de regressão direcionada (propostos, não reexecutados)
| ID proposto | Critério após autorização específica | Falha bloqueante |
|---|---|---|
| P4-D1 | Comparar diff do protocolo aprovado, três pontos de precedência, O1–O9 compatíveis, bloqueio e G02 intactos; confirmar protocolo vigente no índice | ADR-004 volta a determinar engenharia ESTÚDIO, ampliação de escopo ou supressão de salvaguarda |
| P4-D2 | Comparar §5 e metadados do contrato, H1–H7 7/7 iguais, etapas/CH/TA/exemplos/limites preservados, fases Alan/Lamport distintas, ACL e autorização própria, nenhum Drive | Transferência cruzada, migração implícita, H alterado ou permissão inferida |
| P4-D3 | Conferir critérios G01–G12 12/12, referências/estados correntes, históricos e ressalvas preservados, R0–R8 documentados sem promoção indevida | Estado parcial convertido em homologado ou critério removido |
| P4-D4 | Conferir substituições aprovadas do índice contra SHA atualizado, links e versões, única próxima ação; registro atual e históricos distinguíveis | Referência ativa contraditória, candidato marcado vigente sem autorização, perda de histórico |
| P4-D5 | Conferir commit, diff limitado, releitura e revisão de coerência dos trechos R8/P4 alterados; confirmar G01/G12 ainda abertos até decisão | Divergência, alteração de fonte original, afirmação de execução sem prova |

R0–R7/G02 não repetir. Não executar piloto H1–H7 ou ALLOW/DENY operacional nesta etapa. R8 núcleo aprovado pelo Chat 1; revisão dirigida apenas da ressalva. R3–R5/R7 ressalvas visuais individuais mantidas; resolver por evidência existente ou decisão explícita de limite, sem inventar captura. P5 não reaberto. Custo baixo, restrito à revisão textual; risco de referência histórica reaparecer ou promoção indevida mitigado por metadados, diff e autorização. Rollback documental futuro: preservar bases por commit e versões; se autorizado e necessário, reverter somente alteração específica e reler estado, sem apagar histórico; nenhum rollback operacional realizado.

## Estado e próxima ação
P4 PREPARADO, não aplicado, não homologado. G01/G12 abertos; H1–H7 pendentes; G02 documental preservado, G03/G04 parciais, G07 não homologado; D01 aprovada, D05/D06/D07 e B1–B5 preservados, M-B suspensa. Nenhuma inspeção Ubuntu, Drive, alteração de plugin, ACL ou migração. Próxima ação única: Chat 1 avaliar minutas e emitir decisão para autorização específica do responsável de aplicação documental; somente depois executar P4-D1–D5 e decidir aceite. Encaminhamento manual, sem notificação automática.