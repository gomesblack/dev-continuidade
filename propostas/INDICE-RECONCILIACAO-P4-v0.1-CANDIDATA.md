# Reconciliação candidata do INDICE.md — P4 v0.1

Data 26/11/2026. PREPARADO, NÃO APLICADO. Base 72572020d62a6852cfa30e951e69a0af3bd44114, blob 1d397a071b1d9d20f0574e82926e31e80b7c43d8. Não substituir o índice vigente nesta rodada. Esta minuta é uma lista de substituições exatas, não duplicação integral do índice. Após autorização específica, reler índice então vigente, reconciliar novas contribuições, aplicar apenas as substituições aprovadas que ainda se mostrem necessárias; atualizar referências de versões conforme decisão real de promoção, sem declarar candidatos vigentes antecipadamente. Se a linha tiver mudado, reavaliar em vez de sobrescrever. As seções datadas e os relatos de testes históricos permanecem históricos; não reescrever fatos. Cabeçalho prioritário e checkpoint atual prevalecem sobre próximas ações antigas. A adição de registro de continuidade desta rodada ao topo não aplica estas substituições.

### Alteração 1

Antes:

```text
**[Checkpoint atual — Chat 1, parecer dos Chats 2 e 3](atividades/CORVO-DEVS/ESTADO.md).** PROPOSTA — NÃO HOMOLOGADA. D01 aprovada; M-B documental parcial recebida, avanço local suspenso para preservar G01/G12; D05/D06/D07 bloqueiam implantação. Próxima ação: seguir o checkpoint G01/G12 acima; parecer R2 com lacuna documental, R3–R8 pendentes. Registro separado das prioridades operacionais históricas abaixo; não altera G01/G12 nem autoriza implantação.
```

Depois:

```text
**[Checkpoint atual — Chat 1, parecer dos Chats 2 e 3](atividades/CORVO-DEVS/ESTADO.md).** PROPOSTA — NÃO HOMOLOGADA. D01 aprovada; M-B documental parcial recebida, avanço local suspenso para preservar G01/G12; D05/D06/D07 bloqueiam implantação. Próxima ação: seguir o checkpoint G01/G12 acima; R0–R8 documentados; ressalvas R3–R5/R7, P4 e decisão G01/G12 pendentes. Registro separado das prioridades operacionais históricas abaixo; não altera G01/G12 nem autoriza implantação.
```

### Alteração 2

Antes:

```text
- **ADR-005 registra a mudança expressa de finalidade:** DEVS desenvolve aplicações, GPT ESTÚDIO produz animes. Instruções v3.7 mostradas na interface e aprovadas em primeiro cenário de regressão; persistência integral e homologação completa ainda pendentes; nenhuma migração ou alteração produtiva concluída. ADR-004 é histórico do escopo original e a homologação G01–G12 ainda demanda revisão.
```

Depois:

```text
- **ADR-005 registra a mudança expressa de finalidade e prevalece na atribuição técnica:** DEVS desenvolve aplicações, GPT ESTÚDIO produz animes. R1 comprovou a persistência integral da v3.7 documentalmente; R0–R8 documentados, ressalvas e P4 pendentes. ADR-004 permanece histórica e fonte de salvaguardas compatíveis. Nenhuma migração ou implantação concluída.
```

### Alteração 3

Antes:

```text
- **Contrato pronto, piloto manual autorizado em 2026-11-21 e ainda não executado/validado:** [handoff manual DEVS ↔ Estúdio](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md); sem integração, MCP, COR-MAIL ou acesso direto ao Estúdio.
```

Depois:

```text
- **Histórico v1.0:** piloto manual autorizado em 21/11/2026, não executado/validado; [contrato v1.0](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md). [v1.1 CANDIDATA](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md) aprovada documentalmente, não homologada; v1.1.1 candidata P4, sem autorização de piloto inferida.
```

### Alteração 4

Antes:

```text
- [G01/G12-REG-04 — auditoria de conflitos NEXO/contrato](testes/G01-G12-REG-04-AUDITORIA-CONFLITOS-NEXO-HANDOFF-2026-11-21.md) — divergências reais de atribuição entre skills ARQUITETURA/TRANSFERÊNCIA, contrato v1.0 e ADR-005; diagnóstico confirmado, correções ainda não aplicadas.
```

Depois:

```text
- [G01/G12-REG-04 — auditoria de conflitos NEXO/contrato](testes/G01-G12-REG-04-AUDITORIA-CONFLITOS-NEXO-HANDOFF-2026-11-21.md) — divergências reais de atribuição entre skills ARQUITETURA/TRANSFERÊNCIA, contrato v1.0 e ADR-005; diagnóstico confirmado, registro histórico do diagnóstico; correções documentais posteriores e R0–R8 no checkpoint atual.
```

### Alteração 5

Antes:

```text
| Finalização e revisão de escopo DEVS NEXO | [ESTADO.md](atividades/DEVS-NEXO/ESTADO.md) | ADR-005 muda finalidade; v3.7 visível na interface e primeiro teste G01/G12 aprovado no cenário; G02 homologado documentalmente; G03/G04 parciais; G01/G12 integrais pendentes |
```

Depois:

```text
| Finalização e revisão de escopo DEVS NEXO | [ESTADO.md](atividades/DEVS-NEXO/ESTADO.md) | ADR-005 prevalece; R1 persistência documental, R0–R8 documentados; G02 documental preservado, G03/G04 parciais, P4 e G01/G12 integrais pendentes. |
```

### Alteração 6

Antes:

```text
- [Instruções DEVS v3.7 — texto candidato, inserção visível na interface](configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt) — incorpora nova divisão DEVS/ESTÚDIO; captura mostra a versão no projeto e o primeiro cenário de regressão foi aprovado, mas integridade total e regressão completa permanecem pendentes.
```

Depois:

```text
- [Instruções DEVS v3.7 — texto candidato, persistência documental conferida](configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt) — R1 aprovado documentalmente; R0–R8 documentados, ressalvas e P4 pendentes; sem prova de runtime/ACL.
```

### Alteração 7

Antes:

```text
- [Plugin privado NEXO MÉTODOS v1.2.1](https://chatgpt.com/plugins/plugins_6b01289ba6888191b5bdea4b68b4f9bc) — ID interno `devs-nexo`, oito skills presentes. Teste de aplicação da skill NEXO VERIFICAÇÃO observado; bateria completa pendente.
```

Depois:

```text
- [Plugin privado NEXO MÉTODOS v1.2.2](https://chatgpt.com/plugins/plugins_6b01289ba6888191b5bdea4b68b4f9bc) — mesmo plugin, oito skills, release publicada e R0 documental verificado. 1.2.1 histórica; roteamento automático e G03 integral pendentes.
```

### Alteração 8

Antes:

```text
- [ADR-005 — desenvolvimento técnico no DEVS, produção de animes no ESTÚDIO e migração controlada Alan → Lamport](decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md) — decisão expressa documentada; implementação pendente.
```

Depois:

```text
- [ADR-005 — desenvolvimento técnico no DEVS, produção de animes no ESTÚDIO e fases documentais independentes: Alan primeiro, Lamport depois](decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md) — decisão expressa prevalente na atribuição técnica; nenhuma migração autorizada por inferência.
```

### Alteração 9

Antes:

```text
- [ADR-004 — Escopo fechado de conclusão DEVS](decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md) — prioridade exclusiva aprovada pelo responsável.
```

Depois:

```text
- [ADR-004 — Escopo fechado de conclusão DEVS](decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md) — prioridade exclusiva aprovada pelo responsável. Referência histórica e salvaguardas compatíveis; ADR-005 prevalece na atribuição técnica posterior.
```

### Alteração 10

Antes:

```text
- [Protocolo de retomada DEVS NEXO v1.1 — VIGENTE](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md) — checkpoint primeiro, escopo fechado e prompt curto. Retomada documental aprovada no cenário G02; testes adicionais de identidade, isolamento e execução permanecem pendentes.
```

Depois:

```text
- [Protocolo de retomada DEVS NEXO v1.1 — VIGENTE](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md) — checkpoint primeiro, escopo fechado e prompt curto. Retomada documental aprovada no cenário G02; testes adicionais de identidade, isolamento e execução permanecem pendentes. Proposta v1.2 CANDIDATA em revisão P4, não vigente até autorização específica: [configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md).
```

### Alteração 11

Antes:

```text
- [Contrato DEVS ↔ Estúdio de solicitação, parecer e handoff v1.0](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md) — preparado, execução do piloto AUTORIZADA em 2026-11-21; testes H1–H7 e recepção por especialista PENDENTES.
```

Depois:

```text
- [Contrato v1.0 — histórico](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md) — piloto autorizado em 21/11/2026, pendente. [v1.1 CANDIDATA](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md) aprovada documentalmente, não homologada; [v1.1.1 CANDIDATA](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1-CANDIDATA.md) proposta P4, não aplicada. H1–H7 pendentes.
```

### Alteração 12

Antes:

```text
- [Plano de homologação G01–G12 v1.0](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md) — resultados e provas requeridas; bateria antiga de 48 cenários ainda precisa ser conferida em sua fonte.
```

Depois:

```text
- [Plano de homologação G01–G12 v1.0](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md) — resultados e provas requeridas; bateria antiga de 48 cenários ainda precisa ser conferida em sua fonte. [Plano v1.1 CANDIDATA](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1-CANDIDATA.md) proposto para reconciliar referências e estados, sem aplicação. Bateria histórica e critérios preservados.
```

### Alteração 13

Antes:

```text
2. Ler este índice, o CHECKPOINT ATUAL no topo do registro principal e ADR-004; expandir referências somente quando necessárias.
```

Depois:

```text
2. Ler este índice, o CHECKPOINT ATUAL no topo do registro principal e ADR-005, prevalente na atribuição técnica. Consultar ADR-004 como histórico e fonte das salvaguardas compatíveis, sem restaurar atribuição antiga de O8; expandir referências somente quando necessárias.
```


Verificação prévia: 13 substituições únicas simuladas sobre a baseline e reversão textual integral idêntica. Não aplicadas ao índice real. Revisão de links e status após decisão expressa.