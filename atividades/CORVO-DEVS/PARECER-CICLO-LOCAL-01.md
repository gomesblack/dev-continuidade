# Parecer do Chat 4 para a Coordenação Geral e o Gemini — 05/12/2026

## Decisão solicitada

Adotar um único ciclo local, manualmente invocado na entrada do driver existente, para uma tarefa sintética de verificação de arquivo. O operador entrega objetivo e referência uma vez e recebe resultado verificável. O ponto exato de acoplamento depende da leitura estática da versão local em uso. Parecer preliminar baseado no checkpoint 90b2c024f2cd8e5486acc105e1de265c9b091dfb e no inventário M-B, sem execução do driver.

## Capacidades e limites da evidência

- Entrada e ferramentas. M-B registrou app.mjs, dez módulos locais referenciados, integração com Ollama, módulos mail e host sintético. O registro não identifica um despachante genérico homologado. O gateway e os módulos do Guardião observados fora do driver são antecedentes, não prova de estarem carregados ou autorizados nesta aplicação.
- Executor e identidade. A revisão B2 registrou um mail-local-executor experimental com suporte a assinatura e regras de acesso a arquivos de chave. O host distingue cookie de origem de identidade individual. O candidato de bancada COR-MAIL não habilita execução produtiva, navegação ou delegação de autoridade ao modelo.
- Ollama. O ensaio Q3 demonstrou inferência real CPU com corvo-q3:experiment; a resposta à pergunta de teste foi incorreta. Para qwen3.5:4b, o piloto demonstrou leitura do armazenamento e visibilidade via API em isolamento. A capacidade de devolver um plano utilizável no driver segue pendente.
- Persistência. Há SQLite e evidência de releitura em bancada; a recuperação gravou o estado de falha. O banco produtivo não foi aberto. Memória versionada por especialista permanece requisito; nenhum procedimento deste piloto será promovido a memória geral.
- Restrições. Manter os quatro Corvos e seus escopos, MARCO 01, G07/D07, B2, B5-E03, Grupo II, MAIL_VERIFIED_AUTHORITY_REQUIRED e aceites anteriores. Drive, e-mail, navegação autenticada, alteração de ACL e Q4–Q7 fora desta etapa.

## Reconciliação CH-0000-PING

Entrada GitHub → Ubuntu comprovada no commit c652d02e5deb5d769ebae226d7ed851644b38e93. A V1 reservou a chave sem resultado; o envio ficou indeterminado. Na recuperação única o sandbox retornou 1 antes do registro de início do worker e do envio previsto no controlador. SQLite releu a falha. Causa específica indeterminada. A evidência autenticada, SHA-256 4518288061917e80279fbd371f73f31e4fad912456e4baa81f69df4e86f356e1, foi publicada em gomesblack/corvo-canal, commit ddfdc33207fd26a36adb95f3d85a6f1df92ea8cc. Tentativas encerradas. Retorno documental demonstrado; ciclo de inferência e homologação conjunta pendentes.

## Menor incremento proposto

Após autorização própria, reutilizar a entrada, o cliente Ollama e a fronteira de execução que a inspeção local confirmar. Se a entrada exigir iniciar o stack produtivo ou abrir seu banco, usar o ponto de composição isolado já existente, caso demonstrado. Sem fronteira disponível, voltar à Coordenação antes de implementar. Sem daemon, API externa, novo agente ou shell livre.

Tarefa demonstradora nova: verificar se uma amostra de texto sintética corresponde ao hash esperado. Uma pessoa delega uma vez. O driver associa identificador único, especialista, objetivo e amostra permitida. O modelo propõe uma operação estruturada; um validador externo decide se o plano cabe na autorização. A única ferramenta admitida calcula o SHA-256 da amostra fixa em leitura. O verificador compara o resultado com uma referência independente. Se o plano for inválido, devolver o motivo ao modelo para uma única correção antes de qualquer efeito. Em divergência do conteúdo, registrar divergência sem alterar a amostra. Registrar fases, duração, retorno e resultado em armazenamento exclusivo da bancada. Reaproveitar SQLite isolado quando houver interface adequada. A resposta ao operador contém a evidência.

## Critérios de aceite e rollback

1. Uma delegação, sem repasse manual intermediário; obter plano válido, execução única e resultado correto sobre amostra conhecida. Registrar tarefa, especialista, capacidade, resultado verificável e fases duráveis.
2. Plano com operação ou alvo externo é recusado antes da leitura. Uma reformulação segura pode avançar; segunda proposta inválida encerra a tarefa. A permissão é externa ao modelo e estrita ao alvo.
3. Duplicata e retomada após interrupção não repetem efeito; estado incerto permanece bloqueado. Confirmar que produção, credenciais, memória dos demais especialistas e arquivos do driver permaneceram intactos durante o ensaio. Negativas específicas do piloto não homologam G07.
4. Rollback: retirar a entrada experimental de uso e voltar à versão de referência com os artefatos da bancada preservados. Testar o ponto de entrada anterior sem abrir o banco produtivo. Se houver dependência de migração ou privilégio novo, suspender e devolver à Coordenação.

Falta apenas a fotografia estática atual dos módulos diretamente usados pelo driver para recomendar o ponto de integração por arquivo e símbolo. Nenhuma autorização nova de implementação ou execução decorre deste parecer.

## Conclusão da avaliação focal após leitura no Ubuntu

A coleta estática do operador leu dez módulos no total, incluindo src/app.mjs. A expressão de seleção cobriu a entrada e imports locais diretos elegíveis. O total não é inventário completo do driver nem evidência de módulo removido em relação ao levantamento histórico. Os identificadores abaixo são prefixos SHA-256 de 16 caracteres.

| Módulo em src/ | Prefixo | Símbolo observado e decisão |
|---|---|---|
| app.mjs | 63b1dd774ade9375 | createApp, linha 27. Ponto de composição a examinar. A coleta não mostrou parâmetros nem efeitos de inicialização. |
| lab-adapters.mjs | 11c0766e64555380 | Candidato para o adaptador de leitura da amostra. Contrato de chamada a confirmar. |
| ollama-runner.mjs | 1ae0a8a654c572cb | OllamaLabRunner, linha 30, e localOllamaTransport, linha 11. Priorizar esse par para a etapa de planejamento. |
| anime-worker.mjs | ec5c54e6f49cb55f | TaskSource, linha 29. Reutilizar apenas se o contrato aceitar uma tarefa sintética sem dependência do domínio anime. |
| drive-worker.mjs | 96b091319030d66b | Nome de módulo local identificado. Drive permanece excluído. |
| corpus-store.mjs | d326e75136302365 | CorpusStore, linha 4. Não requerer corpus nem memória de especialistas na primeira tarefa. |
| mail-durable.mjs | 2298d2e0f7401910 | append, linha 137. Sem evidência de que seja diário genérico de tarefas. |
| mail-http.mjs | 51392bc89778bcfa | createMailHttpRouter, linha 10. Não encaminhar a demonstração pelo correio. |
| mail-verified-service.mjs | 089d8f493bd69918 | Presença estática identificada. Preservar bloqueios de autoridade. |
| mail-production-authority.mjs | c1aeb9ab7d83d116 | Autoridade produtiva fora da bancada. |

Recomendação ao Chat 1 e ao Gemini: revisar o piloto sintético descrito acima com composição de bancada. Antes de importar ou chamar createApp, examinar estaticamente seu corpo, imports transitivos pertinentes e valores padrão para identificar inicialização de banco, correio, corpus, Drive e rede. Confirmar as assinaturas de TaskSource, dos adaptadores e do runner. Se a composição acionar produção, compor somente as dependências de bancada já existentes que passarem nessa revisão. Permissão e verificação do hash ficam fora do modelo. A linha de base para rollback é a revisão efetivamente encontrada antes de qualquer mudança futura. A avaliação atual encerra com proposta para deliberação. Implementação, execução e aceite funcional continuam pendentes.
