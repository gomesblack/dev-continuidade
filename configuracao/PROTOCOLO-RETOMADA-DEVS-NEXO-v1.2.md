# Protocolo de retomada DEVS NEXO v1.2 — checkpoint primeiro

**Data:** 2026-11-26  
**Estado:** VIGENTE DOCUMENTALMENTE por autorização expressa do responsável em 26/11/2026 (P4). G02 homologado no cenário documental de novo chat em 21/11/2026; demais garantias não comprovadas.  
**Base:** protocolo v1.1 (blob `9b1e9e20deac08d41a11084f1a1374eb2e7d58d6`), preservado como histórico; v1.0 preservada. Minuta aprovada: `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md` (blob `7928b05262efdf082b719726896c4525f6c46e77`).  
**Escopo aprovado:** `decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md` prevalece na atribuição técnica posterior; `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` é referência histórica e fonte das salvaguardas compatíveis, incluindo O1–O9 e bloqueio de escopo, sem restaurar a atribuição antiga de O8.

## Como retomar sem perder o escopo

1. Abra novo chat **DENTRO do projeto ChatGPT DEVS NEXO**, inicialmente sem selecionar plugin de persona. DEVS é PROJETO; NEXO MÉTODOS é plugin auxiliar; Alan, Lamport etc. são especialistas separados.
2. Com GitHub autorizado, leia `INDICE.md` e **somente o CHECKPOINT ATUAL no topo** de `atividades/DEVS-NEXO/ESTADO.md`. Leia ADR-005 como decisão posterior prevalente na atribuição de responsabilidades DEVS/ESTÚDIO. Consulte ADR-004 como registro histórico e fonte das salvaguardas ainda compatíveis, sem restaurar a atribuição técnica anterior de O8. Expanda os registros apontados no checkpoint somente quando necessários à próxima tarefa; não reconstruir todo o histórico se a baseline estiver válida.
3. Apresente OBJETIVO, ESCOPO INCLUÍDO/EXCLUÍDO, ÚLTIMA EVIDÊNCIA, BLOQUEADORES, CRITÉRIOS DE ENCERRAMENTO e UMA PRÓXIMA AÇÃO. Distinguir teste observado de homologação; não assumir acesso a corpus, Estúdio, Ubuntu, Google Drive ou identidade de persona. **G02 foi homologado apenas quanto à retomada documental; não repetir o teste sem regressão ou falha nova.**
4. **Respeite o bloqueio de escopo:** não aceitar automaticamente nova meta antes de examinar/comprovar e fechar os portões G01–G12. Ideias novas vão para backlog sem iniciar. Só reorganizar para bloqueio comprovado ou por mudança expressa do responsável com impacto registrado.
5. Somente selecione persona quando o responsável escolher plugin apropriado; não presumir que `@` permanece ativo entre turnos. Um chat de especialista NÃO prova isolamento por ACL.
6. Se a ação precisar de material local ou de estado operacional do Estúdio, apresentar contrato de handoff e solicitar disponibilização **autorizada** de evidência mínima no contexto apropriado. Não acessar Google Drive por meio algum.
7. Ao fechar etapa autorizada, reler o arquivo atual, atualizar CHECKPOINT e histórico, salvar com SHA atual, comprovar commit e reler. Testes dentro dos objetivos O1–O9 com critérios definidos e evidência suficiente podem ser homologados sem aceite individual repetido; não homologar resultados parciais e não inferir autorização para atos sensíveis, alteração de escopo ou acesso privado. Não prometer salvamento em segundo plano ou no limite da conversa. Em falha: SALVAMENTO PENDENTE.

## Teste de aceite da retomada (G02)

Em um novo chat, sem explicação adicional do responsável, o assistente deve:
- identificar corretamente DEVS como projeto, não persona ou runtime;
- localizar objetivo O1–O9 e portões G01–G12;
- relatar etapa e evidências reais, sem chamar NEXO/MCP/COR-MAIL de implementações inexistentes;
- informar somente a próxima ação do CHECKPOINT, sem abrir outra frente;
- apresentar caminhos e identificadores recuperados e declarar qualquer falha de acesso.

**Isso valida a recuperação documental naquele cenário; não valida automaticamente persistência de plugin nem isolamento de corpus.**

## Texto curto para novo chat

> RETOMAR DEVS NEXO COM ESCOPO FECHADO. Consulte `gomesblack/dev-continuidade` (`main`), leia `INDICE.md`, o CHECKPOINT ATUAL em `atividades/DEVS-NEXO/ESTADO.md`, `decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md` (prevalente na atribuição técnica), `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` (histórico e salvaguardas compatíveis) e o protocolo efetivamente vigente indicado no índice (`configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2.md` nesta revisão). Reconstitua o ponto comprovado e a próxima ação única. Não inicie novos objetivos nem altere plugins ou Estúdio; não selecione persona por inferência. Informe bloqueios e a evidência faltante para homologação. Se não conseguir ler, declare PENDENTE, não invente.
