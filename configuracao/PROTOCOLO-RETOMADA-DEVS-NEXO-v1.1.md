# Protocolo de retomada DEVS NEXO v1.1 — checkpoint primeiro

**Data:** 2026-11-21  
**Estado:** VIGENTE; G02 homologado no cenário documental de novo chat em 2026-11-21; demais garantias não comprovadas.  
**Substitui na consulta corrente:** `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.0.md`, preservado como histórico.  
**Escopo aprovado:** `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md`.

## Como retomar sem perder o escopo

1. Abra novo chat **DENTRO do projeto ChatGPT DEVS NEXO**, inicialmente sem selecionar plugin de persona. DEVS é PROJETO; NEXO MÉTODOS é plugin auxiliar; Alan, Lamport etc. são especialistas separados.
2. Com GitHub autorizado, leia `INDICE.md` e **somente o CHECKPOINT ATUAL no topo** de `atividades/DEVS-NEXO/ESTADO.md`. Leia ADR-004 e os registros apontados no checkpoint conforme necessidade da próxima tarefa; não reconstruir todo o histórico se a baseline estiver válida.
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

> RETOMAR DEVS NEXO COM ESCOPO FECHADO. Consulte `gomesblack/dev-continuidade` (`main`), leia `INDICE.md`, o CHECKPOINT ATUAL em `atividades/DEVS-NEXO/ESTADO.md`, `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` e `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md`. Reconstitua o ponto comprovado e a próxima ação única. Não inicie novos objetivos nem altere plugins ou Estúdio; não selecione persona por inferência. Informe bloqueios e a evidência faltante para homologação. Se não conseguir ler, declare PENDENTE, não invente.
