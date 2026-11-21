# ADR-005 — Nova atribuição DEVS/ESTÚDIO e estratégia de migração documental

**Data:** 2026-11-21
**Decisão estratégica:** definida expressamente pelo responsável nesta conversa.
**Estado da implementação:** DOCUMENTO PREPARADO; instruções ativas, plugins, permissões e migrações NÃO alterados.
**Compatibilidade:** revisão posterior à ADR-001, ADR-004 e instruções DEVS v3.6; documentos anteriores preservados historicamente.

## 1. Justificativa e evidência
O teste A/B FTS5 de G03/G04 mostrou que a resposta sem persona ainda declara que o DEVS apenas orienta e que a implementação pertence ao projeto GPT ESTÚDIO. Essa é a repartição escrita na v3.6, ADR-001, ADR-004, NEXO ARQUITETURA, contrato H1–H7 e fontes auxiliares. O responsável decidiu posteriormente substituir essa distribuição.

## 2. Decisão de finalidade
- **DEVS NEXO (projeto ChatGPT):** desenvolvimento técnico da aplicação local existente do Estúdio e futuras aplicações, com especialistas efetivamente selecionados, assistência à implementação autorizada, verificação e continuidade.
- **ESTÚDIO (projeto ChatGPT):** criação e produção dos animes e requisitos criativos.
- **Aplicativo Ubuntu:** continua em `/home/gomes/Documentos/Estudio/app/driver`. Não criar duplicata.
- Atribuir desenvolvimento técnico ao DEVS não transfere automaticamente ferramentas, execução, autenticação, arquivos privados ou permissões do Ubuntu.

## 3. Migração documental em duas fases
**Fase 1, Alan:** comparar a área isolada de documentos do Alan no Drive com a estrutura GitHub em construção ANTES de decidir organização. Avaliar inventário, taxonomia, origem e versão dos arquivos, links, privacidade, facilidade de atualização, recuperação, reversibilidade e mecanismos de autorização efetivos. Não acessar Google Drive pelo DEVS; usar cópias ou listagens trazidas pelo responsável. Preservar originais, planejar cópia sem apagamento, verificar integridade, recuperação, acesso autorizado e negativa de acesso antes de homologar. O repositório `gomesblack/dev-continuidade` permanece dedicado à continuidade documental e não é destino automático de corpus ou dados de especialista.
**Fase 2, Lamport:** somente após homologação da estrutura e do procedimento do Alan, com escopo e permissão próprios. Pastas compartilhadas não garantem ACL; usar separação real e teste de negativas.

## 4. Documentos afetados e execução controlada
- v3.6, ADR-001/004, ADR-002/003 e contrato de handoff ficam preservados; suas atribuições técnicas antigas deverão ser reconciliadas, sem descartar salvaguardas.
- Preparar `configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt`. A versão é proposta e NÃO prova aplicação nas configurações ChatGPT.
- Revisar posteriormente NEXO ARQUITETURA, TRANSFERÊNCIA, mapa de isolamento, protocolo de retomada e plano G01–G12, cada um com comparação de escopo e regressão.
- Manter G02 homologado documentalmente e G03/G04 parcialmente comprovados; nenhum teste comportamental prova logs internos de skill.
- Não iniciar migração, projeto paralelo, acesso ao Drive, mudanças produtivas ou modificação de plugin como consequência automática desta ADR.

## 5. Aceite mínimo
1. Instruções ativas do DEVS aplicadas com a nova divisão e resposta de regressão que não atribua implementação ao projeto GPT ESTÚDIO.
2. Fronteiras de persona e NEXO mantidas, sem falsa ativação nem mistura de corpus.
3. Execução no Ubuntu somente quando autorizada e comprovada, sem permissões herdadas.
4. Comparação de estruturas e ACL comprovadas antes de qualquer cópia privativa; Alan antes de Lamport.
5. Releitura GitHub, commit e evidências após cada registro; histórico preservado.

**Próxima ação:** revisar a versão candidata v3.7 com a configuração real do projeto e preparar teste G01/G12 antes de sua aplicação. Ainda não alterar automaticamente a configuração ativa.
