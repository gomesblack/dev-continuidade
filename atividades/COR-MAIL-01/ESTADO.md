## BLOQUEIO B4 — INSUFICIÊNCIA DA REPRESENTAÇÃO EXISTENTE / SEM ALTERAÇÃO — 28/11/2026

**Estado:** INSPEÇÃO FOCALIZADA CONCLUÍDA; B4 BLOQUEADO ANTES DE ALTERAÇÃO. Política aprovada e mandato operacional continuam válidos, mas o próprio mandato exige interrupção quando representação, proveniência ou vínculo forem insuficientes e proíbe alteração de schema. Nenhum diretório B4 foi criado; nenhum módulo, banco ou schema foi alterado; nenhum SQLite foi aberto.

**Proveniência e integridade:** inspeção local da fonte de leitura `~/.local/state/corvo-devs-labs/COR-MAIL-B1-B3-01/work`. Os quatro SHA-256 conferidos coincidem com a versão B1/B3 aceita: `mail-trusted-host.mjs` a943b478b2a791eeb36c6cf4f993857aecbe3be4655ef3a95dfb2a03537244df; `mail-durable.mjs` ad4084a2f4e5060040c1b8eb64b2188cda78e6611e99d0995aedde445162e035; `mail-access.mjs` a3bfb7dbab5817177a848b71e33bfe66bd73998ca377a5b64267d51082827a51; `mail-auth-schema.mjs` 66292c3d237a096034e470192ef911f88ccb98d6e941cf0cf32583f38a5d9208. Saída de inspeção estática recebida em 28/11/2026: 47 arquivos examinados, 9 mutações SQL literais localizadas, nenhuma gravação em `mail_auth_forward_consents`; gravações de `mail_auth_grants` observadas apenas no fixture Stage 05. Limite: busca estática no escopo examinado, não prova inexistência de serviço administrativo externo ou SQL dinâmico fora dele.

**Evidência técnica:**
- `mail_auth_forward_consents` contém `source_thread_id`, `source_message_id`, `recipient_subject_id`, `authorizing_subject_id`, `active`, `policy_epoch`; PK `(source_message_id,recipient_subject_id)`. Não há ID/revisão persistente individual, vínculo explícito com a concessão de autoridade, escopo/ação independente nem validade temporal na linha.
- `mail_auth_grants` tem PK `(subject_id,action,resource_id)`, `policy_epoch` e `active`, sem identidade/revisão individual ou ligação persistida à concessão derivada.
- Não foi encontrado fluxo de emissão/revogação de consentimento nem mutação de grants no código examinado. O DDL e a tabela de eventos append-only, por si sós, não fornecem relação canônica entre a concessão corrente e um evento/ID de reconcessão.
- Em `mail-trusted-host.mjs:113-122`, `disclosureCurrent` exige `original.sender_id === consent.authorizing_subject_id`; a política B4 aprovada define que o outorgante é quem possui competência para conceder e não precisa ser o autor da mensagem.
- O mesmo predicado compara `consent.policy_epoch` com `row.policy_epoch` do solicitante do encaminhamento e não consulta a identidade/competência atual do outorgante nem a autorização exata que fundamentou a concessão.
- `mail-durable.mjs:221-255` usa esse predicado antes do encaminhamento e repassa o contexto à barreira transacional; a barreira B1/B3 não supre a ausência de proveniência e identidade da concessão B4.

**Confronto normativo:** política B4 aprovada no commit `cffd5b23755c189e70882b97f4759da9fe8defb1`, parecer `9f22841b6b1d7e60822007fcd7112bc4a7739f98`, mandato `db5894e12ccdb20e9c89f2be7ff16bca8c329cfe`. Requisitos incompatíveis com a representação demonstrada: invalidação terminal por perda confirmada de autoridade; distinção de escopos e direitos independentes; reconcessão autenticada com ID/revisão novo e não reutilizável; vínculo imutável entre concessão e autoridade competente; auditoria correlacionada; não ressurreição ABA. Não é seguro inventar que `mail_events.event_id` substitui um vínculo ausente nem reinterpretar `policy_epoch` sem contrato de emissão/revogação.

**Veredito:** schema/contratos existentes NÃO demonstram capacidade suficiente para B4 sem extensão ou protocolo de proveniência que não existe no código examinado. A execução deve permanecer parada antes de criar cópia executável, alterar código ou inicializar banco sintético para B4. Não executar T01–T11 enquanto o bloqueio não for resolvido. B1/B3 permanecem preservados e aceitos na bancada; produção continua não homologada; guarda `MAIL_VERIFIED_AUTHORITY_REQUIRED` intacta. O09/O10 originais não foram disponibilizados nesta inspeção e não foram presumidos.

**Decisão necessária da coordenação Chat 1:** avaliar a evidência e deliberar separadamente se autoriza uma extensão mínima de schema/proveniência, com contrato de emissão/revogação e plano de compatibilidade/rollback. A autorização operacional atual não autoriza alteração de schema; portanto não há autorização para prosseguir com implementação B4 sob a restrição atual. Não criar migration, tabela, coluna, trigger, índice, evento oficial ou código alternativo por inferência.

**Próxima ação única:** encaminhar este bloqueio documentado à coordenação Chat 1 para decisão de arquitetura/escopo. Após decisão, retomar somente dentro de novo mandato explícito, preservando integralmente B1/B3 e o estado desta inspeção.

---

# COR-MAIL-01 — ESTADO PRINCIPAL DE CONTINUIDADE

## CHECKPOINT ATUAL — MANDATO B4 AUTORIZADO / SEM ALTERAÇÃO DE SCHEMA — 28/11/2026

**Baseline anterior:** blob bbd24f93648a68b6d87eb8242676499e3c65afac.

**Autorização expressa do responsável:** “Autorizo especificamente o Chat 4 a preparar e executar a bancada isolada COR-MAIL B4, utilizando uma cópia derivada da bancada B1/B3 aprovada, preservando os originais e as evidências, respeitando a política B4, os onze cenários de validação, as restrições de segurança e o rollback registrados pela coordenação. Não autorizo alteração de schema nem da aplicação produtiva.”

**Estado:** autorização operacional B4 CONCEDIDA exclusivamente para a mesma política e critérios aprovados no commit cffd5b23755c189e70882b97f4759da9fe8defb1; parecer integral no COR-MAIL-01/ESTADO.md, commit 9f22841b6b1d7e60822007fcd7112bc4a7739f98. Mandato preparado; encaminhamento manual e execução pendentes. B1/B3 aceitos na bancada, 8/8 critérios e 25/25 testes preservados, autorização anterior consumida. B2/B5 pendentes; produção não homologada.

**Mandato Chat 1 → Chat 4 sucessor:** recuperar a memória e entrega B1/B3 (commit 753966957c38adb88b89777903b881da5788f50f; aceite ede532928356966a63d5f0bcab4552cfa0186287). Reutilizar candidato em ~/.local/state/corvo-devs-labs/COR-MAIL-B1-B3-01/work somente como fonte de leitura; verificar hashes aceitos e dependências necessárias. Escolher caminho exclusivo novo fora do driver produtivo e da bancada aceita, sem sobrescrever artefatos, com módulos copiados, fixtures/bancos sintéticos novos e evidências separadas. Demonstrar fronteira de isolamento antes de executar/importar módulos e delimitar rollback. Inspecionar apenas contratos reais de emissão/revogação, outorgante/competência, DDL/triggers existentes em leitura, mail-access.mjs, mail-auth-schema.mjs, mail-trusted-host.mjs e pontos pertinentes de mail-durable.mjs, conforme parecer. O09/O10 originais não recuperados diretamente; confrontar se disponibilizados e interromper se contradisserem política aprovada. Confirmar vínculo persistido e semântica antes de codificar. Se faltar capacidade de representação, granularidade ou proveniência necessária, ou for necessária qualquer alteração de schema (inclusive em banco sintético), interromper antes da alteração e retornar à coordenação com evidência e proposta mínima. Não criar coluna, tabela, trigger, índice, migration ou mudança de DDL; inicializar apenas banco sintético com schema existente inalterado. Não inventar campos ou dependências de consentimento.

Implementar apenas na cópia B4: invalidação lógica terminal das concessões afetadas pela perda confirmada, desativação ou revogação do outorgante, sem ressurreição após reativação; reconcessão explícita autenticada nova, histórico e direitos comprovadamente independentes preservados. Autoridade não verificável DENY; recuperação só permite reavaliar se continuidade comprovada. Invalidação/perda e auditoria atômicas, vínculo transacional B1/B3 e revalidação antes do efeito; autorização contemporânea antes de divulgação protegida. Sem motor externo ou delegação em cadeia nova. Baseline focalizado B4 somente onde necessário; não repetir os 25 casos B1/B3 por rotina. Aplicar menor correção segura, matriz B4-T01–T11 integral do parecer e subcasos aplicáveis: positivo, revogação individual, desativação, perda de escopo, ABA, reconcessão/replay/emissão indevida, ordem commit/efeito, falha fechada, direitos independentes, histórico/divulgação/auditoria, atomicidade/falha. Documentar aplicabilidade e lacunas sem omitir invariantes; nenhum falso ALLOW. Testemunha independente para efeitos nas tabelas protegidas, ausência de bytes/metadados indevidos em negativas de leitura, auditoria correlacionada sem conteúdo privado, controle positivo equivalente, integridade/rollback e regressão focalizada das garantias efetivamente afetadas. Preservar estados de revogação e evidências: rollback de bytes exclusivamente na nova cópia, sem restaurar snapshot que reative concessão. Não confundir com recuperação B5. Um comando Ubuntu por rodada, informar finalidade, caminho, leitura/escrita, risco e esperado, avaliar saída antes de avançar. Se isolamento não demonstrável com recursos existentes, interromper.

**Limites:** nenhuma alteração de schema, driver ou aplicação produtiva, abertura de SQLite produtivo, modificação da guarda MAIL_VERIFIED_AUTHORITY_REQUIRED, instalação, geração de credenciais produtivas, acesso Drive/corpus, integração externa ou retomada Desktop/Tunnel. Não promover candidato B1/B3 ou B4. Não armazenar código operacional, banco ou log bruto no GitHub. G07/D05/D06/D07, F1/V102-C/P3–P4 bloqueados; P2/V102-B parciais; H1–H7 não autorizados, M-C–M-H não liberadas em bloco; demais aceites preservados. B4 eventual aceite restrito à bancada. Nenhum comando Ubuntu ou teste executado pela coordenação nesta rodada.

**Próxima ação única:** responsável encaminhar mandato ao Chat 4 sucessor; este inicia precheck focalizado em leitura, conduz a bancada até evidência suficiente ou impedimento real e retorna matriz de testes, integridade, rollback e commit/releitura. Não solicitar novamente autorização dentro do escopo. Histórico abaixo preservado; autorização pendente nos registros anteriores é histórica.

## CHECKPOINT ATUAL — POLÍTICA B4 APROVADA / BANCADA PENDENTE DE AUTORIZAÇÃO — 28/11/2026

**Baseline anterior:** blob 749c6240659b19f1bf60f15f77cfacbac528c62c.

**Deliberação Chat 1:** parecer consultivo Chat 3 B4 v1.0 ACEITO; política B4 APROVADA no plano arquitetural, não implementada nem validada. Parecer integral em atividades/COR-MAIL-01/ESTADO.md, commit 9f22841b6b1d7e60822007fcd7112bc4a7739f98, blob 749c6240659b19f1bf60f15f77cfacbac528c62c, idêntico no commit original, entrega final 640c63380567fd496d9ec568e599bde0d2618871 e main antes desta gravação. Aprovar invalidação lógica terminal das concessões dependentes de perda confirmada de autoridade, desativação ou revogação do outorgante; preservar histórico, direitos próprios e concessões comprovadamente independentes. Estado não verificável implica DENY preventivo, sem presumir perda confirmada; recuperação só permite reavaliar concessão anterior se continuidade de autoridade comprovada. Após perda real, reconcessão explícita autenticada com novo ID/revisão; sem ressurreição ABA, cache, replay ou troca silenciosa de fundamento. Não apagar mensagens anteriores nem direitos independentes. Invalidação/perda e auditoria atômicas no estado autoritativo, revalidação antes do efeito conforme B1/B3; autorização contemporânea antes da divulgação protegida, sem prometer recolher bytes já divulgados. Ordem de commits/linearização, não relógio ou pedido em trânsito. Reaproveitar núcleo existente; não introduzir delegação em cadeia, motor externo ou novos serviços. Se cadeia preexistente, comprovar dependências e testes ou negar.

**Condições para futura bancada B4:** matriz B4-T01–T11 do parecer aceita como critérios candidatos obrigatórios aplicáveis, com subcasos conforme contratos efetivos, sem inventar dependência de consentimento em send/reply/read. T01 positivo; T02 revogação individual; T03 desativação; T04 perda de escopo e controle independente; T05 ABA; T06 reconcessão e replay/emissão não autorizada; T07 ordem commit/efeito; T08 incerteza/falha fechada; T09 direitos próprios e concessões independentes; T10 histórico, divulgação e auditoria; T11 atomicidade/falha. Se granularidade não permitir distinguir concessões afetadas, negar conjunto potencialmente afetado, documentar limitação e não alegar seletividade; direitos comprovadamente independentes preservados. Negativas de escrita comprovadas por testemunha independente nas tabelas de efeito; negativas de leitura sem conteúdo/metadados privados. Auditar sem expor conteúdo; revogação e invalidação na mesma transação, falha fechada quando resultado incerto. Leitura focalizada dos contratos reais, DDL/triggers, emissão/revogação, identidade/competência, mail-access.mjs, mail-auth-schema.mjs, mail-trusted-host.mjs e pontos pertinentes de mail-durable.mjs; O09/O10 originais não diretamente recuperados. Se houver contradição com originais, vínculo não demonstrável ou necessidade de extensão de schema/migração, interromper antes da alteração e retornar à coordenação com menor proposta; não autorizar schema por inferência. Cópia derivada exclusiva do candidato B1/B3 aceito com hashes e fixtures/bancos novos, sem modificar work/ aceito, evidências ou originais; baseline pontual B4 e regressão focalizada apenas das garantias afetadas, preservar 25/25 anteriores. Isolamento demonstrado antes de importar módulos, ferramentas existentes, um comando Ubuntu por rodada. Rollback de bytes somente na nova cópia, preservar estado de revogação e evidências, sem restaurar snapshot que ressuscite consentimentos; não equivale a B5.

**Estado e próxima ação:** B1/B3 permanecem VALIDADOS NA BANCADA (8/8, 25/25), atividade encerrada, autorização consumida. B4 política aprovada; execução PENDENTE de autorização específica do responsável para Chat 4 preparar, inspecionar, corrigir e testar cópia derivada isolada no escopo do parecer e desta decisão, sem autorização de mudança de schema. B2/B5 pendentes; produção NÃO HOMOLOGADA, nenhum patch promovido; guarda MAIL_VERIFIED_AUTHORITY_REQUIRED intacta. Proibidos driver/SQLite produtivos, instalação, credenciais produtivas, Drive/corpus, integração externa, Desktop/Tunnel. G07/D05/D06/D07, F1/V102-C/P3–P4 bloqueados, P2/V102-B parciais; demais aceites preservados, H1–H7 não autorizados e M-C–M-H não liberadas em bloco. Nenhum comando Ubuntu, alteração operacional ou teste nesta rodada. **Próxima ação única:** obter autorização específica do responsável para bancada B4 delimitada; somente então encaminhar mandato ao Chat 4. Histórico abaixo preservado; estados anteriores de política não aprovada e próxima ação de deliberação são históricos.

## PARECER CHAT 3 — B4 v1.0 — CONSENTIMENTO E REVOGAÇÃO DO OUTORGANTE — 28/11/2026

**Estado:** PREPARADO PARA DECISÃO do Chat 1. Política candidata, não aprovada, implementada ou validada. Mandato consultivo do responsável e coordenação [ede532928356966a63d5f0bcab4552cfa0186287](https://github.com/gomesblack/dev-continuidade/commit/ede532928356966a63d5f0bcab4552cfa0186287), confirmado. Baseline deste arquivo blob 5584747b6e4c2289d0a2c4e6b9508a6e0b3dc708. Somente registro documental; não autoriza operação do Chat 4.

### 1. Evidência reutilizada, problema e limites

Índice blob 0af489108af30affd0407b5ac671056c0dfd2fa5, CORVO ESTADO blob e9d297804508e4f02df9eb73f5246e83e082d9e7, DEVS NEXO blob 7e57cd9db71fe94264190d6f249072bd2dca205d, este arquivo: iguais no commit de coordenação e main antes da gravação. Releitura focalizada da [entrega B1/B3](https://github.com/gomesblack/dev-continuidade/blob/753966957c38adb88b89777903b881da5788f50f/atividades/CORVO-DEVS/ESTADO.md) blob bb53f309fc0ddd194013f16075056e96bc8d506e, [retomada 22/11](../NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md) blob d387712598e061813f6935ead4a3de25a065c88e, [pacote Chat 3](../CORVO-DEVS/CORVO-DEVS-PACOTE-CHAT3-CHAT1-v0.1.md) blob 5635397a357b3a2cbcb594c998a49bb679e636b9, memória individual Chat 3 no CORVO ESTADO (registro original 023178d86c372ca976ddb5142905fa56fef49740), [contrato Gateway](../../contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md) blob e922e9614f07540d35ad635ea1ae15ea5168c468 (não define B4). Nenhuma nova pesquisa externa, pois a lacuna é de semântica de autorização do próprio COR-MAIL. O09/O10 originais e DDL/predicados completos de consentimento não recuperados diretamente; não inventar seu conteúdo.

B1/B3 CONCLUÍDOS no escopo aceito: 8/8 critérios, 25/25 casos pós-correção (5 comparativo,13 regressão,7 fluxos; 5 baseline separados). Host legítimo vinculado ao mesmo objeto SQLite por registro privado; fence obrigatório, retorno exatamente true, revalidação síncrona no BEGIN IMMEDIATE de send/reply/forward. Revogação de grant efetivamente commitada antes da transação de efeito, negativas sem efeitos novos comprovadas; não é teste de B4, leitura dinâmica, concorrência produtiva, HTTP/payload, restauração de dados ou runtime comprometido. Candidato em work/ da bancada B1/B3-01, distinto do Patch 07 histórico, não promovido; mail-access e mail-auth-schema inalterados naquele ensaio. Forward exige duas autorizações e consentimento conforme recuperação do contrato de fluxos; significado, colunas e granularidade exatos ainda não confirmados. Não assumir send/reply/read dependem sempre de consentimento: identificar sua autorização própria e só aplicar B4 quando a operação usar consentimento derivado. Não alegar vulnerabilidade B4 já reproduzida: falta política final e prova. Guarda MAIL_VERIFIED_AUTHORITY_REQUIRED permanece; B2/B5 pendentes.

### 2. Política proposta — autoridade atual, concessão histórica e efeito futuro

Consentimento B4 = autorização técnica delegada/específica dentro do COR-MAIL, não identidade, aprovação humana, titularidade de dados ou consentimento legal geral. Outorgante = identidade autenticada que possuía competência de conceder para aquele recurso/ação/destinatário/escopo, não necessariamente autor da mensagem; beneficiário = identidade autorizada a usar concessão. Uma assinatura válida ou registro ativo não perpetua autoridade perdida. Nenhum consentimento concede mais que o direito de outorgar, nem dispensa ACL, autorização da operação, identidade ativa e fence.

| Evento confirmado | Regra candidata |
|---|---|
| Consentimento ativo, não expirado, outorgante e beneficiário ativos, autoridade de conceder ainda íntegra e todos requisitos independentes satisfeitos | Permitir exclusivamente o escopo registrado; não é ALLOW automático |
| Revogação explícita do consentimento | Invalidar definitivamente aquela concessão para efeitos futuros |
| Revogação/desativação da identidade do outorgante | Invalidar definitivamente todas concessões dependentes daquela identidade, não direitos de terceiros de fonte independente |
| Perda/revogação da competência de conceder, inclusive redução de escopo | Invalidar definitivamente as concessões afetadas; se dependências não puderem ser distinguidas com segurança, invalidar o conjunto potencialmente afetado. Não apagar consentimentos nem revogar concessões comprovadamente independentes |
| Estado de autoridade desconhecido, indisponível, inconsistente ou não verificável | Suspensão efetiva da autorização (DENY), sem concluir que houve revogação definitiva; retorno à operação somente se autoridade contínua comprovada no registro confiável e nenhuma perda ocorreu; caso não demonstrável, bloquear até nova concessão explícita |
| Reativação do outorgante ou recuperação da competência | Não ressuscita concessões invalidadas, expiradas ou revogadas; reativar identidade não equivale a reconceder |
| Nova concessão | Nova decisão explícita autenticada da autoridade atualmente competente, novo ID/revisão não reutilizável, escopo/destino/validade novos, referência histórica opcional; sem ampliar direitos, sem reusar assinatura antiga, token, cache, aprovação, tentativa ou pedido anterior |
| Expiração ou revogação do beneficiário | Negar uso, sem renovar implicitamente; política própria de identidade/ACL e expiração permanece, não transformar a desativação do beneficiário em redefinição geral de B4 |

Invalidação permanente significa terminalidade lógica de autorização, não destruição física: original permanece auditável conforme retenção autorizada. Para perda confirmada, mesmo temporária, exigir reconcessão. Suspensão apenas para incerteza de observação, não mecanismo de pause/resume de consentimento revogado. Sem transferência automática a administrador/sucessor, sem auto-reconcessão ou fallback. Delegação em cadeia não deve ser introduzida; se contrato existente realmente permitir, exigir todas dependências vivas e invalidação transitiva, sem ciclos, e incluir testes específicos antes do aceite; se impossível demonstrar, negar. Concessão independente de outro outorgante só pode autorizar nova operação que a selecione e valide explicitamente; não trocar fundamento de pedido pendente silenciosamente. Não alterar estados conceituais de mensagens/threads ou regras originais de entrega/ACK. Rótulos de consentimento são semânticos, não prescrição de novos estados/colunas.

### 3. Alternativas e escolha mínima

| Alternativa | Custo/impacto | Decisão |
|---|---|---|
| Manter consentimentos até expiração ou revogação individual | Baixo imediato; autoridade residual e janela indevida | Rejeitar |
| Suspender por flag de atividade e reabilitar automaticamente | Baixo código; risco ABA (ativo→inativo→ativo), ressuscita concessão | Rejeitar |
| Apagar consentimentos em cascata | Perde prova histórica; pode quebrar referências/persistência | Rejeitar |
| Invalidação lógica terminal no núcleo existente, por dependência, sem apagar | Mudança focalizada; reemissão explícita após reativação; custo de consultas/registro, potencial redução de disponibilidade | RECOMENDADA |
| Novo motor externo de políticas, serviço ou fila de revogação | Custo e fronteiras adicionais; janela assíncrona e incompatibilidade B1 | Não necessário neste escopo |

Preferir transição terminal durável dos consentimentos afetados na mesma transação que registra a perda/revogação, reutilizando status/revisão/epoch e auditoria existentes SE sustentarem a semântica. Alternativa equivalente apenas se já houver geração monotônica de autoridade específica à dependência, vinculada imutavelmente na emissão e avançada atomicamente em toda perda (não voltar ao valor anterior na reativação); geração ausente/desconhecida nega. Um epoch global avançado a cada evento pode invalidar concessões alheias sem necessidade; não escolher antes de ver granularidade. Não bastam flag active atual, timestamp isolado, sweep assíncrono, cache TTL, assinatura antiga ou leitura de log depois do efeito. Não prescrever migration ou nome de campo: confirmar representação, emissão, revogação e acesso existentes; extensão mínima de schema só se ausência de capacidade demonstrada e aprovada em outro escopo. Nenhuma nova dependência paga; esforço baixo/moderado se status e vínculo de outorgante já disponíveis, indeterminado até leitura focalizada. Sem cotação/cronograma.

### 4. Contrato transacional e alcance das operações

Autoridade administrativa competente (não agente autodeclarado) autentica e autoriza alteração de identidade/competência/concessão; operação de revogação/desativação e invalidação lógica/avanço de geração + evento de auditoria formam uma unidade atômica no banco de política e efeito. Se falhar não declarar revogação concluída; estado incerto, falha fechada até reconciliação. Ordem observável é a ordem de commits e linearização no banco, não horário de clique, solicitação em trânsito ou relógio do cliente. Revogação só tem efeito irrevogável quando commit confirmado; serializar com as operações. Revogação commitada antes da autorização final/efeito implica DENY; operação já concluída antes da revogação não é apagada nem reclassificada. Não prometer cancelamento retroativo ou precedência de solicitação não commitada. Em caso de concorrência, documentar qual ordem ocorreu; nunca permitir efeito posterior fundamentado em concessão inválida. Não usar transação antiga/snapshot defasado ou revalidar em outro DB.

Para operações de escrita reutilizar B1/B3 candidato aceito: mesmo objeto de conexão do Trusted Host legítimo e writer; revalidar identidade do ator, grant(s) próprios, outorgante ativo e direito atual de conceder, vínculo com concessão original não invalidada/expirada e escopo exato (incluindo origem/destino), revisão/geração quando pertinente, na mesma transação BEGIN IMMEDIATE, imediatamente antes do efeito. Fence síncrono exatamente true, sem exceção permissiva, cache ALLOW ou await externo; manter invariantes B1/B3 sem reabrir casos já aprovados. Rollback de negativa não deve criar thread, participante, mensagem, referência de mailbox ou operação de efeito. Auditoria de rejeição autorizada pode ser persistida separadamente após rollback, correlacionada e minimizada, sem confundir registro de tentativa com sucesso. Se auditoria obrigatória não puder persistir, não liberar efeito e reportar falha operacional; preservar mecanismo existente sem definir novo tipo de evento oficial.

Para leitura/divulgação, política deve ser verificada antes da materialização/entrega de conteúdo ou metadados privados, no mesmo estado consistente da autoridade. Definir ponto de linearização de divulgação: não reutilizar resultado ALLOW/cache/snapshot antigo para nova leitura; revogação commitada antes desse ponto nega. Leitura já autorizada e materializada antes da revogação pode estar em trânsito, não prometer recolher bytes já divulgados; para streaming/paginação cada nova unidade liberada exige autorização contemporânea ou limitar a resposta a uma unidade materializada coerente. Confirmar caminho efetivo de leitura e se admite coordenação transacional equivalente; se não puder garantir, bloquear o caminho até correção. Não exigir por inferência BEGIN IMMEDIATE para toda leitura: escolher menor mecanismo que serialize autorização e divulgação sem snapshot obsoleto. Guard de produção não alterado.

| Operação | Impacto |
|---|---|
| Envio | Nova autorização própria de origem/destino; se depende de consentimento inválido, negar antes de qualquer escrita. Envio independente permitido quando todos requisitos continuam válidos |
| Resposta | Revalidar direito de acesso à thread e resposta, bem como consentimento se necessário; thread existente não é autorização perpétua |
| Encaminhamento | Revalidar ambas autorizações de origem/destino e consentimento específico conforme contrato, impedir cópia, novo participante/referência ou divulgação com consentimento inválido mesmo com grants próprios ativos |
| Entrada/Enviados/Arquivados, thread, mensagem, anexo se existente, busca/lista/preview/contagem/paginação | Verificar ACL e fundamento atual em cada rota que divulga; sem conteúdo ou metadado indevido. Direitos próprios independentes de consentimento não são removidos por B4. Inventariar somente rotas reais; não inventar funcionalidades |
| Operações enfileiradas/retry/ACK | Revalidar antes do novo efeito ou divulgação; pedido prévio não reservado; não trocar fundamento por consentimento recém emitido; preservar resultados já commitados, reconciliar commit incerto sem repetir ou expor payload |
| Auditoria/histórico | Não apagar ou reescrever mensagens/consentimentos históricos nem estender direito de consulta a revogados. Acesso administrativo independente e mínimo conforme política, sem exibir conteúdo privado em erro/log |

Auditoria durável: correlacionar ID/revisão de consentimento, outorgante e beneficiário pseudonimizáveis, ator que revoga/invalida, fundamento/escopo, motivo, estado anterior/posterior, versão/geração, timestamp e operação/resultado (sem segredos, mensagem ou corpus); evento de perda e invalidação atômicos, uma repetição não duplica transição; registrar nova concessão como evento novo. Preservar registros prévios e referências conforme retenção. Não redefinir nomes de eventos/schema, IDs reais ou política de retenção. Verificar auditoria positiva e negativa com testemunha independente; não assumir que todo MAIL_OPERATION_REJECTED represente B4 sem motivo correlacionado.

### 5. Matriz mínima discriminante para bancada futura (não autorizada)

Reaproveitar baseline corrigida B1/B3 de hashes registrados, sem modificar work/ aceito, evidências ou originais. Cópia nova isolada e bancos/fixtures sintéticos descartáveis, outorgante A, beneficiário B, destinatário C e autoridade administrativa/controle independente; grant próprio de B permanece ativo nos testes B4 para que a negativa não seja causada por B1/B3 ou perda de identidade de B. Usar operações reais do serviço, não apenas função booleana ou stub; preparar esperado antes de executar, baseline pontual somente para descobrir comportamento B4 existente (não repetir 25 casos). Reusar harness/testemunha de SQLite independente e sandbox nos limites aceitos; verificar versão/hash antes de importar. Controles positivos devem atingir mesma rota/condições exceto evento B4. Toda escrita negada: comparação integral antes/depois de cinco tabelas de efeito (threads, participants, messages, mailbox refs, operations) e, se aplicável, destino independente; auditoria e estado de revogação são mudanças intencionais separadas. Toda leitura negada: ausência de bytes/metadados privados na resposta, não só status. SQL íntegro/FK zero e trilha de auditoria correlacionada; prova de que teste atingiu B4 e não fence genérico.

| ID candidato | Caso | Aceite |
|---|---|---|
| B4-T01 | Concessão válida, outorgante autorizado, B ativo; forward e leitura derivada onde existente | ALLOW e efeito/conteúdo corretos; mesmos grants nos negativos |
| B4-T02 | Revogar concessão individual sem desativar A/B; repetir operação dependente | DENY, nenhuma escrita/divulgação; original preservado e revogação auditada |
| B4-T03 | Desativar/revogar A mantendo B e grants próprios ativos; duas concessões dependentes | Ambas inválidas; forward e acesso dependente negados, inclusive origem/destino conforme contrato; zero efeito |
| B4-T04 | Retirar de A somente competência de conceder um escopo, mantendo A ativo e outro escopo independente | Dependente DENY; comprovadamente não afetado ALLOW (se modelo não distingue, bloquear afetados potenciais e registrar limitação, não alegar seletividade) |
| B4-T05 | Reativar A ou restaurar competência após perda commitada, sem reconcessão; ciclo rápido ativo→inativo→ativo sem consulta intermediária | Concessão antiga DENY; sem ressurreição, mesmo ID/assinatura/cache/pedido antigo negados |
| B4-T06 | Reconcessão explícita por autoridade competente, novo ID/revisão; tentar emissão por A sem competência | Novo pedido dentro do novo escopo ALLOW; pedido/replay antigo e emissão não autorizada DENY; histórico antigo preservado |
| B4-T07 | Revogação commitada após autorização preliminar e antes da transação/linearização do efeito; controle ordem inversa | DENY no primeiro, efeito anterior legítimo intacto no segundo; evidência de ordem por testemunha, não relógio. Não alegar concorrência produtiva |
| B4-T08 | Autoridade ausente/inconsistente, vínculo outorgante sem proveniência, epoch/estado não verificável, falha de registro obrigatório | DENY sem fallback; apenas se continuidade comprovada após recuperação de observação, reavaliar; perda real nunca reativa antiga |
| B4-T09 | Controle não dependente: send/reply/acesso próprios e concessão independente; contraexemplo com thread anterior e forward dependente inválido | Direitos próprios válidos ALLOW; operação dependente DENY. Parametrizar send/reply/read quando realmente houver dependência de consentimento, não forjar uma |
| B4-T10 | Histórico/escopo: mensagem enviada antes da perda, nova tentativa, listagem/thread/preview e auditoria | Mensagem anterior e referências intactas; sem novo efeito/divulgação não autorizada; consulta histórica apenas por autoridade independente; auditoria distingue invalidação/reconcessão/negação |
| B4-T11 | Falha entre registro de perda e atualização/invalidação, em fixture e transação controlada | Não existir estado commitado com perda efetiva e concessão utilizável; rollback comprovado da unidade ou estado incerto bloqueado, sem alegar restauração B5 |

Cada linha pode conter subcasos, número final de execuções definido pelo contrato recuperado, sem reduzir cobertura. Delegação transitiva, múltiplas concessões, anexos ou fluxos adicionais somente se realmente existentes; testar dependências reais e não inventar schema. Aceite futuro B4 **na bancada** exige todos casos aplicáveis positivos/negativos, integridade e histórico, sem falso ALLOW; reprovação de qualquer invariante bloqueia. Não confundir com B2 assinatura web ou B5 recuperação/queda/migração. Verificar regressão estritamente da mudança B4: controles positivos B1/B3, identidade conexão/fence preservados por diff/hash e novos testes discriminantes afetados; reabrir teste anterior apenas se mudança afetar sua garantia.

### 6. Dependência mínima antes de implementação e rollback

A proposta é decidível sem nova inspeção agora. Após aceite de política e autorização específica da bancada, Chat 4 recupera APENAS contratos de concessão, outorgante/competência, alteração de identidade/grant e predicados efetivos de forward/access (incluindo send/reply se dependentes); verificar DDL e triggers de consentimento em cópia/trechos autorizados, mail-access.mjs, mail-auth-schema.mjs, mail-trusted-host.mjs e pontos de efeito/leitura de mail-durable.mjs. Identificar se há vínculo persistido outorgante/escopo, terminalidade, monotonicidade e caminho único de alterações, auditoria e forma de reconcessão. Confrontar com O09/O10 quando disponibilizados pelo responsável, sem acessar Drive/NotebookLM por inferência. Se originais contradisserem política, retornar à coordenação antes de codificar. Se vínculo não demonstrável, não inferir pelo autor da mensagem; bloquear legado sem prova e propor menor extensão; não migrar DB produtivo. B4 não depende de túnel nem de credenciais reais B2 para prova sintética. Dados de teste separados, nenhuma ferramenta nova, nenhuma instalação. Não criar nova versão nesta rodada.

Rollback futuro só na cópia de B4 autorizada: baseline/cópia dos módulos B1/B3 aceitos, hashes, fixtures, evidências preservados; interromper execução e desabilitar candidato antes de restaurar bytes; manter proteção e estados de revogação, não restaurar snapshot que reative consentimentos. Se schema precisar mudar, plano de compatibilidade/migração e retorno próprio antes de autorizar; restauração/restart/commit incerto produtivos B5 continuam pendentes. Não promover patch B1/B3, não remover guarda, não abrir SQLite produtivo ou alterar driver. Nenhum teste, comando Ubuntu, código operacional, modificação local, consulta Drive/corpus, novo túnel ou instalação nesta revisão.

**Veredito:** recomendar invalidação lógica permanente das concessões afetadas pela perda confirmada do outorgante, suspensão fail-closed diante de estado não verificável, reconcessão explícita nova após recuperação, histórico preservado e autorização revalidada transacionalmente. Decisão normativa proposta, não política existente comprovada. B4 PREPARADO, PENDENTE de decisão/implementação/validação. B1/B3 aceitos na bancada e encerrados, não promover; B2/B5 pendentes; COR-MAIL produção bloqueada; Desktop/Tunnel suspensos, G07/D05/D06/D07 e F1/V102-C/P3–P4 bloqueadas, V102-B/P2 parciais, demais aceites preservados; H1–H7 não autorizados, M-C–M-H não liberadas em bloco. **Próxima ação única:** Chat 1 receber manualmente o parecer, decidir política e alcance, somente então deliberar autorização específica para bancada B4 e leitura mínima do contrato pelo Chat 4. Não há nova operação autorizada. Histórico anterior integral abaixo.


## CHECKPOINT ATUAL — B1/B3 ACEITOS NA BANCADA / B4 PENDENTE — 28/11/2026

**Baseline anterior deste arquivo:** blob `cff7df8cb3a75d798fe4b744552e34e09d97a51f`. **Aceite da coordenação Chat 1:** entrega do Chat 4 `753966957c38adb88b89777903b881da5788f50f`, blob `bb53f309fc0ddd194013f16075056e96bc8d506e`, relida no commit e main com igualdade integral; mandato `bf0cdff266ab871429c7e8f5e2138d49bfa14d0e`. **B1 e B3 VALIDADOS NA BANCADA; atividade delimitada CONCLUÍDA; autorização de execução B1/B3 consumida.** 8/8 critérios do mandato atendidos no alcance declarado, 25/25 cenários pós-correção (5 comparativo, 13 regressão, 7 fluxos), cinco casos baseline separados. Produção NÃO HOMOLOGADA, nenhum patch promovido. Originais pertinentes e evidências preservados conforme relatório; rollback de bytes e reaplicação comprovados na bancada, não recuperação de dados. Evidência operacional fornecida pelo operador e documentada pelo Chat 4; coordenação não repetiu testes nem executou Ubuntu. Candidato local em ~/.local/state/corvo-devs-labs/COR-MAIL-B1-B3-01/work, diferente do Patch 07 histórico, cuja disponibilidade/compatibilidade/instalação não foram comprovadas. Não promover automaticamente.

**Avaliação da entrega:** os dois módulos corrigidos na cópia foram mail-trusted-host.mjs (registro privado WeakMap para host legítimo e objeto conexão) e mail-durable.mjs (vínculo obrigatório, fence default true, retorno estritamente true, revalidação síncrona em BEGIN IMMEDIATE). Hashes do candidato e das provas constam na entrega Chat 4; não duplicar código operacional. Baseline reproduziu divergência B1 e ausência B3; comparativo confirmou quatro negativas e positivo; regressão distinguiu mesma localização SQLite de mesma conexão, clone/configuração inválida, falhas de fence injetadas em derivado de teste com serviço durável de bytes idênticos e revogação efetivamente commitada antes da transação; fluxos send/reply/forward com testemunha independente, cinco negativos de fluxos preservaram cinco tabelas protegidas; auditoria MAIL_OPERATION_REJECTED observada em cinco negativos de fluxos e duas negativas de regressão. Rollback/reaplicação 4/4, work permaneceu corrigido. Critério 7 aceito no escopo declarado: os três fluxos exercitados, composição/consumidores HTTP e payload apenas inspeção estática não recursiva. Não alegar auditoria universal, concorrência produtiva, proteção de runtime comprometido/mesmo UID adversarial, execução dinâmica HTTP/payload, compatibilidade de consumidores não inventariados, migração/restart/commit incerto ou restauração de dados. A decisão de manter guarda e não promover candidato é obrigatória; autorização de bancada encerrada.

**Próxima prioridade escolhida pela coordenação: B4 — contrato de consentimento e revogação do outorgante.** B4 permanece PENDENTE de decisão/implementação/validação; não é liberado operacionalmente. Motivo: a revogação de autorização testada em B1/B3 não define a validade dos consentimentos derivados quando seu outorgante perde autoridade ou é desativado. Resolver primeiro a semântica no mesmo núcleo de política evita incorporar comportamento ambíguo em B2 (interfaces/assinatura individual) e em B5 (recuperação). B2 e B5 continuam pendentes e indispensáveis; B2 não depende necessariamente do transporte ChatGPT e não fica descartado; B5 não é substituído pelo rollback de bytes. **Próxima ação única:** responsável encaminhar ao Chat 3 parecer consultivo focalizado B4, reutilizando COR-MAIL-01/ESTADO, retomada de 22/11, pacote técnico Chat 3, entrega B1/B3 e contratos existentes. Delimitar semântica de consentimento, perda/revogação/desativação do outorgante, efeitos futuros, reativação/reconcessão, preservação de histórico, vínculo transacional e falha fechada; comparar alternativas de invalidação/suspensão e propor decisão proporcional, matriz de testes positivos/negativos e dependências mínimas, sem aprovar política por inferência. Identificar lacunas de código/contrato que exijam informação adicional, sem repetir estudos. Entrega para decisão do Chat 1 antes de qualquer mandato B4 ao Chat 4. Sem operação Ubuntu, implantação, alteração produtiva, abertura de SQLite produtivo, instalação, novas credenciais ou integração externa.

**Demais estados:** Desktop/Tunnel suspensos, G07/D05/D06/D07 não homologados, P2/V102-B parciais, F1/V102-C/P3–P4 bloqueados; H1–H7 não autorizados, M-C–M-H não liberadas em bloco. D01 e demais aceites delimitados preservados. Guarda MAIL_VERIFIED_AUTHORITY_REQUIRED permanece intocada; COR-MAIL produtivo bloqueado. Nenhum acesso Drive/corpus, alteração operacional ou novo ensaio nesta coordenação.

**Histórico abaixo preservado integralmente.** Estados e próximas ações anteriores referentes a B1/B3 são históricos; este adendo prevalece quanto à entrega e prioridade atual, sem alterar aceites alheios.

**Atualização:** 2026-11-22  
**Finalidade deste arquivo:** retomar a engenharia existente sem repetir diagnósticos já documentados.  
**Escopo deste repositório:** continuidade técnica do DEVS / NEXO; **não** é repositório do código executável do Estúdio.  
**Estado:** DOCUMENTADO / TESTADO PARCIALMENTE / NÃO HOMOLOGADO.  
**Origem desta atualização:** trechos de código e saídas apresentados pelo responsável nesta conversa, mais cinco pareceres documentais enviados em 22/11 (Alan, Frank, Alexandre Cury, Lamport e recuperação consolidada). Nenhum código do Ubuntu foi executado ou alterado nesta atualização.

## 1. Objetivo, fronteira e destino

- COR-MAIL-01 foi concebido como **correio interno entre identidades distintas de especialistas/executores**, com Entrada, Enviados, Arquivados, threads, autenticação Ed25519, ACLs, persistência, revogação e auditoria. O objetivo é que A envie consulta a B e leia a resposta, sem que o responsável transporte manualmente cada mensagem.
- **Aplicação-alvo existente:** `/home/gomes/Documentos/Estudio/app/driver`. Não criar aplicação paralela.
- **Duas trilhas diferentes:** (a) camada documental de conversas/índices entre sessões ChatGPT, cuja bilateralidade autenticada não foi demonstrada; (b) runtime local Ubuntu, cuja ativação produtiva está bloqueada. Não equiparar testes de agentes sintéticos a autenticação de plugins reais.
- O **Corvo Guardião/Discord** é uma possível interface de decisão humana para operações excepcionais, separada do correio interno. Não houve integração COR-MAIL ↔ Corvo homologada. O Discord não substitui Trusted Host, assinatura, ACL ou revogação.
- O trabalho prioritário já existente de **Discord ↔ Gateway Core / PILOTO-03C** continua registrado à parte; este checkpoint **não muda sua prioridade automaticamente**.

## 2. Evidência de código efetivamente apresentada na conversa

### Ponto de entrada `src/app.mjs`

Trechos apresentados pelo responsável:

- `createApp({dbPath=resolve(root,'data/estudio.sqlite'), port=4173, ollamaTransport, mailRuntime=null})`.
- Se `mailRuntime?.enabled === true`, chama `requireProductionMailAuthority()` **antes** de abrir o banco.
- `const mailHost = mailRuntime?.enabled === true ? (mailRuntime.createTrustedHost?.(db) ?? mailRuntime.trustedHost) : null;`
- Integra o host com `createDurableMailService({db,trustedHost:mailHost,requireEffectFence:true})`.
- No ponto de execução direta: `assertMailRuntimeAvailable(process.env.STUDIO_MAIL_ENABLED==='1'); const app=createApp();`.
- Portanto, com `STUDIO_MAIL_ENABLED=1` a barreira atual impede a inicialização; sem ela, a chamada direta `createApp()` não fornece `mailRuntime` e mantém o correio desligado. O uso opcional de `mailRuntime.trustedHost` não atesta ligação ao mesmo SQLite.

### `src/mail-production-authority.mjs`

Código apresentado pelo responsável:

```js
export function requireProductionMailAuthority() {
  throw new Error('MAIL_VERIFIED_AUTHORITY_REQUIRED');
}
```

É **bloqueio incondicional** do código exibido. Não remover nem trocar por stub sintético. Não há evidência de provedor produtivo configurado no ponto de entrada normal.

### `src/mail-trusted-host.mjs`

O trecho apresentado mostra `createSignedMailTrustedHost({db, clock=Date.now})`, que usa conexão `db` recebida, consulta versões de schema, chaves e sujeitos ativos, permissões e épocas de política; revalida identidade. Isso **não prova**, por si só, que todo consumidor produtivo compartilhe a mesma conexão ou que todas as operações tenham sido cobertas.

### `src/mail-durable.mjs`

A busca apresentada identificou: `createDurableMailService({ db, trustedHost, requireEffectFence=false } = {})`. Em `app.mjs`, o argumento é `true`. O contrato geral com default `false` conserva a preocupação B3; não concluir que uma chamada sem o argumento bypassa automaticamente a revalidação quando o host fornece `revalidateEffectLocked`.

### `CORMAIL-test-http-loopback-stage05.mjs`

Foram apresentadas **linhas 1–88**, permitindo classificação precisa:

- Linha 12: `new DatabaseSync(':memory:')`: banco efêmero, não persistente.
- Linhas 15–22: identidades **sintéticas** alice/bob/carol, chaves Ed25519 criadas no teste.
- Linhas 23–25: Trusted Host e serviço durável recebem **o mesmo objeto `db` nesse teste**.
- Linha 24: `requireEffectFence` não é especificado.
- Linhas 54–55: servidor HTTP em `127.0.0.1` com porta dinâmica.
- Linhas 57–84: **sete cenários definidos em código**, para envio assinado, Bob recebendo, Bob lendo thread, Carol negada, falta de assinatura negada, replay negado e corpo adulterado negado.
- **Não foi entregue log de execução desses sete cenários** nesta conversa. Não promovê-los a testes aprovados observados. Não comprovam reinício, persistência em disco, integração com executores reais nem autoridade produtiva.
- Linhas 86–88 apenas imprimiriam relatório e encerrariam servidor/DB se o script executasse.

### Buscas estáticas já apresentadas

Uma varredura em `src` encontrou `createApp`, `mailRuntime`, `STUDIO_MAIL_ENABLED`. Varredura mais ampla encontrou como composições do COR-MAIL `src/app.mjs` e `CORMAIL-test-http-loopback-stage05.mjs`. **Escopo limitado ao padrão e extensões da busca**; não afirmar inexistência universal de outros consumidores. Essas buscas **não precisam ser repetidas por rotina**, salvo alteração de código/escopo.

## 3. Histórico documental recebido de quatro especialistas

- **Alan / recuperação técnica:** código já desenvolvido; Patch 06 relatado como instalado, Patch 07 candidato preparado; ativação e autoridade produtiva não finalizadas.
- **Frank / avaliação de coordenação:** piloto Frank–Alexandre documentalmente positivo, mas não comprovou troca bilateral autenticada entre as respectivas sessões; instalação/rollback do Patch 07 não homologados.
- **Alexandre Cury / avaliação retrospectiva:** mensagem inicial do piloto foi inserida por Frank a partir de briefing atribuído a Alexandre; a sessão individual de Alexandre não comprovou envio ou recuperação da resposta.
- **Lamport / análise independente:** relatórios e testes sintéticos anteriores não provam autenticação de autores/sessões reais; B1 e B3 críticos e outras pendências exigem provas independentes.
- Esses pareceres **são evidências documentais daquilo que cada avaliação afirmou**, não logs de produção nem validação de estado atual no Ubuntu. Nenhuma comunicação espontânea entre plugins decorreu da disponibilização desses documentos.

## 4. Bloqueios de segurança históricos — estado ainda não homologado

| ID | Falha/risco | Situação sustentada |
|---|---|---|
| B1 (crítico) | Auth e writer poderiam consultar bancos/estados divergentes, permitindo efeito após revogação | Patch 07 candidato; Stage 05 compartilha `db`, mas produção não atestada |
| B2 (alto) | Interface web sem assinatura Ed25519 individual ponta a ponta | Pendente |
| B3 (crítico) | Default `requireEffectFence=false` aceita configuração em que a barreira não é obrigatória | `app.mjs` exige `true`; contrato geral e outros consumidores não homologados |
| B4 (alto) | Sem política final comprovada sobre consentimento quando outorgante é revogado/desativado | Pendente de política e implementação |
| B5 (alto) | Migração, backup, restauração, reinício e `MAIL_COMMIT_UNKNOWN` | Pendente de ensaio controlado |

**Patch 06:** instalado/testado parcialmente **segundo registros anteriores**; hashes atuais não conferidos.  
**Patch 07:** preparação e ensaios relatados, mas **não houve prova de instalação**. Precheck laboratorial em 11/11 recebeu NO-GO por falta de ambiente isolado apto. Não instalar automaticamente.  
**Etapa 3B-2 (17/11):** preparo da autoridade administrativa real/contrato de autenticação. Decisões documentais: custódia humana de Gomes, chave privada administrativa Ed25519 fora de navegador/código/plugins, fingerprint público confiável, sessão administrativa separada, preferência por SQLite dedicado ao correio. **Nenhuma dessas decisões equivale a autorização para gerar chave, alterar driver ou migrar banco.**

## 5. Critério de sucesso da aplicação

Só considerar COR-MAIL-01 **VALIDADO/HOMOLOGADO** após evidência reproduzível de:
1. Duas identidades executoras reais e diferentes, autenticadas com credenciais próprias.
2. Envio, listagem da caixa do destinatário, leitura, resposta na mesma thread e leitura da resposta pelo remetente.
3. Acesso cruzado não autorizado negado, revogação efetiva antes do efeito, proteção de replay/alteração, idempotência e trilha de auditoria.
4. Estado autoritativo transacional único para autenticação, autorização e efeito, persistência após reinício, recuperação/backup e tratamento seguro de commit incerto.
5. Autoridade produtiva com origem confiável, sem depender de credenciais de teste, identidades textuais de plugins ou permissões do operador.

## 6. Política de continuidade — evitar auditorias duplicadas

- Em novo chat: ler `INDICE.md` e **este arquivo antes de solicitar histórico novamente**. Tratar as observações acima como **base documental já examinada**, não como garantia de código inalterado.
- Distinguir: **COMPROVADO NO TRECHO / RELATADO EM DOCUMENTO / PENDENTE DE TESTE REAL**.
- Não repetir buscas ou pedir os mesmos trechos de `app.mjs`, `mail-production-authority.mjs` e Stage 05 sem razão objetiva (mudança, contradição ou prova faltante).
- Não acessar Google Drive. Não guardar no GitHub código integral do Estúdio, chaves, tokens, bancos, corpus, mensagens privadas nem logs sensíveis.
- Atualizações devem preservar histórico, apontar diferenças, registrar evidência, estado, riscos e **uma próxima ação**; nenhum commit notifica automaticamente Alan, Frank, Alexandre ou Lamport.

## 7. ONDE ESTAMOS / PRÓXIMA AÇÃO

**ONDE ESTAMOS:** arquitetura e contexto técnico recuperados; ativação produtiva bloqueada; COR-MAIL não homologado.  
**COMPROVADO PELO TEXTO APRESENTADO:** Stage 05 usa SQLite `:memory:` com conexão comum; produção invoca barreira incondicional; `app.mjs` usa `requireEffectFence:true`; `mail-durable.mjs` tem default `false` segundo busca.  
**PENDENTE:** confirmar o comportamento concreto do serviço durável em casos com/sem `revalidateEffectLocked`, depois confrontar com correções existentes, sem retomar todas as auditorias antigas.  
**PRÓXIMA AÇÃO ÚNICA (quando responsável pedir continuidade técnica):** ler **somente as linhas relevantes de `src/mail-durable.mjs`** para confrontar o contrato geral com as proteções já documentadas. Somente leitura no Ubuntu; um comando por rodada; aguardar saída. Não aplicar patch, não ativar produção e não gerar credenciais nessa etapa.

---
Este é um **registro de continuidade técnica**, não uma declaração de correção, instalação, validação, nem de integração automática dos plugins.
