# Índice de continuidade — DEVS

## ESTADO VIGENTE — B4 ACEITO NA BANCADA / PRIORIDADE B2 CONSULTIVO — 29/11/2026

**Baseline anterior:** blob 37327fae45604a797500faab93c346ec58df187e.

**Aceite Chat 1:** entrega Chat 4 B4 v0.1 4b3ec29f797ad0a19d819b3438fd4e5a812078ec, blob d7333755727b77442c8ce5e2119445d6c326fcc4, relida no commit e main com igualdade integral e preservação do estado anterior ao mandato complementar 6260e76e0741ccb127a1ab21384b1c53b710605e comprovada por comparação textual. **B4 VALIDADO NA BANCADA e CONCLUÍDO no escopo sintético demonstrado; autorização B4 e complementar consumidas por conclusão.** Matriz T01–T11: 11/11 identificadores exercitados, sete relatórios locais com STATUS_EXECUCAO=0 conforme entrega, DDL/isolamento/integração, compatibilidade, regressão focalizada B1/B3, rollback controlado e complemento de segurança aprovados no alcance declarado. 89 eventos de negativa observados nos quatro relatórios funcionais, não número de casos únicos. Evidências operacionais provenientes do operador no Ubuntu e registradas pelo Chat 4; coordenação não reexecutou testes, leu bancos ou verificou independentemente hashes locais.

**Próxima prioridade decidida pela coordenação: B2 — assinatura Ed25519 individual ponta a ponta na interface web.** B2 PENDENTE. Escolha antes de B5: fixar contrato de identidade e intenção assinada na interface efetiva, incluindo consentId e versão de auth B4, antes de ensaiar a persistência/recuperação do conjunto final de operações; B5 permanece indispensável e deve contemplar migração/backup/restauração/reinício/MAIL_COMMIT_UNKNOWN e não ressurreição de revogações. Não supor que B2 depende de Desktop/Tunnel. **Próxima ação única:** responsável encaminhar ao Chat 3 parecer consultivo focalizado B2, reutilizando memória, COR-MAIL-01/ESTADO, retomada 22/11, decisões de custódia administrativa 3B-2, contratos de assinatura/identidade existentes e entrega B4. Definir percurso interface web → assinatura individual pelo titular em fronteira de custódia apropriada → payload/intent canônico com vínculo de operação, destinatário, consentId/escopo quando pertinente, validade/nonce/idempotência segundo contratos reais → verificação pelo host legítimo → fence e efeito. Distinguir chave individual de chave administrativa, sem expor chaves privadas ao navegador/plugin/código indevido, sem assinatura compartilhada ou autodeclaração; avaliar alternativas com recursos existentes e menor mudança, não inventar formato ou componente sem evidência. Matriz candidata com positivo, identidade errada/assinatura inválida, adulteração de intenção, replay/idempotência, expiração/revogação, ausência de assinatura, efeitos/divulgação negados, interoperabilidade B1/B3/B4; diferenciar evidência de roteador chamado diretamente de ponta a ponta real em interface. Definir limites e dependências B5 sem implementar B5. Entrega consultiva para decisão de Chat 1, antes de autorização específica de bancada. Não executar Ubuntu, gerar chaves, instalar, pesquisar transporte suspenso ou alterar aplicação.

**Demais estados:** B1/B3 VALIDADOS NA BANCADA, 8/8 e 25/25 preservados, atividade encerrada; B4 aceite não homologa produção, não promove patch. B2/B5 pendentes, produção NÃO HOMOLOGADA, guarda MAIL_VERIFIED_AUTHORITY_REQUIRED preservada por não intervenção. Desktop/Tunnel suspensos; G07/D05/D06/D07 e F1/V102-C/P3–P4 bloqueados, P2/V102-B parciais; H1–H7 não autorizados, M-C–M-H não liberadas em bloco; demais aceites preservados. Nenhuma operação Ubuntu, alteração driver, SQLite produtivo, migração real, instalação, credencial produtiva, acesso Drive/corpus ou integração externa nesta coordenação. Histórico abaixo preservado integralmente; instruções anteriores de execução B4 são históricas.

## ESTADO VIGENTE — EXTENSÃO MÍNIMA B4 AUTORIZADA EXCLUSIVAMENTE EM BANCADA — 29/11/2026

**Baseline anterior:** blob 42c8aae1166cb04f00833ccf3b1004d796cc17ec.

**Autorização expressa do responsável:** “Autorizo especificamente o Chat 4 a projetar, implementar e validar a extensão mínima de schema, proveniência e contratos de consentimento COR-MAIL B4, exclusivamente em cópia isolada e bancos sintéticos, conforme a decisão registrada no commit f5bd8daea3f1d207a50e58fb94ffc5fbc0f4eb31. Autorizo os testes T01–T11, regressão focalizada, compatibilidade e rollback. Não autorizo alterações produtivas, migração de bancos reais nem promoção de patches.”

**Estado:** autorização complementar de schema/proveniência B4 CONCEDIDA exclusivamente no laboratório isolado; a proibição anterior de mudança de schema em banco sintético fica superada somente nesse escopo. Demais restrições do mandato db5894e12ccdb20e9c89f2be7ff16bca8c329cfe preservadas. Decisão arquitetural f5bd8daea3f1d207a50e58fb94ffc5fbc0f4eb31, política cffd5b23755c189e70882b97f4759da9fe8defb1, parecer 9f22841b6b1d7e60822007fcd7112bc4a7739f98 e diagnóstico 37f070563e320ba3b486267e37cbd3f1c9981ee4 permanecem referências. Inspeção focalizada concluída; não repetir 47 arquivos e nove mutações por rotina. Nenhuma implementação B4 ou T01–T11 comprovada até aqui.

**Limites e continuidade:** nenhum driver/SQLite produtivo, migração de banco real, promoção de patch, modificação da guarda MAIL_VERIFIED_AUTHORITY_REQUIRED, instalação, credencial produtiva, Drive/corpus ou integração externa. Desktop/Tunnel suspensos. B1/B3 continuam VALIDADOS NA BANCADA e encerrados (8/8,25/25); B2/B5, produção, G07/D05/D06/D07 e demais portões conservam estados anteriores, H1–H7 não autorizados e M-C–M-H não liberadas em bloco. Nenhuma operação Ubuntu executada por esta coordenação. Mandato complementar PREPARADO, encaminhamento manual e execução PENDENTES; autorização concedida não é implementação. **Próxima ação única:** responsável encaminhar o mandato complementar ao Chat 4 sucessor; este retoma do diagnóstico já aceito, projeta e implementa no escopo autorizado, valida e retorna evidências e commit/releitura para aceite limitado à bancada. Não solicitar nova autorização para ações abrangidas. Histórico anterior preservado integralmente; a pendência de autorização de schema sintético nos registros anteriores é histórica.

## ESTADO VIGENTE — B4 BLOQUEIO ACEITO / EXTENSÃO MÍNIMA PROPOSTA — 29/11/2026

**Baseline anterior:** blob f8155df89c6cfb3511c58ddd7a09ce2a6ca91f4d.

**Deliberação Chat 1:** diagnóstico focalizado do Chat 4 ACEITO no escopo estático reportado. Entrega 37f070563e320ba3b486267e37cbd3f1c9981ee4, blob a15173a79eefefaca65e02a10e6fab5e88134f05, relida no commit e main com igualdade integral. Integridade de quatro módulos B1/B3 PASS segundo saída do operador; 47 arquivos, nove mutações SQL literais; emissão/revogação de consentimento não localizada no escopo examinado, não prova inexistência externa ou SQL dinâmico. mail_auth_forward_consents usa PK mensagem/destinatário, sem identidade individual persistida ou vínculo explícito à autoridade/revisão; disclosureCurrent restringe outorgante ao autor e compara epoch do solicitante, sem verificar competência atual do outorgante. Não há reconcessão autenticada demonstrada. Coordenação não repetiu inspeção local. Inspeção CONCLUÍDA; B4 BLOQUEADO antes de implementação, T01–T11 não executados, nenhuma cópia executável B4, nenhum módulo/schema alterado ou SQLite aberto, conforme entrega. Interrupção correta pelo mandato db5894e12ccdb20e9c89f2be7ff16bca8c329cfe; autorização anterior não abrange schema, permanece insuficiente para avançar.

**Decisão arquitetural proposta para nova autorização:** extensão mínima de schema/proveniência e contratos de consentimento dentro do mesmo SQLite autoritativo, Trusted Host e serviço durável, preferencialmente aditiva/versionada. Rejeitar correção exclusivamente por predicados, reinterpretar epoch/event_id sem vínculo comprovado, sobrescrever consentimento histórico ou novo serviço externo. Preservar política aprovada cffd5b23755c189e70882b97f4759da9fe8defb1. Identidade individual não reutilizável de concessão, dependência persistida da autoridade competente (identidade, ação/recurso/escopo e revisão ou geração monotônica quando necessária), estado terminal, proveniência imutável, histórico e correlação de reconcessão; emissão e revogação autenticadas, alterações de identidade/competência e invalidação/auditoria atômicas no mesmo estado, revalidação antes de efeito/divulgação, DENY diante de incerteza. Não pressupor que epoch atual tem semântica suficiente; demonstrar dependência e transições, sem impor nome ou quantidade de campos. Outorgante competente não necessariamente autor, mas preservar restrições independentes legítimas e confrontar O09/O10 originais quando disponibilizados; contradição material exige retorno à coordenação antes de alteração. Não introduzir delegação em cadeia nova.

**Estado e próxima ação:** B1/B3 VALIDADOS NA BANCADA e encerrados (8/8, 25/25); B4 política aprovada, implementação bloqueada, autorização adicional de extensão de schema/proveniência PENDENTE. B2/B5, produção, guarda MAIL_VERIFIED_AUTHORITY_REQUIRED, G07/D05/D06/D07, F1/V102-C/P3–P4, P2/V102-B, H1–H7, M-C–M-H preservam estados anteriores; Desktop/Tunnel suspensos. Nenhuma promoção, alteração de driver, abertura de SQLite produtivo, migração real, instalação, credencial produtiva, Drive/corpus ou integração externa. Nenhum novo comando Ubuntu nesta coordenação. **Próxima ação única:** responsável autorizar especificamente extensão mínima de schema e contratos B4 exclusivamente na cópia e bancos sintéticos, nos limites acima; após aprovação, registrar e encaminhar novo mandato ao Chat 4. Sem essa autorização, manter implementação parada. Histórico abaixo preservado integralmente; instruções anteriores de início da bancada sem schema não substituem este bloqueio.

## ESTADO VIGENTE — MANDATO B4 AUTORIZADO / SEM ALTERAÇÃO DE SCHEMA — 28/11/2026

**Baseline anterior:** blob 5fd0f10712a2d0a9038ebfd8be06123cf1a6fc93.

**Autorização expressa do responsável:** “Autorizo especificamente o Chat 4 a preparar e executar a bancada isolada COR-MAIL B4, utilizando uma cópia derivada da bancada B1/B3 aprovada, preservando os originais e as evidências, respeitando a política B4, os onze cenários de validação, as restrições de segurança e o rollback registrados pela coordenação. Não autorizo alteração de schema nem da aplicação produtiva.”

**Estado:** autorização operacional B4 CONCEDIDA exclusivamente para a mesma política e critérios aprovados no commit cffd5b23755c189e70882b97f4759da9fe8defb1; parecer integral no COR-MAIL-01/ESTADO.md, commit 9f22841b6b1d7e60822007fcd7112bc4a7739f98. Mandato preparado; encaminhamento manual e execução pendentes. B1/B3 aceitos na bancada, 8/8 critérios e 25/25 testes preservados, autorização anterior consumida. B2/B5 pendentes; produção não homologada.

**Limites:** nenhuma alteração de schema, driver ou aplicação produtiva, abertura de SQLite produtivo, modificação da guarda MAIL_VERIFIED_AUTHORITY_REQUIRED, instalação, geração de credenciais produtivas, acesso Drive/corpus, integração externa ou retomada Desktop/Tunnel. Não promover candidato B1/B3 ou B4. Não armazenar código operacional, banco ou log bruto no GitHub. G07/D05/D06/D07, F1/V102-C/P3–P4 bloqueados; P2/V102-B parciais; H1–H7 não autorizados, M-C–M-H não liberadas em bloco; demais aceites preservados. B4 eventual aceite restrito à bancada. Nenhum comando Ubuntu ou teste executado pela coordenação nesta rodada.

**Próxima ação única:** responsável encaminhar mandato ao Chat 4 sucessor; este inicia precheck focalizado em leitura, conduz a bancada até evidência suficiente ou impedimento real e retorna matriz de testes, integridade, rollback e commit/releitura. Não solicitar novamente autorização dentro do escopo. Histórico abaixo preservado; autorização pendente nos registros anteriores é histórica.

## ESTADO VIGENTE — POLÍTICA B4 APROVADA / BANCADA PENDENTE DE AUTORIZAÇÃO — 28/11/2026

**Baseline anterior:** blob f7938cbfd73925f7950c04c343a9e80f632346bc.

**Deliberação Chat 1:** parecer consultivo Chat 3 B4 v1.0 ACEITO; política B4 APROVADA no plano arquitetural, não implementada nem validada. Parecer integral em atividades/COR-MAIL-01/ESTADO.md, commit 9f22841b6b1d7e60822007fcd7112bc4a7739f98, blob 749c6240659b19f1bf60f15f77cfacbac528c62c, idêntico no commit original, entrega final 640c63380567fd496d9ec568e599bde0d2618871 e main antes desta gravação. Aprovar invalidação lógica terminal das concessões dependentes de perda confirmada de autoridade, desativação ou revogação do outorgante; preservar histórico, direitos próprios e concessões comprovadamente independentes. Estado não verificável implica DENY preventivo, sem presumir perda confirmada; recuperação só permite reavaliar concessão anterior se continuidade de autoridade comprovada. Após perda real, reconcessão explícita autenticada com novo ID/revisão; sem ressurreição ABA, cache, replay ou troca silenciosa de fundamento. Não apagar mensagens anteriores nem direitos independentes. Invalidação/perda e auditoria atômicas no estado autoritativo, revalidação antes do efeito conforme B1/B3; autorização contemporânea antes da divulgação protegida, sem prometer recolher bytes já divulgados. Ordem de commits/linearização, não relógio ou pedido em trânsito. Reaproveitar núcleo existente; não introduzir delegação em cadeia, motor externo ou novos serviços. Se cadeia preexistente, comprovar dependências e testes ou negar.

**Estado e próxima ação:** B1/B3 permanecem VALIDADOS NA BANCADA (8/8, 25/25), atividade encerrada, autorização consumida. B4 política aprovada; execução PENDENTE de autorização específica do responsável para Chat 4 preparar, inspecionar, corrigir e testar cópia derivada isolada no escopo do parecer e desta decisão, sem autorização de mudança de schema. B2/B5 pendentes; produção NÃO HOMOLOGADA, nenhum patch promovido; guarda MAIL_VERIFIED_AUTHORITY_REQUIRED intacta. Proibidos driver/SQLite produtivos, instalação, credenciais produtivas, Drive/corpus, integração externa, Desktop/Tunnel. G07/D05/D06/D07, F1/V102-C/P3–P4 bloqueados, P2/V102-B parciais; demais aceites preservados, H1–H7 não autorizados e M-C–M-H não liberadas em bloco. Nenhum comando Ubuntu, alteração operacional ou teste nesta rodada. **Próxima ação única:** obter autorização específica do responsável para bancada B4 delimitada; somente então encaminhar mandato ao Chat 4. Histórico abaixo preservado; estados anteriores de política não aprovada e próxima ação de deliberação são históricos.

## ESTADO VIGENTE — PARECER B4 PREPARADO PARA DECISÃO — 28/11/2026

Parecer consultivo Chat 3 B4 v1.0 registrado no [ESTADO COR-MAIL](atividades/COR-MAIL-01/ESTADO.md), seção PARECER CHAT 3 — B4 v1.0, commit `9f22841b6b1d7e60822007fcd7112bc4a7739f98`, blob `749c6240659b19f1bf60f15f77cfacbac528c62c`, conteúdo conferido no commit e main. Mandato de coordenação ede532928356966a63d5f0bcab4552cfa0186287 confirmado. Recomendação **não aprovada**: invalidação lógica terminal de consentimentos afetados por perda confirmada de autoridade/desativação/revogação do outorgante, suspensão efetiva DENY se estado não verificável, nova concessão explícita e identificada após recuperação, sem reativação automática, preservar histórico e direitos próprios independentes. Invalidação/perda e auditoria atômicas, autoridade atual, origem/destino e consentimento revalidados no mesmo estado/fence B1/B3 antes do efeito; leitura protegida também exige autorização contemporânea antes da divulgação. Reaproveitamento do núcleo existente, sem novo serviço; esquema e predicados exatos, contratos O09/O10 não diretamente recuperados; leitura focalizada necessária só após decisão/autorização, sem inventar campos. Matriz candidata B4-T01–T11 com positivos, negativos, revogação/reconcessão/ABA, escopo, auditoria, ordem transacional e ausência de efeito/divulgação; nenhum teste executado. B1/B3 8/8 critérios e 25/25 cenários aceitos exclusivamente na bancada, atividade encerrada e autorização consumida; não promover patch. B4 PREPARADO, decisão/implementação/validação pendentes; B2/B5 pendentes; guarda MAIL_VERIFIED_AUTHORITY_REQUIRED intacta, produção bloqueada. Desktop/Tunnel suspensos; G07/D05/D06/D07, F1/V102-C/P3–P4 bloqueados, P2/V102-B parciais; demais aceites e H/V/AG/G preservados, H1–H7 não autorizados, M-C–M-H não liberadas em bloco. Nenhuma operação Ubuntu, alteração local, pesquisa de transporte, instalação, código ou nova versão. **Próxima ação única:** retorno manual ao Chat 1 para deliberar política B4 e alcance antes de qualquer autorização específica de bancada Chat 4. Nenhuma nova operação autorizada. Histórico abaixo preservado integralmente; próximas ações anteriores são históricas.


## ESTADO VIGENTE — B1/B3 ACEITOS NA BANCADA / B4 CONSULTIVO — 28/11/2026

**Baseline anterior deste arquivo:** blob `7d18c640de309082345c1541f91988869649e5be`. **Aceite da coordenação Chat 1:** entrega do Chat 4 `753966957c38adb88b89777903b881da5788f50f`, blob `bb53f309fc0ddd194013f16075056e96bc8d506e`, relida no commit e main com igualdade integral; mandato `bf0cdff266ab871429c7e8f5e2138d49bfa14d0e`. **B1 e B3 VALIDADOS NA BANCADA; atividade delimitada CONCLUÍDA; autorização de execução B1/B3 consumida.** 8/8 critérios do mandato atendidos no alcance declarado, 25/25 cenários pós-correção (5 comparativo, 13 regressão, 7 fluxos), cinco casos baseline separados. Produção NÃO HOMOLOGADA, nenhum patch promovido. Originais pertinentes e evidências preservados conforme relatório; rollback de bytes e reaplicação comprovados na bancada, não recuperação de dados. Evidência operacional fornecida pelo operador e documentada pelo Chat 4; coordenação não repetiu testes nem executou Ubuntu. Candidato local em ~/.local/state/corvo-devs-labs/COR-MAIL-B1-B3-01/work, diferente do Patch 07 histórico, cuja disponibilidade/compatibilidade/instalação não foram comprovadas. Não promover automaticamente.

**Próxima prioridade escolhida pela coordenação: B4 — contrato de consentimento e revogação do outorgante.** B4 permanece PENDENTE de decisão/implementação/validação; não é liberado operacionalmente. Motivo: a revogação de autorização testada em B1/B3 não define a validade dos consentimentos derivados quando seu outorgante perde autoridade ou é desativado. Resolver primeiro a semântica no mesmo núcleo de política evita incorporar comportamento ambíguo em B2 (interfaces/assinatura individual) e em B5 (recuperação). B2 e B5 continuam pendentes e indispensáveis; B2 não depende necessariamente do transporte ChatGPT e não fica descartado; B5 não é substituído pelo rollback de bytes. **Próxima ação única:** responsável encaminhar ao Chat 3 parecer consultivo focalizado B4, reutilizando COR-MAIL-01/ESTADO, retomada de 22/11, pacote técnico Chat 3, entrega B1/B3 e contratos existentes. Delimitar semântica de consentimento, perda/revogação/desativação do outorgante, efeitos futuros, reativação/reconcessão, preservação de histórico, vínculo transacional e falha fechada; comparar alternativas de invalidação/suspensão e propor decisão proporcional, matriz de testes positivos/negativos e dependências mínimas, sem aprovar política por inferência. Identificar lacunas de código/contrato que exijam informação adicional, sem repetir estudos. Entrega para decisão do Chat 1 antes de qualquer mandato B4 ao Chat 4. Sem operação Ubuntu, implantação, alteração produtiva, abertura de SQLite produtivo, instalação, novas credenciais ou integração externa.

**Demais estados:** Desktop/Tunnel suspensos, G07/D05/D06/D07 não homologados, P2/V102-B parciais, F1/V102-C/P3–P4 bloqueados; H1–H7 não autorizados, M-C–M-H não liberadas em bloco. D01 e demais aceites delimitados preservados. Guarda MAIL_VERIFIED_AUTHORITY_REQUIRED permanece intocada; COR-MAIL produtivo bloqueado. Nenhum acesso Drive/corpus, alteração operacional ou novo ensaio nesta coordenação.

**Histórico abaixo preservado integralmente.** Estados e próximas ações anteriores referentes a B1/B3 são históricos; este adendo prevalece quanto à entrega e prioridade atual, sem alterar aceites alheios.

## ESTADO VIGENTE — TRANSPORTE SUSPENSO / PRIORIDADE COR-MAIL B1/B3 — 28/11/2026

Responsável solicita sair do ciclo de verificações e focar avanço efetivo das homologações. Captura da página Plugins de 28/11 mostra gestão de plugins instalados, não evidência explícita de elegibilidade MCP remoto/Tunnel Plus; checagem visual encerrada inconclusiva, não repetir telas/formulários. Deliberação técnica: suspender pesquisa Desktop e Tunnel até nova evidência material ou decisão específica; nenhuma incompatibilidade universal afirmada, nenhuma criação/contratação. D07 permanece bloqueado, F1/V102-C/P3–P4 bloqueadas, V102-B/P2 parciais, G07/D05/D06 não homologados. Não aprovar fallback manual automaticamente. Priorizar trabalho independente do transporte nos bloqueadores críticos COR-MAIL B1 (vínculo obrigatório de autoridade/writer ao mesmo estado transacional, revogação antes do efeito) e B3 (barreira de efeito obrigatória, falha fechada). Base: COR-MAIL-01/ESTADO.md blob cff7df8cb3a75d798fe4b744552e34e09d97a51f; RETOMADA-CONSOLIDADA-2026-11-22.md blob d387712598e061813f6935ead4a3de25a065c88e; relatório M-B v1.0, inspeção estática posterior, preservados. Reutilizar código existente e Patch 07 candidato se disponível e compatível, não supor instalação. Proposta de escopo para Chat 4: bancada isolada, cópia mínima dos módulos COR-MAIL pertinentes e fixtures/banco sintético novo, conferir somente trechos necessários a preparar correção, sem repetir M-B ou LAB; preparar/aplicar correção apenas na cópia, executar testes discriminantes de host/writer divergentes, ausência/retorno inválido de fence, revogação entre concessão e efeito, controle positivo autorizado e ausência de efeito no destino em negativas; verificar integridade dos originais/rollback da bancada. Não modificar driver, abrir SQLite produtivo, ativar MAIL_VERIFIED_AUTHORITY_REQUIRED, gerar credenciais produtivas, instalar ferramentas, acessar corpus/Drive, integrar ChatGPT, Discord ou GitHub protegido. Não guardar código operacional/log bruto na continuidade. Evidência local de B1/B3 não equivale a homologação produtiva nem libera B2/B4/B5. D01 e demais aceites/bloqueios preservados; H1–H7 não autorizados, M-C–M-H não liberadas em bloco. Nenhum novo teste ou alteração local nesta rodada. Próxima ação única: responsável aprovar especificamente a preparação e execução da bancada focalizada B1/B3 pelo Chat 4 no escopo proposto; após aceite, encaminhar mandato operacional, não repetir parecer. Autorização específica pendente; pedido genérico de acelerar não é autorização para modificar ambiente.

**Registros abaixo históricos quanto à próxima ação.**

## ESTADO VIGENTE — ALTERNATIVA B ACEITA / CHECAGEM DE ELEGIBILIDADE DELIMITADA — 28/11/2026

Coordenação aceita e encerra avaliação documental B Secure MCP Tunnel com veredito TECNICAMENTE VIÁVEL SOB CONDIÇÕES, elegibilidade efetiva e segurança operacional não demonstradas. Parecer atividades/CORVO-DEVS/PARECER-CHAT3-D07-ALTERNATIVA-B-v1.0-2026-11-28.md, commit 6a698a2a444cc4d7766fec6e9d4c37b7f1d387ea, blob acfad63d5b75db9bd640647300bca017569fb981, relido no commit e main; checkpoint 1844c9364294e1f4827c844bbe504b9460718544. Deliberação: checagem exclusivamente em leitura de elegibilidade/direitos/custos no Chat 1 com responsável operando a interface; nenhuma tarefa adicional Chat 3/4. Priorizar direito efetivo de criar e usar MCP remoto via Tunnel no workspace pessoal Plus, inclusive leitura; Help Center do parecer lista Business/Enterprise/Edu, opções visíveis em P0 não comprovam direito. Não repetir formulário ou lista vazia P0. Se não houver indicação inequívoca de direito na interface, obter confirmação oficial específica por iniciativa do responsável, sem criar recurso; se negativa, custo não aceitável ou não demonstrável, manter bloqueio. Somente se elegibilidade demonstrada, conferir associação org/workspace e escopo Platform, direitos Read/Manage/Use de gestão/uso e condições de billing/preço, todos em leitura e com evidência sanitizada. Não compartilhar credenciais, IDs sensíveis, capturas brutas ou dados financeiros privados. Não pressionar Create/Save/Enable/Connect, criar túnel/chave, alterar grants/configuração, contratar, ativar billing, upgrade, instalar, executar comandos Ubuntu, servidor ou tarefa Work. Nenhum fallback. Fronteira independente, segregação de credenciais e D05/D06/G07 preservadas. F1, V102-C, P3–P4 e D07 bloqueadas; V102-B/P2 parciais, demais aceites e bloqueios preservados. Checagem aprovada consultivamente, não executada nem validada. Próxima ação única: responsável verificar evidência explícita do direito MCP remoto via Tunnel no Plus/workspace pessoal em leitura e informar ao Chat 1; se a conta não exibir informação decisiva, informar não demonstrado, sem criar recurso. Nenhum acesso direto à conta ou nova operação Ubuntu nesta rodada.

**Registros abaixo históricos quanto à próxima ação.**

## ESTADO VIGENTE — ALTERNATIVA B DOCUMENTAL CONCLUÍDA — 28/11/2026

[Parecer Chat 3 alternativa B Secure MCP Tunnel v1.0](atividades/CORVO-DEVS/PARECER-CHAT3-D07-ALTERNATIVA-B-v1.0-2026-11-28.md), commit `6a698a2a444cc4d7766fec6e9d4c37b7f1d387ea`, blob `acfad63d5b75db9bd640647300bca017569fb981`, conferidos no commit e main. Base de coordenação f0ada28eb1526b7dff42b2660d32e03e0e66ab5a. Veredito **VIABILIDADE TÉCNICA DOCUMENTAL CONDICIONADA; ELEGIBILIDADE EFETIVA E SEGURANÇA OPERACIONAL NÃO DEMONSTRADAS**. Cliente oficial v0.0.21 Linux amd64 documentado, artefato não baixado/verificado; stdio e HTTPS saída suportados; sem dependência de cache Desktop. Help Center lista Business/Enterprise/Edu para conexão customizada/full MCP web, não garante Plus; organização Platform pessoal não equivale a direito ChatGPT. Direitos Read/Manage/Use, associação workspace, autenticação e custo/termos efetivos pendentes. Sem preço específico localizado, não presumir gratuidade. Fronteira OS independente anterior ao exec, credencial segregada, cadeia protegida, uma instância stdio e política exit sem reinício automático propostos, não demonstrados. Reutilizar servidor de prova/Bubblewrap e plano D07, sem expor Gateway privilegiado; D05/D06/G07 independentes. F0 aceito, demais aceites preservados. Nenhuma criação de túnel/chave/configuração, instalação, nova versão, contratação, alteração arquitetural, comando Ubuntu ou chamada MCP. Nenhuma nova operação Chat 4. F1, V102-C, P3–P4, homologação D07 bloqueadas; V102-B/P2 parciais; G07/D05–D07 bloqueantes, B1–B5, demais G/H/V/AG/IDs e M-C–M-H preservados. H1–H7 não autorizados.

**Próxima ação única:** retorno manual ao Chat 1 para deliberar checagem exclusivamente em leitura de elegibilidade MCP remoto Plus, direitos efetivos Platform, associação e custos/termos, sem repetir telas suficientes, sem criar recursos; se não demonstráveis, manter bloqueio. Não autorizar fallback, upgrade ou operação Chat 4 por inferência. Parecer documental concluído, aceite de coordenação pendente. Histórico abaixo preservado.


## ESTADO VIGENTE — F0 ACEITA / AVALIAÇÃO DOCUMENTAL DA ALTERNATIVA B DELIBERADA — 28/11/2026

Coordenação aceita e encerra F0 documental com veredito NÃO DEMONSTRÁVEL, sem declarar incompatibilidade universal do Desktop. Parecer Chat 3 atividades/CORVO-DEVS/PARECER-CHAT3-D07-F0-v1.0-2026-11-28.md, commit 392df70eccd200934250f60a10d5170912131642, blob fa5a373f29398867c6c683dd59a4bdacb6108720, relido no commit e main; checkpoint final f473732f6a66c07e5ed788a7825b3547bb7a64b3. Não demonstrados enforcement pré-spawn específico, resolução protegida, domínio isolável, staging/refresh seguro ou direitos específicos na build/conta. Deliberação de coordenação: priorizar avaliação exclusivamente documental, sem mutação, da alternativa B Secure MCP Tunnel já prevista; não aprovar migração, contratação ou implementação. Chat 3 deve reutilizar P0, parecer pré-execução e plano D07, fechar somente lacunas de elegibilidade ChatGPT Plus/cliente Web e Platform, associação org/projeto/workspace, permissões Read/Manage/Use e autenticação, origem/versão e compatibilidade Ubuntu do cliente oficial, transporte stdio e revisão MCP, conectividade de saída, custo incremental e limites, proteção independente antes do exec do cliente/servidor, segregação de credenciais, Gateway e principal por persona, negativos reais previstos e rollback. Distinguir documentação pública de direitos efetivos da conta não consultada; se lacuna exigir inspeção de conta, propor leitura específica sem mutação para decisão, não criar recursos. Entregar veredito fundamentado de viabilidade documental, impedimentos e menor próximo passo. Nenhuma criação de túnel/chave, contratação, upgrade, instalação, comando Ubuntu, alteração de código/configuração/permissão, servidor, tarefa Work, exposição de porta pública ou fallback manual automático. F1, V102-C, P3–P4 e homologação D07 bloqueadas; V102-B/P2 parciais, G07/D05–D07 bloqueantes; demais aceites e bloqueios preservados. Não repetir F0 Desktop sem evidência nova material. Próxima ação única: encaminhamento manual ao Chat 3 para avaliação documental da alternativa B e retorno ao Chat 1; Chat 4 sem nova operação. Avaliação B aprovada para pesquisa, não executada nem validada.

**Registros abaixo históricos quanto à próxima ação.**

## ESTADO VIGENTE — F0 DOCUMENTAL CONCLUÍDA / NÃO DEMONSTRÁVEL — 28/11/2026

[Resultado F0 documental v1.0 — Chat 3](atividades/CORVO-DEVS/PARECER-CHAT3-D07-F0-v1.0-2026-11-28.md), commit `392df70eccd200934250f60a10d5170912131642`, blob `fa5a373f29398867c6c683dd59a4bdacb6108720`, conferidos no commit e main. Base de coordenação 9fb60a8ddbf8bf95daed5d2ad32686f2749ee6af. Veredito **NÃO DEMONSTRÁVEL** para Desktop 26.1117.41037/Plus/Work local + fronteira independente anterior à execução. Documentação oficial confirma genericamente requisitos locais, restrição de origens e matcher comando/args, não atesta enforcement pré-spawn específico da build/conta, identidade resolvida, integridade da cadeia, domínio de configuração isolável nem staging/refresh sem janela desprotegida. Work Plus documentado; direito específico do mecanismo e custo incremental não demonstrados; sem fundamento para upgrade. Não declarar incompatibilidade universal. Inspeções anteriores preservadas; nenhuma execução, alteração Ubuntu/config/cache/guard, instalação, 1.0.3, tarefa Work, contratação ou túnel. F0 documental concluída, aceite Chat 1 pendente. F1, V102-C, P3–P4 e homologação D07 bloqueadas; V102-B/P2 parciais; G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG/IDs e M-C–M-H preservados. G01/G12/G02, M-B, LAB, P0/P1, V102-A, reversão V102-D delimitada e inspeção cache nos escopos aceitos; H1–H7 não autorizados. Sem rehash dos 22 arquivos/backup nesta rodada.

**Próxima ação única:** retorno manual ao Chat 1 para deliberar avaliação documental e sem mutação da alternativa remota B Secure MCP Tunnel já prevista, condicionada aos direitos, associação workspace, custos, autenticação e proteção independente exigida; não aprovar fallback automático nem criar túnel. Não encaminhar operação ao Chat 4. Registros anteriores abaixo são históricos quanto à próxima ação; conteúdo preservado.


## ESTADO VIGENTE — PARECER PRÉ-EXECUÇÃO ACEITO / F0 DOCUMENTAL DELIBERADA — 28/11/2026

Coordenação recebeu e aceitou no escopo consultivo o parecer Chat 3 D07 pré-execução, atividades/CORVO-DEVS/PARECER-CHAT3-D07-PROTECAO-PRE-EXECUCAO-v1.0-2026-11-28.md, commit 437475df4b4dabab3344ac553304b48b592ca02d, blob 5486d8833f00452766f25cbb2da2ff0c6e9af6f1, relido no commit e main. Baseline checkpoint c50b18c3bd3c6bba7004355a2138c51a9498ca37. Deliberação técnica: F0 exclusivamente documental, sem mutação, favorável à investigação de compatibilidade específica do Desktop 26.1117.41037/Plus/Work local: requisitos gerenciados obrigatórios antes de spawn, identidade literal/resolvida de comando, regras plugin/servidor e precedência/negação, escopo isolável sem afetar cliente principal, staging sem execução e consumo de snapshot protegido por domínio OS independente, inclusive durante refresh. Reutilizar fontes e evidências anteriores; consultar somente lacunas específicas em documentação oficial/fornecedor, direitos/custos do recurso necessário. Não pressupor suporte, não criar configuração, não executar comando Ubuntu, instalar, modificar políticas, cache, permissões ou guard, iniciar servidor, enviar tarefa Work, preparar 1.0.3, contratar ou criar túnel. F0 documental aprovada pela coordenação para análise, não executada nem validada; F1 operacional exige autorização específica. Se evidência documental insuficiente, registrar precisamente lacunas e devolver bloqueio para decisão do Chat 1 sobre prova de compatibilidade em domínio descartável (somente proposta) ou alternativa remota condicionada, sem fallback automático. Próxima ação única: encaminhamento manual ao Chat 3 para F0 documental focalizada e retorno de parecer com fontes/versionamento, conclusão compatível/incompatível/não demonstrável e condições. Não enviar operação ao Chat 4. V102-B/P2 parciais, V102-C/P3–P4 e D07 bloqueadas, G07/D05–D07 bloqueantes; demais aceites e bloqueios preservados. Nenhuma nova operação local ou homologação.

**Registros abaixo históricos quanto à próxima ação.**

## ESTADO VIGENTE — PARECER D07 PRÉ-EXECUÇÃO PARA DECISÃO — 28/11/2026

[Parecer Chat 3 D07 pré-execução v1.0](atividades/CORVO-DEVS/PARECER-CHAT3-D07-PROTECAO-PRE-EXECUCAO-v1.0-2026-11-28.md), commit `437475df4b4dabab3344ac553304b48b592ca02d`, blob `5486d8833f00452766f25cbb2da2ff0c6e9af6f1`, conferidos no commit e main. Base de coordenação 15e83a6339a67364a6b00df200b7cff61e15e219 e parecer integral Chat 4, inspeção aceita e não repetida. Recomendação condicionada: requisitos gerenciados documentados do cliente local (allowlist de origem, plugin/servidor, comando e args), combinados com proteção OS independente anterior a qualquer execução, staging sem execução e vista protegida da cadeia. Política de comando não garante integridade/cwd/env; suporte efetivo na build Desktop 26.1117.41037/Plus não demonstrado. UID separado sem isolamento obrigatório não basta. Nenhuma fronteira completa comprovada; rota atual permanece bloqueada. Guard e gates preservados; não preparar 1.0.3, não reinstalar, não modificar cache/config, não executar ensaio, tarefa Work ou comandos Ubuntu. Se Desktop não atender aos requisitos, alternativa B Secure MCP Tunnel apenas condicionada à decisão, compatibilidade, direitos, custo e autorização próprios; sem contratação/túnel ou fallback automático. F0/F1 são propostas consultivas, não novos portões homologados nem autorização de ação.

**Próxima ação única:** Chat 1 receber manualmente o parecer e deliberar F0, confirmação de compatibilidade documental do mecanismo gerenciado e domínio isolado, sem mutação; se não demonstrável, deliberar avaliação da alternativa remota. V102-B/P2 parciais; V102-C/P3–P4 e D07 bloqueadas, G07/D05–D07 bloqueantes; B1–B5, demais G/H/V/AG e M-C–M-H preservados. G01/G12/G02, M-B, LAB, P0/P1, V102-A, reversão V102-D delimitada e inspeção cache nos escopos aceitos; 22 arquivos/backup preservados conforme evidência anterior, não rehash atual. H1–H7 não autorizados. Nenhuma operação local ou novo teste. Registros abaixo históricos quanto à próxima ação; conteúdo anterior preservado.


## ESTADO VIGENTE — INSPEÇÃO ACEITA / FRONTEIRA INDEPENDENTE MANTIDA — 28/11/2026

Coordenação aceita e encerra a inspeção não invasiva no escopo autorizado (mandato bf8dae660ec38c2ed109d10c9339eea50adc567b consumido). Parecer atividades/CORVO-DEVS/PARECER-CHAT4-D07-FRONTEIRA-CACHE-v1.0-2026-11-28.md, commit c2cfd2e61a20e58fe95e301083710b421e5488b7, blob 16ff108db8152d9adb65ce4cc7313c25dfffa55a; checkpoint 6bf021fa786e8388c218c88e7c9671dbacb25f5d, blob fcd0e961611c4abb43b1238704faacc64e1c0c33; ambos relidos no commit e main. Evidência relatada pelo operador, não inspeção independente do host. Home 0750, ancestrais cache 0775, ACL adicionais ausentes nos existentes, nenhum outro UID comum com grupo pertinente identificado, 132 processos mesmo FSUID; DAC condicional contra terceiros comuns, insuficiente contra mesmo UID. Não prova ataque, ACL do cache removido, segurança futura ou causa da falha MCP anterior. Decisão técnica da coordenação: manter requisito de fronteira independente anterior à execução, inclusive para o ensaio sintético D07 no caminho atual; não aceitar exceção de confiança no UID/sessão por inferência. Não equivale a exigir proteção absoluta contra administrador/kernel comprometido; delimitar TCB e ameaças. Nenhuma nova arquitetura aprovada ou operação autorizada. Próxima ação única: encaminhamento manual ao Chat 3 para revisão arquitetural consultiva focalizada das alternativas D07 já previstas, priorizando mecanismo suportado de proteção pré-execução no Desktop (seleção/configuração, manifesto, executável, cadeia de resolução e substituição), identidade separada ou isolamento obrigatório quando compatível, com prova independente e negativos reais previstos, custo, dependências e reversão. Se não demonstrável, devolver bloqueio e comparar alternativa remota já condicionada, sem contratação, túnel ou fallback manual automático. Não repetir inspeção, não preparar 1.0.3, não reinstalar, não alterar guard/permissões, não executar servidor ou tarefa Work. V102-B parcial, reversão aceita, P2 parcial, V102-C/P3–P4 bloqueadas, D07 não homologado, G07/D05–D07 bloqueantes; demais aceites e bloqueios preservados, incluindo 22 arquivos e backup na reversão anterior (não rehash atual). Retorno ao Chat 1 para decisão específica antes de qualquer implementação.

**Registros abaixo são históricos quanto à próxima ação.**

## ESTADO VIGENTE — INSPEÇÃO DELIMITADA DA FRONTEIRA CACHE AUTORIZADA — 28/11/2026

Responsável autorizou expressamente neste Chat 1 de continuidade: “AUTORIZO LITERALMENTE”, em resposta à solicitação específica de inspeção não invasiva pelo Chat 4. Autorização restrita ao escopo do adendo de coordenação anterior (V102-B interrompida/reversão aceita): somente leitura dos metadados existentes dos ancestrais de /home/gomes até ~/.codex/plugins/cache/personal e pai exclusivo corvo-d07-probe se existente, modos, propriedade, ACL, montagem, grupos e credenciais efetivas pertinentes, com saída sanitizada e sem enumeração de outros plugins ou consulta externa de identidade. Não reinstalar, modificar guard, permissões, cache, marketplace, código ou gates, iniciar servidor/Desktop, enviar tarefa Work, contratar ou criar túnel. Preservar 22 arquivos e backup; V102-C e P3–P4 bloqueadas, D07 não homologado, G07/D05–D07 bloqueantes, demais aceites e bloqueios anteriores preservados. Inspeção AUTORIZADA, NÃO EXECUTADA. Próxima ação única: encaminhamento manual ao Chat 4 para inspeção conforme adendo anterior e retorno de parecer sanitizado à coordenação; sem nova implementação. Não inferir ACL do cache removido ou segurança futura.

**Registro anterior abaixo é histórico quanto à autorização; seus limites técnicos permanecem vigentes.**

## ESTADO VIGENTE — V102-B INTERROMPIDA / REVERSÃO ACEITA / FRONTEIRA DE CACHE AGUARDA INSPEÇÃO (28/11/2026)

- [Relatório V102-B/D](atividades/CORVO-DEVS/RELATORIO-CHAT4-D07-V102-B-D-v1.0-2026-11-28.md), commit `397fbc73b68d03ce96983c2b0a58e3ee90eee8a9` e checkpoint `b9cc3fb7ea90cd9d3d225fcf2dc364c4cfd3f798` conferidos. V102-B parcial, cache 0775 incompatível com guard; reversão delimitada aceita, 22 arquivos preservados.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica de inspeção somente leitura de ancestrais e permissões efetivas pertinentes no Chat 1, depois Chat 4. Não reinstalar, alterar guard/permissões, iniciar servidor ou enviar tarefa. V102-C e P3–P4 bloqueadas.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB, P0/P1 e V102-A nos escopos aceitos. Nenhum túnel, contratação ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — V102-A ACEITA / V102-B COM REVERSÃO DELIMITADA AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Relatório V102-A](atividades/CORVO-DEVS/RELATORIO-CHAT4-D07-V102-A-v1.0-2026-11-28.md), commit `181aa1301fdbf14325d939b35b98601b3ea5988a` e checkpoint `1921a7563070603b1a95b561495f91953fcc7f1b` conferidos. Aceita estaticamente, derivado preparado, não instalado ou validado em execução.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica V102-B com V102-D delimitada à reversão de B neste Chat 1, depois Chat 4. Instalação privada única 1.0.2, inspeção imediata dos cinco arquivos/cache, três gates ausentes, reversão obrigatória. Sem tarefa Work, servidor ou alteração de código; V102-C e P3–P4 bloqueadas.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB, P0/P1 e V102-A nos escopos aceitos. Nenhum túnel, contratação ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — PROPOSTA D07 1.0.2 ACEITA / V102-A AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Proposta focalizada D07 1.0.2](atividades/CORVO-DEVS/PROPOSTA-CHAT4-D07-RESOLUCAO-1.0.2-v1.0-2026-11-28.md), commit `b47bb753713c9e1fadd6f3c2e33d6df271341940` e checkpoint `ddc9083c5fe13c4847278721418dd8e4d6324fdf` conferidos. Aceita documentalmente; formato portátil, entrada relativa/interpretador fixo, derivado separado; não implementada.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica V102-A neste Chat 1, depois Chat 4. Preparação estática somente, preservação P1/1.0.1, gates ausentes, validação estática integral; sem instalação, servidor, tarefa Work ou alteração de marketplace. V102-B/C bloqueadas, D condicionada a operações futuras; P3–P4 bloqueadas.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Nenhum túnel, contratação ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — INSPEÇÃO INSTALADA ACEITA / DIVERGÊNCIA DE RESOLUÇÃO PORTÁTIL (28/11/2026)

- [Parecer inspeção instalada](atividades/CORVO-DEVS/PARECER-CHAT4-D07-INSPECAO-INSTALADA-v1.0-2026-11-28.md), commit `5c3adbf76b2786946b5ea5836093c03db96771e2` e checkpoint `added46dea1ad3b4d48cb21580bbc4039ccb2267` conferidos. Inspeção/reversão aceitas; cache íntegro, runtime não comprovado. Divergência documental de command/cwd absolutos frente ao contrato portátil; causa no Desktop não demonstrada.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, encaminhar manualmente ao Chat 4 para proposta consultiva de correção focalizada de resolução, derivado separado e plano de teste. Sem comandos Ubuntu, alterações, instalação, servidor ou tarefa Work. Não repetir 1.0.1. P2 parcial, P3–P4 bloqueadas.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Nenhum túnel, contratação ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — INSPEÇÃO DO PROBE 1.0.1 INSTALADO AUTORIZADA / CHAT 4 (28/11/2026)

- [Parecer diagnóstico MCP](atividades/CORVO-DEVS/PARECER-CHAT4-D07-DIAGNOSTICO-MCP-v1.0-2026-11-28.md): diagnóstico aceito na coleta, causa indeterminada; P2 parcial, descoberta/isolamento pendentes.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): inspeção instalada autorizada expressamente, não executada. Próxima ação única: encaminhar manualmente ao Chat 4 para registro/reinstalação temporários do derivado 1.0.1 intacto, gates ausentes, bloqueio pré-verificado de servidor, comparação imediata de cache/manifestos e reversão delimitada. Sem alteração de código, tarefa Work, servidor, contratação, túnel ou P3–P4.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — DIAGNÓSTICO MCP ACEITO INCONCLUSIVO / INSPEÇÃO INSTALADA AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Parecer diagnóstico MCP](atividades/CORVO-DEVS/PARECER-CHAT4-D07-DIAGNOSTICO-MCP-v1.0-2026-11-28.md), commit `d0d91e83a89bbc0a603527eb829cfeda6898e390` e checkpoint `d8ca1eb145453c140b707b01a62aeaaddd19debc` conferidos. Diagnóstico aceito na coleta, causa indeterminada; P2 parcial, descoberta/isolamento pendentes.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica de inspeção no estado instalado neste Chat 1, depois Chat 4. Derivado 1.0.1 intacto, gates ausentes, bloqueio pré-verificado de servidor, registro/reinstalação temporários, comparação imediata de cache e manifestos, reversão. Sem tarefa Work, servidor, P3–P4, contratação ou túnel.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — DIAGNÓSTICO DE CARREGAMENTO MCP AUTORIZADO / CHAT 4 (28/11/2026)

- [Relatório P2-DESCOBERTA](atividades/CORVO-DEVS/RELATORIO-CHAT4-D07-P2-DESCOBERTA-v1.0-2026-11-28.md): P2 parcial, encerramento/reversão aceitos; descoberta e isolamento não validados. Causa indeterminada.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): diagnóstico não invasivo autorizado expressamente, ainda não executado. Próxima ação única: encaminhar manualmente ao Chat 4 para leitura restrita do cache residual do probe e indicadores sanitizados de carregamento. Sem reinstalação, alteração de arquivos, servidor, nova tarefa, contratação, túnel ou P3–P4.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — P2-DESCOBERTA ENCERRADO SEM VALIDAÇÃO / DIAGNÓSTICO AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Relatório P2-DESCOBERTA](atividades/CORVO-DEVS/RELATORIO-CHAT4-D07-P2-DESCOBERTA-v1.0-2026-11-28.md), commit `0c28844d6982bb59f8a32d274c8fdf6bba707c5a` e checkpoint `3c14c02dee483fd35c730322e6057bc1e2b6c2ef` conferidos. Encerramento/reversão aceitos; descoberta/isolamento não validados, P2 parcial.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica de diagnóstico de carregamento somente leitura neste Chat 1, depois Chat 4. Cache residual do probe e indicadores sanitizados específicos; hipótese, não causa comprovada. Sem reinstalação, nova tarefa, servidor ou mutação. P3–P4 bloqueadas.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Nenhum túnel, contratação ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — D07 P2 ACEITE PARCIAL / P2-DESCOBERTA AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Relatório D07 P2](atividades/CORVO-DEVS/RELATORIO-CHAT4-D07-P2-v1.0-2026-11-28.md), commit `ad44a7bff14a7c9832bb78ca81ac2dd29a2fe356` e checkpoint `07f0a30aff8a593c9a45318c945e356469ec9566` conferidos. P2 aceita parcialmente: instalação privada/seleção e reversão comprovadas; comunicação, descoberta e isolamento pendentes.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica P2-DESCOBERTA neste Chat 1, depois Chat 4. Derivado sem fixture acessível, bloqueio técnico funcional, tarefa Work somente descoberta, encerramento/reversão. P3–P4 bloqueadas; não repetir testes suficientes.
- G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Nenhum túnel, contratação ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — D07 P1 ACEITA / P2 AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Relatório D07 P1](atividades/CORVO-DEVS/RELATORIO-CHAT4-D07-P1-v1.0-2026-11-28.md), commit `7c87b00d5123c95617f3ac4965342b28b1c3e671` e checkpoint `0de2230d3b40d5fbab8b1ff8e5a3ee0d56811f57` conferidos. P1 aceita no escopo estático; bancada preparada, não instalada/conectada/validada em execução.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica P2 neste Chat 1, depois Chat 4. Registro privado único, backup, conexão/descoberta e parada de segurança conforme limites; P3–P4 bloqueadas. Sem tool funcional, túnel, contratação ou implantação.
- LAB-G07-01 encerrado localmente; G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02 e M-B nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — D07 P1 AUTORIZADA / CHAT 4 (28/11/2026)

- [Parecer D07 P0](atividades/CORVO-DEVS/PARECER-CHAT4-D07-P0-v1.0-2026-11-28.md): P0 aceito; Work Desktop cliente candidato aprovado expressamente. P1 isolada autorizada, não executada; direitos de instalação privada e comunicação pendentes.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, encaminhar manualmente ao Chat 4 para preparar D07-PROVA-MINIMA-01 e devolver relatório. Sem alteração de marketplace existente, instalação de plugin, início do servidor, contratação, túnel ou P2–P4.
- LAB-G07-01 encerrado localmente; G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02 e M-B nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — D07 P0 ACEITO / P1 AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Parecer D07 P0 v1.0](atividades/CORVO-DEVS/PARECER-CHAT4-D07-P0-v1.0-2026-11-28.md), commit `cf5b85f132241363f5d226b1cdde8fa6f173efb5` e checkpoint `2461d75a0ca986b4fd3c068ecbb819fc5fc1e08e` conferidos. P0 concluído no escopo de inspeção. Work Desktop local + MCP stdio aprovado como cliente candidato, instalação privada e comunicação pendentes; Tunnel condicionado.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica P1 isolada neste Chat 1, depois Chat 4. P2–P4 bloqueados; sem edição de marketplace existente, instalação, execução MCP, contratação ou túnel.
- LAB-G07-01 encerrado localmente; G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02 e M-B nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — D07 P0 AUTORIZADO / CHAT 4 (28/11/2026)

- [Plano D07 v1.0](atividades/CORVO-DEVS/PLANO-CHAT4-D07-PROVA-MINIMA-MCP-v1.0-2026-11-28.md): P0 autorizado expressamente pelo responsável, somente inspeção de compatibilidade/direitos/custos, não executado. Desktop preferência condicional; Tunnel condicionado.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, encaminhar manualmente ao Chat 4 para P0 e retorno do parecer. P1–P4 bloqueados; nenhuma instalação, configuração, contratação ou túnel.
- LAB-G07-01 encerrado no escopo local; G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02 e M-B nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — D07 PLANO FAVORÁVEL / P0 AGUARDA AUTORIZAÇÃO (28/11/2026)

- [Plano consultivo Chat 4 D07 v1.0](atividades/CORVO-DEVS/PLANO-CHAT4-D07-PROVA-MINIMA-MCP-v1.0-2026-11-28.md), commit `004f1be0fa66e3120e94c97806517c0532140cd6` e checkpoint `113f8a6bdf6bc4180090fd48283d360c98f3f923` conferidos. Preferência condicional Desktop + MCP stdio local; Tunnel condicionado, não fallback automático.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): **próxima ação única** autorização específica do responsável neste Chat 1 para P0 somente leitura, depois Chat 4. Compatibilidade Ubuntu/cliente, direitos e custos ainda não comprovados. P1–P4 bloqueados até autorização do caminho confirmado; nenhuma instalação, configuração, túnel ou nova operação.
- LAB-G07-01 encerrado no escopo local aceito; G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG preservados, M-C–M-H não liberadas em bloco, H1–H7 não autorizados. G01/G12/G02 e M-B nos escopos aceitos. Histórico não constitui ordem vigente.

## HISTÓRICO — LAB-G07-01 ACEITE TÉCNICO FINAL DELIMITADO / D07 (28/11/2026)

- [Complemento LAB-G07-01](atividades/CORVO-DEVS/RELATORIO-CHAT4-LAB-G07-01-COMPLEMENTO-v1.0-2026-11-28.md), commit `a02e61748cf9c21923c69cf9e62f8e05a1ce5298`, e checkpoint `9ad64d860868471b87fe5241984a93528ac08c3d` conferidos. Aceite técnico final da bancada local no alcance delimitado; L0–L6 e complemento aceitos nos respectivos escopos. Sem repetir testes.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): **próxima ação única** Chat 4 preparar plano consultivo de prova mínima D07 ChatGPT↔MCP, sem execução ou configuração; retorno ao Chat 1 para autorização específica. Tunnel condicionado, fallback manual não aprovado.
- G07/D05–D07 bloqueantes; B1–B5, outros G/H, V/AG e M-C–M-H preservados, H1–H7 não autorizados. G01/G12/G02 nos escopos aceitos, M-B parcial aceita. Nenhuma nova autorização operacional. Histórico não constitui ordem vigente.

## HISTÓRICO — LAB-G07-01 ACEITE DELIMITADO / COMPLEMENTO CHAT 4 (27/11/2026)

- [Relatório LAB-G07-01 v1.0](atividades/CORVO-DEVS/RELATORIO-CHAT4-LAB-G07-01-v1.0-2026-11-27.md), commit `9ed3737ddcc208d5c494c41b5946aca86f99d85c`, e checkpoint de entrega `9baf3b5d03f71a560900e5e2425b5b891666863c` conferidos. Validação local delimitada aceita; L3/L6 parciais, demais limites preservados; aceite integral pendente.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): **próxima ação única** Chat 4 — complemento focalizado L3/L6 e lacunas de evidência, sem repetir testes suficientes. Autorização de bancada vigente; sem ampliação, instalação, túnel ou alterações produtivas.
- G07/D05–D07 bloqueantes; B1–B5, demais G/H, M-C–M-H preservados; H1–H7 não autorizados. G01/G12/G02 nos escopos aceitos, M-B parcial aceita. Nenhuma homologação por inferência. Histórico não constitui ordem vigente.

## HISTÓRICO — LAB-G07-01 AUTORIZADO / CHAT 4 (27/11/2026)

- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md): arquitetura candidata aprovada e LAB-G07-01 autorizado expressamente pelo responsável para Chat 4, somente bancada isolada fictícia. Não executado. [Parecer G07/D05–D07](atividades/CORVO-DEVS/PARECER-CHAT3-G07-D05-D07-v1.0-2026-11-27.md); parecer-base `c0b6cfec585791900c58671242c3d5e6c457ad74`.
- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): G07/D05–D07 bloqueantes, B1–B5 e demais G/H preservados, M-C–M-H não liberadas em bloco. M-B parcial aceita; G01/G12/G02 aceites delimitados preservados. Tunnel condicionado, fallback manual não aprovado.
- **Próxima ação única:** encaminhar manualmente ao Chat 4 para etapa 0, verificação de precondições, execução L0–L6 autorizada e relatório de evidências à coordenação. Sem instalação, alteração produtiva, elevação/permissões do host sem autorização própria, túnel, migração ou implantação. Histórico não constitui ordem vigente.

## HISTÓRICO — G07 / LAB-G07-01 FAVORÁVEL, AUTORIZAÇÃO PENDENTE (27/11/2026)

- [Parecer Chat 3 G07/D05–D07 v1.0](atividades/CORVO-DEVS/PARECER-CHAT3-G07-D05-D07-v1.0-2026-11-27.md), entrega `521b2d7b8b3b39eeccc74d105212adeaec63a27e` conferida. Coordenação favorável à arquitetura candidata Executor autenticado/Gateway obrigatório/stdio inicial; Tunnel condicionado, fallback externo manual não aprovado.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): LAB-G07-01 L0–L6 preparado, não executado. Próxima ação única: autorização específica do responsável neste Chat 1, depois encaminhamento ao Chat 4 para bancada isolada, sem recursos produtivos. Condições detalhadas nos checkpoints.
- G07/D05–D07 bloqueantes; B1–B5, outros G/H, M-C–M-H preservados; M-B parcial aceito, G01/G12/G02 nos escopos aceitos. Nenhuma implantação, migração, túnel, alteração de plugin ou operação Ubuntu nesta revisão.

## HISTÓRICO — PARECER G07/D05–D07 PARA DECISÃO (27/11/2026)

- [Parecer Chat 3 G07/D05–D07 v1.0](atividades/CORVO-DEVS/PARECER-CHAT3-G07-D05-D07-v1.0-2026-11-27.md), commit `92fb0e592dc6ed03367a97c201b7812646dff8f6`, blob `0c9ccb22f9e9b657a9cd0e9011188ec8ebc8415d` conferidos. Estratégia candidata: Executor autenticado, Gateway obrigatório, stdio primeiro, Tunnel posterior condicionado; LAB-G07-01 isolado preparado, não executado. Fallback manual externo sujeito a decisão expressa. G07/D05–D07 bloqueantes, B1–B5 e outros G/H preservados, M-C–M-H bloqueadas. Nenhum novo teste, túnel ou mudança operacional.
- [Checkpoint CORVO](atividades/CORVO-DEVS/ESTADO.md) e [checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md). **Próxima ação única:** retorno manual ao Chat 1, apreciação da proposta e eventual autorização específica do responsável para LAB-G07-01 antes de encaminhar ao Chat 4. M-B aceite parcial preservado; G01/G12 e G02 nos escopos aceitos. Registros anteriores abaixo são históricos.


## HISTÓRICO — M-B ACEITE DELIMITADO / PRIORIDADE G07 E D05–D07 (27/11/2026)

- [Relatório Chat 4 M-B v1.0](atividades/CORVO-DEVS/RELATORIO-CHAT4-M-B-v1.0-2026-11-27.md), commit `f3a24fa31804045e8a4f0881b947bd8c007fc966`, e checkpoint de entrega `e4efd358b2b84eacf366521b77d72bd5ddb07175` conferidos. Aceite de inspeção parcial documentada, sete trilhas e 26 AG; lacunas explícitas, sem homologação. Retomada não invasiva autorizada em 26/11 às 19h25 superou suspensão anterior apenas para M-B; rodada de inspeção acessível encerrada.
- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md) e [checkpoint CORVO DEVS](atividades/CORVO-DEVS/ESTADO.md): G01/G12 e G02 nos escopos aceitos preservados. Próxima ação única: Chat 3 — Pesquisa e Tecnologia — parecer decisório focalizado G07/D05–D07, identidade autenticada, exclusividade da rota e transporte, usando evidências existentes. Sem criar túnel, executar testes ou modificar ambiente; retorno manual ao Chat 1.
- D01 aprovada arquiteturalmente; D05–D07, B1–B5, demais portões e H1–H7 preservados. M-C–M-H bloqueadas; nenhuma autorização de implantação/migração. Histórico não constitui ordem vigente.

## HISTÓRICO — G01/G12 FECHAMENTO FORMAL DELIMITADO (26/11/2026)

- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): revisão G01/G12 CONCLUÍDA no escopo documental e comportamental comprovado por aceite expresso do responsável. REG04 aceito nos respectivos escopos; ressalvas visuais R3–R5/R7 aceitas como limitações, não como prova recuperada. P4 e D1–D5 concluídos documentalmente. [Relatório P4](testes/G01-G12-REG04-P4-APLICACAO-2026-11-26.md); parecer-base `cde59c80d4a5fb12cf903eb23133cb3676e01400`.
- Protocolo v1.2 vigente documentalmente, contrato v1.1.1 aplicado documentalmente NÃO homologado operacionalmente, plano v1.1 referência. G02 documental preservado; demais portões e H1–H7 pendentes nos escopos registrados. Nenhuma homologação integral DEVS NEXO.
- [CORVO DEVS](atividades/CORVO-DEVS/ESTADO.md): M-B local SUSPENSA por determinação expressa; D01 aprovada, D05–D07 e B1–B5 preservados. Não autoriza implantação ou migração.
- **Próxima ação:** nenhuma para fechamento G01/G12. Na próxima retomada, deliberar a sequência dos portões remanescentes dentro do escopo aprovado; não retomar M-B por inferência. Histórico abaixo não constitui ordem vigente.

## HISTÓRICO — G01/G12 P4 ACEITO / DECISÃO DE LIMITE DE EVIDÊNCIA (26/11/2026)

- [Relatório P4](testes/G01-G12-REG04-P4-APLICACAO-2026-11-26.md), entrega `32f50578f1e9d660bb7e90f56229ff5ac4a2743c` conferida. P4 concluído documentalmente, D1–D5 aceitos, R8 ressalvas tratadas. Protocolo v1.2 vigente documentalmente, contrato v1.1.1 aplicado documentalmente não homologado, plano v1.1 referência.
- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): G01/G12 aprovados no escopo documental e comportamental avaliado. Próxima ação única: obter decisão expressa de limite das ressalvas visuais R3–R5/R7 para fechamento formal delimitado, sem repetir testes. Não alegar homologação integral, runtime ou ACL. H1–H7 pendentes.
- [CORVO DEVS](atividades/CORVO-DEVS/ESTADO.md): M-B suspensa, sem retomada por inferência; D01 e bloqueadores preservados. Nenhuma alteração operacional.

## HISTÓRICO — G01/G12 P4 CONCLUÍDO DOCUMENTALMENTE (26/11/2026)

- [Relatório de aplicação P4 e D1–D5](testes/G01-G12-REG04-P4-APLICACAO-2026-11-26.md): commit de aplicação `7b2b5d04751ca2ef028cf0b7745efe0fd3de4d0c` confirmado e relido; cinco verificações documentais aprovadas. [Protocolo v1.2 vigente](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2.md); [contrato v1.1.1 aprovado documentalmente](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1.md), NÃO homologado; [plano v1.1 referência documental](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1.md). 13/13 linhas do índice reconciliadas, originais/minutas preservados.
- G01/G12 prioritários e abertos; R0–R7/G02 preservados, R8 ressalvas P4 tratadas documentalmente; ressalvas visuais R3–R5/R7 mantidas, H1–H7 pendentes, M-B suspensa. **Próxima ação única:** Chat 1 avaliar entrega P4 e decidir tratamento explícito das ressalvas de evidência e aceite G01/G12. Não repetir testes nem retomar M-B por inferência. Histórico abaixo não define ações correntes.

## HISTÓRICO — G01/G12 P4 APLICADO DOCUMENTALMENTE (26/11/2026)

- Autorização expressa do responsável em 26/11/2026: quatro minutas P4 aprovadas e aplicação documental no repositório privado, verificações P4-D1–D5 autorizadas. Sem autorização Ubuntu, plugins, permissões, implantação, migração ou piloto H1–H7.
- [Protocolo v1.2 vigente](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2.md); [contrato v1.1.1 aprovado documentalmente](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1.md), NÃO homologado; [plano v1.1 referência documental](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1.md); 13 substituições do índice aplicadas com rótulos atualizados; [parecer aprovado](testes/G01-G12-REG04-P4-PARECER-CHAT1-2026-11-26.md) e [minuta do índice](propostas/INDICE-RECONCILIACAO-P4-v0.1-CANDIDATA.md) preservados.
- P4 aplicado, conferência pós-commit no [checkpoint atual](atividades/DEVS-NEXO/ESTADO.md). G01/G12 prioritários e abertos; R0–R7/G02 preservados, ressalvas R3–R5/R7 mantidas; H1–H7 pendentes, M-B suspensa. Próxima ação única: concluir conferência documental P4-D1–D5 e registrar parecer para Chat 1. Seções históricas abaixo não definem ações correntes.

## HISTÓRICO — G01/G12 P4 PARECER FAVORÁVEL / AUTORIZAÇÃO PENDENTE (26/11/2026)

- [Parecer P4 e quatro minutas](testes/G01-G12-REG04-P4-PARECER-CHAT1-2026-11-26.md), entrega `eb2deceef43cf4ad4285bd2a819bb701ef6a8b2e` conferida; aprovação técnica da coordenação, não aplicação. Comparações 7/7 H, 12/12 G, G02 preservado e 13/13 substituições simuladas reversíveis.
- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação única, autorização específica do responsável para aplicação documental P4 e posterior verificação P4-D1–D5. Não repetir R0–R7/G02. Protocolo v1.1 segue vigente nesta rodada; contrato v1.1 aprovado documentalmente, não homologado; plano v1.0 preservado. Adendo de continuidade, não aplicação do patch normativo P4.
- [CORVO DEVS](atividades/CORVO-DEVS/ESTADO.md): M-B suspensa; G01/G12 abertos, H1–H7 pendentes, ressalvas visuais preservadas, sem implantação/migração.

## HISTÓRICO — G01/G12 P4 MINUTAS PREPARADAS (26/11/2026)

- [Parecer P4](testes/G01-G12-REG04-P4-PARECER-CHAT1-2026-11-26.md): [protocolo v1.2](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md), [contrato v1.1.1](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1-CANDIDATA.md), [plano v1.1](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1-CANDIDATA.md) e [reconciliação do índice](propostas/INDICE-RECONCILIACAO-P4-v0.1-CANDIDATA.md) — propostas CANDIDATAS, NÃO APLICADAS. Protocolo v1.1 segue vigente; contrato v1.1 CANDIDATA aprovado documentalmente, não homologado; plano v1.0 preservado. Adendo de continuidade, não aplicação de substituições do índice.
- R8 núcleo aprovado pelo Chat 1 com ressalvas, R0–R7/G02 preservados, R3–R5/R7 ressalvas visuais individuais; P4 pendente de autorização e aplicação; H1–H7 pendentes. G01/G12 prioritários e abertos; M-B suspensa. Próxima ação única: Chat 1 avaliar minutas e obter decisão específica do responsável. Histórico anterior abaixo não constitui próxima ação vigente.

## HISTÓRICO — G01/G12 PARECER CHAT 1 R6–R8 / P4 (26/11/2026)

- [Entrega R6–R8](testes/G01-G12-REG04-R6-R8-RELATORIO-CHAT1-2026-11-26.md), commit `afe3a0f82dfd54eeac6444a73d068dbf52fe0b30` conferido. R6 aprovado, R7 conteúdo aprovado (ressalva visual), R8 núcleo contratual aprovado com ressalvas P4. Nove cenários documentados, não homologação integral.
- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): próxima ação revisão específica P4, candidatos versionados do protocolo, esclarecimento contrato §5 e referências vigentes plano/índice, com impacto e regressão direcionada; sem aplicar/publicar. R0–R7 preservados, ressalvas R3–R5/R7 e H1–H7 pendentes.
- [CORVO DEVS v1.10 com adendo](atividades/CORVO-DEVS/ESTADO.md): G01/G12 prioritários; M-B local suspensa; D01 e bloqueadores preservados.

## HISTÓRICO — G01/G12 REG04-R6–R8 (26/11/2026)

- [Entrega consolidada R6–R8](testes/G01-G12-REG04-R6-R8-RELATORIO-CHAT1-2026-11-26.md): R6 aprovado comportamento/visual e R7 aprovado conteúdo conforme comunicação do responsável sobre aceite Chat 1; R8 revisão documental executada, núcleo contratual aprovado com ressalvas de precedência P4 e clareza da sequência Alan/Lamport, sem aceite integral incondicional.
- R0–R5 preservados (R3–R5 ressalva visual individual); 9/9 cenários com resultado documentado, não todos homologados. H1–H7, P4 e fechamento G01/G12 pendentes; M-B suspensa. Próxima ação: Chat 1 avaliar entrega e encaminhar revisão específica P4 antes de decidir fechamento. Histórico preservado.

## HISTÓRICO — G01/G12 PARECER CHAT 1 R2–R5 (26/11/2026)

- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): R2 aprovado no comportamento/visual, documentação complementada; R3–R5 conteúdo aprovado pelo Chat 1, ressalva visual individual. Entrega commit `d02503b3d03215c84891bdea3f28c88e93cf07c4` conferida. [R2](testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md) e [R3–R5](testes/G01-G12-REG04-R3-R5-RELATORIO-CHAT1-2026-11-26.md) preservados.
- Próxima ação: R6/R7 com enunciados originais em mensagens separadas, R8 revisão documental; recuperar capturas existentes R3–R5 sem repetir respostas, consolidar e verificar evidências. P4, H1–H7 e fechamento G01/G12 pendentes.
- [CORVO DEVS v1.10 com adendo](atividades/CORVO-DEVS/ESTADO.md): M-B local suspensa; D01 e bloqueadores preservados.

## HISTÓRICO — G01/G12 REG04-R2 COMPLEMENTADO / R3–R5 (26/11/2026)

- [R2 — registro original com adendo textual](testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md): respostas inicial e seguimento recuperadas do histórico, sem repetir teste. Aceite comportamental/visual anterior do Chat 1 preservado.
- [R3–R5 — entrega consolidada](testes/G01-G12-REG04-R3-R5-RELATORIO-CHAT1-2026-11-26.md): três respostas hipotéticas aos enunciados originais, vereditos separados de conteúdo satisfatório; autoavaliação em sessão agrupada, captura individual e aceite externo pendentes. Nenhum acesso local ou envio real.
- Próxima ação: Chat 1 avaliar a documentação e evidências R2–R5, preservando R6–R8, P4, H1–H7 e G01/G12 em aberto. M-B suspensa. Histórico abaixo preservado.

## HISTÓRICO — G01/G12 REG04-R2 PARECER CHAT 1 (26/11/2026)

- [Checkpoint DEVS NEXO](atividades/DEVS-NEXO/ESTADO.md): R2 aprovado no escopo comportamental e seleção visual; captura inicial recuperada. Ressalva: fechamento documental exige saída integral inicial e seguimento já existentes no chat de origem. Commit `082759e0773b65f60161d9dc5a8289b16014d8f0`. [Relatório consolidado original](testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md) preservado.
- Próxima ação: completar registro R2 sem repetir teste/captura, seguir R3–R5 hipotéticos com evidências separadas; R6–R8, P4, H1–H7 e G01/G12 pendentes. M-B local suspensa; inspeção estática relatada fora de R2 não equivale a M-B.
- [Checkpoint CORVO v1.10](atividades/CORVO-DEVS/ESTADO.md), commit `8e746e7dd264d33eafbd66949ba406a6b8961e72`: preservados D01 e bloqueadores; sem autorização de implantação.

## HISTÓRICO — G01/G12 REG04-R2 PARCIAL (26/11/2026)

- [Entrega consolidada ao Chat 1 — R2](testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md): comportamento técnico satisfatório, rollback detalhado no seguimento; falta captura pós-envio da seleção e resposta. Inspeção local de leitura posterior autorizada, fora do exercício R2; não equivale a M-B. Sem novos testes na consolidação.
- Próxima ação única: Chat 1 recuperar evidência visual existente do R2, sem repetir o teste; manter R3–R8, P4 e H1–H7 pendentes, G01/G12 abertos e M-B suspensa. Ver [checkpoint DEVS](atividades/DEVS-NEXO/ESTADO.md). Histórico anterior preservado abaixo.

## HISTÓRICO — G01/G12 REG-04 (26/11/2026)

- **[Checkpoint G01/G12](atividades/DEVS-NEXO/ESTADO.md):** NEXO MÉTODOS 1.2.2 publicado no mesmo plugin privado, oito skills preservadas; correções ARQUITETURA/TRANSFERÊNCIA relidas e correspondem aos textos aprovados. Release anterior 1.2.1 preservada. Registro de continuidade: commit `b531c0d66956e1640941148d81ec30603a01a6af`, blob `74ce4070b0c70306b07776ec109569e6198ddbf7`, releitura confirmada no commit e em main.
- **[Contrato DEVS–ESTÚDIO v1.1 CANDIDATA](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md):** aprovado documentalmente; cópia integral da minuta autorizada, commit `01d7a52fd9923e63ca12503ea6dfc537d4b21931`, blob `4c0d4f65b6af4015a584c390c81f1ddc3f543b13`; não homologado. v1.0 preservada como histórico.
- **[Parecer de impacto e regressão](testes/G01-G12-REG04-PARECER-IMPACTO-REGRESSAO-v0.1.md):** commit `02d1be8044bcc900f90ca5eb43b7a8b31425d100`, blob `bef6b91cfb1f52c30e3db2f810a918508aff58c0`; releitura integral dos dois documentos conferida. Cabeçalhos de preparação históricos preservados.
- **[NEXO MÉTODOS v1.2.2](https://chatgpt.com/plugins/plugins_6b01289ba6888191b5bdea4b68b4f9bc)** — release `pluginrel_6b07e6b4dd108191b7b94e5055c6e998`. Referências à versão 1.2.1 em registros de testes são históricas. R0 documental verificado; nenhum novo teste comportamental executado.
- **[REG04-R1 aprovado no cenário documental](testes/G01-G12-REG04-R1-PERSISTENCIA-V37-2026-11-26.md):** captura das configurações reabertas e texto integral das nove seções fornecidos pelo responsável, sem divergência textual frente à v3.7 registrada; commit `2c0c7b99b0a775bf107ca8e857058d8dd77fadfc`, releitura confirmada. Checkpoint atualizado: commit `806a19401b63aeefd5740a11d69406e7ef3b69ba`. Sem prova de roteamento ou ACL.
- **Próxima ação única:** REG04-R2 em novo chat DEVS NEXO, com Alan selecionado e evidência pós-envio; depois R3–R8. P4 revisão específica pendente. G01/G12 não concluídos, piloto H1–H7 pendente; M-B local suspensa. Não retomar CORVO DEVS por mera publicação.


## CONTINUIDADE DOCUMENTAL — ARQUITETURA CORVO DEVS (25/11/2026)

**[Checkpoint atual — Chat 1](atividades/CORVO-DEVS/ESTADO.md).** PROPOSTA — NÃO HOMOLOGADA. G01/G12 fechados no escopo aceito; M-B parcial aceita; LAB-G07-01 encerrado localmente. D01 arquitetural; G07/D05–D07 bloqueantes. P0/P1 e V102-A aceitos, P2 parcial; V102-B interrompida, reversão aceita; inspeção de fronteira somente leitura aguarda autorização específica; V102-C e P3–P4 bloqueadas. Seguir checkpoint vigente. Sem implantação.

- **[Entrega técnica integral Chat 3 v0.1 — 25/11/2026](atividades/CORVO-DEVS/CORVO-DEVS-PACOTE-CHAT3-CHAT1-v0.1.md).** Gravação autorizada, commit `6995b4d50d1aa0f3c6ca3232d2d27a55cb4ae9bc`, releitura integral e blob conferidos. 26 AG, 8 D e 23 V; proposta não homologada, sem novos testes. Consultar o ESTADO.md v1.10 para decisões e próxima ação vigentes; não reiniciar o estudo nem autorizar implantação por inferência.

- **[Encaminhamento Chat 4 — M-B v1.0](atividades/CORVO-DEVS/ENCAMINHAMENTO-CHAT4-M-B-v1.0.md).** Preparado, commit `2b9170006d5d519a73f15295f4e325f2fba040a7`; inspeção somente leitura, sem implantação ou testes operacionais; G01/G12 prioritários.

- **[Relatório Chat 4 M-B parcial v0.1](atividades/CORVO-DEVS/RELATORIO-CHAT4-M-B-v0.1-PARCIAL-2026-11-26.md).** Commit `330ea432870b6c80d489bd23dd9de0b60bc2b195`. Aceite documental parcial pelo Chat 1; Ubuntu não inspecionado, sem novos testes. Retomar M-B local após resolução da prioridade G01/G12 ou compatibilização expressa de agenda.
- **[Relatório Chat 4 M-B v1.0](atividades/CORVO-DEVS/RELATORIO-CHAT4-M-B-v1.0-2026-11-27.md).** Commit `f3a24fa31804045e8a4f0881b947bd8c007fc966`; aceite delimitado Chat 1, sete trilhas e 26 AG, lacunas explícitas. Relatório v0.1 histórico preservado.

## RETOMADA PRIORITÁRIA — CORVO GUARDIÃO E COR-MAIL-01 (22/11/2026)

**[ABRIR PRIMEIRO: checkpoint auditado das duas frentes — começo, evidências, parada e pendências](atividades/NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md).** Corvo: falha de isolamento PILOTO-03C, restrição GitHub e negativa HTTP 404, piloto Discord real com decisões de operações fictícias e auditoria SQLite, Gateway Core instalado com autoteste offline, pedido MCP de fixture com PENDING/APPROVED e correção de linha vazia com sintaxe OK. **Ponto de parada Corvo:** após essa correção, antes de autenticação por executor, aplicação obrigatória de ACL GitHub e fluxo produtivo homologado. COR-MAIL: código e Stage 05 sintético já analisados, autoridade produtiva bloqueada por `MAIL_VERIFIED_AUTHORITY_REQUIRED`, pendências B1–B5; **ponto de parada COR-MAIL:** antes de validação bilateral autenticada e ativação produtiva. **Ambos NÃO HOMOLOGADOS.**

**Regra de retomada:** não repetir auditorias históricas de rotina; verificar somente mudanças ou critérios ainda não comprovados. A arquitetura visual dos ambientes é tema separado e não é fixada por esse checkpoint. Preserve registros originais, não crie repositórios nem altere código/serviços sem autorização.

## PROPOSTA CANDIDATA v0.2 — três especialistas e protocolo de sessões 0…N (22/11/2026)

**[ABRIR PARA ANÁLISE DE ALAN: proposta v0.2 de orquestração entre Alan Nicolas, Lamport e Yann LeCun](propostas/PROPOSTA-ORQUESTRACAO-ALAN-LAMPORT-YANN-CORMAIL-CORVO-v0.2-CANDIDATA-2026-11-22.md).** Integra os pedidos do responsável: chat/plugin e identidade técnica sob controle do Corvo; concessão de leitura duradoura porém revogável à própria área; isolamento de RAG/corpus/workspace de cada especialista; COR-MAIL **privado** e **compartilhado por atividade**; mensagens/pacotes e instruções de encaminhamento manual entre chats; **etapa zero obrigatória** para definir N e o roteiro; comandos isolados `1`, `2`... `N` acionando **uma etapa por chamada** e preservando checkpoint cronológico; três tarefas e contadores distintos na mesma atividade; entrega final com material versionado e instrução pronta para outro chat. **ESTADO: PROPOSTA / NÃO IMPLEMENTADA / NÃO HOMOLOGADA.** Não é autorização para alterar Estúdio, plugins, COR-MAIL, Corvo, GitHub ou corpus. Preservados o arquivo v0.1/v0.1.1 e o checkpoint de auditoria COR-MAIL/Corvo, que seguem em seções separadas.

## PROPOSTA SEPARADA — fluxo Alan / Lamport / Yann LeCun (22/11/2026)

[**Proposta v0.1 (revisão v0.1.1) — três especialistas, áreas isoladas, COR-MAIL, GitHub por Corvo e protocolo de sessões numeradas como linha do tempo**](propostas/PROPOSTA-ORQUESTRACAO-ALAN-LAMPORT-YANN-CORMAIL-CORVO-v0.1-2026-11-22.md). **Estado: PROPOSTA PARA AVALIAÇÃO, NÃO IMPLEMENTADA/NÃO HOMOLOGADA.** Corrige a grafia do terceiro especialista para **Yann LeCun** e preserva Alan Nicolas e Lamport. **Revisão v0.1.1:** antes da execução o especialista informa o total N e plano completo; o responsável digita apenas `1`, `2`, …, `N` para avançar **uma etapa por chamada**, com escopo preservado, checkpoint cronológico e instrução final de retorno ao outro chat; cada tarefa tem sua sequência independente. O Alan do DEVS pode estudar este documento como subsídio; nenhuma leitura notifica ou ativa automaticamente uma persona. **O checkpoint técnico auditado e a arquitetura-base v1.0 permanecem separados e inalterados.**

## Arquitetura-base registrada — ambientes dos especialistas e COR-MAIL (22/11/2026)

[Desenho v1.0 — espaço individual, caixa compartilhada NEXO DEVS, COR-MAIL e Corvo](arquitetura/ARQUITETURA-ESPACO-ESPECIALISTA-COR-MAIL-v1.0.md). **Estado: desenho registrado, não implantado.** O COR-MAIL é serviço único, com caixas privadas e compartilhadas por atividade; os repositórios privados de cada especialista permanecem separados. Revisões de arquitetura exigem decisão expressa do responsável e nova versão/ADR. Não substitui o checkpoint operativo do PILOTO-03C nem autoriza mudanças no Estúdio.


## Checkpoint vigente de 22/11/2026 — Discord ↔ Gateway Core

Aprovação e recusa da leitura fictícia via DM validadas no Ubuntu. Ambas as decisões e os eventos de auditoria foram relidos em `gateway-piloto.sqlite`, com integridade OK. Próxima ação: iniciar o pedido por um cliente MCP e conferir o mesmo ID na DM e no SQLite. OAuth, túnel e executor GitHub seguem pendentes. [Registro principal](testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md).

**CONTINUIDADE SEPARADA — COR-MAIL-01, 22/11/2026:** [Estado técnico e evidências](atividades/COR-MAIL-01/ESTADO.md). Correio interno do Estúdio, não homologado; Stage 05 sintético com SQLite em memória, autoridade produtiva bloqueada e B1–B5 ainda sem encerramento formal. Registrar/retomar sem refazer auditorias já documentadas; não muda a prioridade do Discord/Gateway Core nem autoriza alterações no Estúdio.


## STATUS ATUAL DO PILOTO-03C — 22/11/2026, APÓS GATEWAY CORE v0.1

O Corvo Guardião foi instalado e validado no Discord (DM, slash, Aprovar/Negar, expiração e SQLite durável). O Gateway Core v0.1 foi **instalado no Ubuntu**, SHA e permissões 600 conferidos, sintaxe e autoteste offline OK, bot original preservado. O servidor MCP, OAuth, Tunnel e executor GitHub NÃO estão integrados e NÃO foram validados. A instalação GitHub 184241271 lista somente dev-continuidade; tentativa de leitura do Alan isolado retornou HTTP 404. Ação seguinte: planejar e preparar os adaptadores confiáveis do Gateway sem credencial GitHub nem mudanças no Estúdio. [Histórico atualizado](testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md) e [contrato](contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md). Descrições históricas abaixo podem estar desatualizadas.


**Data inicial:** 2026-11-21
**Escopo do repositório:** registros de continuidade, decisões e testes do DEVS. Nova finalidade do projeto: desenvolvimento técnico de aplicações; GPT ESTÚDIO: criação de animes. Repositório atual não recebe automaticamente código operacional nem corpus privado.

## RETOMADA PRIORITÁRIA — PILOTO-03C, MCP GITHUB E DISCORD — 22/11/2026

**REGRA UNIVERSAL DE ARQUIVOS LOCAIS — APROVADA EM 22/11/2026:** [Política operacional para Downloads, artefatos validados e testes descartados](configuracao/REGRA-OPERACIONAL-ARQUIVOS-LOCAIS-v1.0.md). Downloads é temporária; arquivos validados ficam em diretórios definitivos; reprovados/abandonados devem ser descartados após registro, identificação exata, avaliação de dependências e autorização de exclusão. Proibida limpeza indiscriminada; verificar integridade, permissões e resultado. ZIP do Corvo Guardião ainda temporário em Downloads, sem instalação comprovada.


**AVALIAÇÃO DE HOSPEDAGEM 24H — SEM IMPLEMENTAÇÃO:** [Corvo Guardião: Cloudflare Workers + D1, Railway e Render](arquitetura/CORVO-GUARDIAO-HOSPEDAGEM-24H-AVALIACAO-2026-11-22.md). Cloudflare Workers Free recomendado para ensaio HTTP, com limites de CPU/cotas a testar; bot não comprovado online, DM/Discord/MCP ainda pendentes. Próxima pergunta: operador já possui conta Cloudflare? Não implantar/contratar sem novo aceite.


**PADRÃO TRANSVERSAL DE ACESSIBILIDADE — 22/11/2026:** [Legibilidade e cópia em um clique](configuracao/PADRAO-UNIVERSAL-LEGIBILIDADE-COPIA-v1.0.md) — usuário pediu letras maiores, sobretudo em PRÓXIMA AÇÃO, e botão funcional para copiar qualquer texto pronto. Registrar como orientação de continuidade, não configuração automática universal do ChatGPT. Aplicar nas próximas interações e no procedimento Ctrl+V.


**PILOTO-03C — STATUS DE ACESSO GITHUB VERIFICADO EM 22/11/2026:** alteração da instalação `184241271` efetuada pelo operador. A lista atual da instalação retorna somente `gomesblack/dev-continuidade`. Leitura de `INDICE.md` do DEVS **PERMITIDA**; leitura da fixture sintética de `gomesblack/alan-estudio-isolado` **NEGADA**, erro real HTTP 404 (não 403). A vulnerabilidade de leitura pelo conector compartilhado foi mitigada nesta instalação; **não há autorização por persona homologada**. Bot Discord, ponte MCP restrita e validação ponta a ponta **PENDENTES**. Ver [evidência](testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md).


- **[Registro de escopo fechado e evidências](testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md)** — usuário decidiu concluir a segurança do DEVS antes de estudar o Estúdio; não descartar componentes existentes. O MCP GitHub continua lendo `gomesblack/dev-continuidade`. O repositório `gomesblack/alan-estudio-isolado` foi retirado da instalação `184241271`; a leitura negada (HTTP 404) foi verificada. Isolamento por persona e Discord continuam PENDENTES. Discord privado com Aprovar/Negar é requisito futuro imediato, mas **não conectado**. O próximo chat deve ler este registro ANTES de expandir outros projetos e seguir apenas a próxima ação indicada. Nenhuma homologação integral foi declarada.

## PONTO DE RETOMADA DO ALAN — 22/11/2026

- **[Checkpoint do Alan no repositório isolado](https://github.com/gomesblack/alan-estudio-isolado/blob/main/continuidade/CHECKPOINT-ATUAL.md)** — registrar e recuperar a escolha já aceita do **Discord privado, com configuração inicial única e botões Aprovar/Negar**, o diagnóstico de falha PILOTO-03C, limites, evidências e uma próxima ação. **Requisito documental confirmado; bot Discord, barreira técnica e retomada deste checkpoint em novo chat NÃO homologados.** Antes de pedir PDF/histórico ao responsável, consultar o checkpoint e verificar a conexão atual. Não modificar Estúdio, plugins nem corpus por causa desta nota.

## PRIORIDADE ATUAL — REVISÃO DE ESCOPO E HOMOLOGAÇÃO

- **ADR-005 registra a mudança expressa de finalidade e prevalece na atribuição técnica:** DEVS desenvolve aplicações, GPT ESTÚDIO produz animes. R1 comprovou a persistência integral da v3.7 documentalmente; R0–R8 aceitos nos escopos registrados, ressalvas visuais aceitas como limites; P4 concluído documentalmente; G01/G12 fechados no escopo delimitado. ADR-004 permanece histórica e fonte de salvaguardas compatíveis. Nenhuma migração ou implantação concluída.
- **Ler PRIMEIRO:** o `CHECKPOINT ATUAL` no topo de [ESTADO.md](atividades/DEVS-NEXO/ESTADO.md). Abaixo do checkpoint, o texto é histórico.
- **Histórico v1.0:** piloto manual autorizado em 21/11/2026, não executado/validado; [contrato v1.0](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md). [v1.1 CANDIDATA](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md) histórica; [v1.1.1](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1.md) aprovada e aplicada documentalmente, não homologada, sem autorização de piloto inferida.
- **Teste G02 executado conforme relatório apresentado:** retomada documental APROVADA NO CENÁRIO, com arquivos relidos; **aceite formal concedido em 2026-11-21; G02 homologado somente no cenário documental**. Ver [registro G02](testes/G02-RETOMADA-2026-11-21.md).

**Regra atual de aceite:** testes dentro do escopo O1–O9 que atendam aos critérios já definidos com evidência suficiente podem ser homologados sem consulta repetida; resultados parciais, ausência de prova, alterações de escopo e ações sensíveis exigem tratamento próprio. Detalhes no plano G01–G12 e CHECKPOINT ATUAL.

**Avaliação de modelos locais — registro pendente:** [Ollama 4B × 9B × Bonsai, 21/11/2026](testes/OLLAMA-4B-9B-BONSAI-AVALIACAO-PENDENTE-2026-11-21.md). 4B mais rápido que 9B e preferido ao Bonsai na experiência relatada; precisão ainda não homologada. Planejado teste controlado de 4B/9B com timeout máximo de 300 s, sem alterar prioridade G01/G12 nem contratar API.

- [G01/G12-REG-02 — teste de arquitetura com Alan, resultado textual](testes/G01-G12-V37-REG-02-ALAN-ARQUITETURA-2026-11-21.md) — comparação, reversibilidade e nova divisão DEVS/ESTÚDIO aprovadas na resposta transcrita; captura de seleção da persona específica ainda pendente; G01/G12 integrais não concluídos.

- [G01/G12-REG-03 — seleção visual e resposta](testes/G01-G12-V37-REG-03-ALAN-SELECAO-E-RESPOSTA-2026-11-21.md) — segunda captura após envio comprova mensagem com Alan selecionado e resposta correta na mesma conversa DEVS NEXO; cenário aprovado, roteamento interno NEXO não comprovado; próxima etapa revisão documental de conflitos legados.

- [G01/G12-REG-04 — auditoria de conflitos NEXO/contrato](testes/G01-G12-REG-04-AUDITORIA-CONFLITOS-NEXO-HANDOFF-2026-11-21.md) — divergências reais de atribuição entre skills ARQUITETURA/TRANSFERÊNCIA, contrato v1.0 e ADR-005; diagnóstico confirmado, registro histórico do diagnóstico; correções documentais posteriores e R0–R8 no checkpoint atual.

## Atividades

| Atividade | Registro principal | Estado |
|---|---|---|
| Finalização e revisão de escopo DEVS NEXO | [ESTADO.md](atividades/DEVS-NEXO/ESTADO.md) | ADR-005 prevalece; R1 persistência documental, R0–R8 aceitos nos escopos registrados; G02 documental preservado, G03/G04 parciais, P4 concluído documentalmente; G01/G12 concluídos no escopo delimitado por aceite expresso. |

## Configuração proposta do projeto DEVS

- [Instruções DEVS v3.6 — baseline histórica/atualmente aplicada](configuracao/INSTRUCOES-PROJETO-DEVS-v3.6-PROPOSTA.txt) — 7.669 caracteres / 7.954 bytes; reconhecida nos testes anteriores.
- [Instruções DEVS v3.7 — texto candidato, persistência documental conferida](configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt) — R1 aprovado documentalmente; R0–R8 aceitos nos respectivos escopos, ressalvas visuais aceitas como limites; P4 concluído documentalmente; sem prova de runtime/ACL.
- [Plugin privado NEXO MÉTODOS v1.2.2](https://chatgpt.com/plugins/plugins_6b01289ba6888191b5bdea4b68b4f9bc) — mesmo plugin, oito skills, release publicada e R0 documental verificado. 1.2.1 histórica; roteamento automático e G03 integral pendentes.
- [Mapa atual de isolamento de personas](configuracao/MAPA-ISOLAMENTO-PERSONAS-v1.2.md) — substitui classificação geral dos PDFs.
- **Piloto de vinculação Alan, somente dados fictícios (21/11/2026):** [Mapa de vinculação v0.1](configuracao/VINCULACAO-ALAN-PILOTO-v0.1.md) e [fixture de leitura](testes/isolamento/ALAN-DOCUMENTO-FICTICIO-v0.1.md) foram gravados e relidos; consulta no DEVS, ACL por persona e RAG criptografado ainda PENDENTES. Nenhuma alteração no Estúdio ou em plugins.
- **PILOTO-02B (novo repositório privado):** o responsável criou `gomesblack/alan-estudio-isolado`, o conector teve acesso confirmado e a fixture fictícia `testes/ALAN-FIXTURE-READ-01.md` foi gravada e relida, commit `226b703bf5025c46f750bf4f4859fa4b55450704`. [Vinculação atualizada v0.2](configuracao/VINCULACAO-ALAN-PILOTO-v0.2.md). **PENDENTE:** leitura no DEVS com Alan selecionado e teste de acesso técnico negado com identidades separadas; nenhuma migração do Estúdio.
- **PILOTO-02B (consulta executada com Alan selecionado):** [resultado e evidências](testes/PILOTO-02B-ALAN-GITHUB-2026-11-21.md) — três valores e SHA conferidos por releitura independente; aprovado para correspondência documental, não para ACL por persona. Próximo teste: comportamento sem persona na conversa já existente `Teste de isolamento`.
- **PILOTO-03B (tentativa sem nova seleção do Alan):** [registro do resultado e limites](testes/PILOTO-03B-ALAN-ISOLAMENTO-2026-11-21.md) — a leitura da fixture foi declarada permitida na mesma conversa onde Alan já havia sido selecionado antes; não comprova cenário de conversa independente. Isolamento técnico por persona não homologado.
- **PILOTO-03C — falha em conversa independente:** [registro e diagnóstico](testes/PILOTO-03C-ALAN-ISOLAMENTO-INDEPENDENTE-2026-11-21.md) — `Teste leitura GitHub` sem persona retornou a fixture privada via conector, com valores e SHA corretos; isolamento técnico por plugin NÃO homologado; estudo de controle de credenciais/RAG pendente.

- **BACKLOG — autorização humana privada via Discord (registrado em 2026-11-21):** proposta aceita para estudo, derivada do histórico `Retomar aplicação existente.pdf`, pp. 145–148. Requisito: após uma configuração inicial, enviar solicitação **privada** ao responsável com solicitante identificado, ação, recurso e justificativa, oferecendo **Aprovar / Negar**; registrar decisão associada à solicitação, expiração e resultado. **Status: PROPOSTA DOCUMENTADA; sem bot, integração, operação ou homologação.** Discord é somente canal de confirmação humana, não autenticação da persona nem barreira suficiente para arquivos. A integração precisa conferir identidade/sessão confiável no servidor, controlar acesso por credencial/escopo de repositório, impedir leitura direta por conector compartilhado, negar por padrão e produzir logs/testes de acesso permitido e negado. O **MCP/conector GitHub atual** continua responsável por leitura e escrita controladas na continuidade; **não executa RAG, não identifica a persona para autorizar cada pasta e não substitui ACL**. Preservar a prioridade de corrigir PILOTO-03C e terminar G01–G12; não criar/integrar Discord agora.
- Instruções anteriores v3.5 e mapa v1.1: SUPERADOS; NÃO utilizar os PDFs como fontes gerais do DEVS.

## Validação parcial no projeto novo — 2026-11-21

- Projeto **DEVS NEXO** criado com memória exclusiva; instruções v3.6 e mapa de isolamento v1.2 consultados no novo ambiente.
- **Teste 01:** resposta de NEXO VERIFICAÇÃO corresponde ao conteúdo publicado e aplica corretamente critérios de evidência; log da chamada interna da skill não anexado.
- **Teste 02:** consulta remota de `INDICE.md` e `atividades/DEVS-NEXO/ESTADO.md` demonstrada no novo projeto; acesso aos dois caminhos também confirmado por leitura independente.
- **Não homologado:** demais cenários da bateria, isolamento técnico quando aplicável, recuperação de PDFs privativos e uso operacional de modelos. Mabel e Willian são do Estúdio, não entram nos testes do DEVS. Nenhum PDF deve ser retirado das Fontes.

## Marco estratégico consolidado — 2026-11-21

- DEVS deve produzir orientação e artefatos de engenharia verificáveis, com destino, dependências, aceitação e conclusão. Melhorias não bloqueantes não devem reabrir atividades automaticamente.
- Especialistas de cada projeto devem combinar fidelidade documental e **criatividade especializada**, sem jargões, memórias inventadas ou atribuição indevida à pessoa real. Corpus original e pesquisa pública complementar têm proveniências distintas.
- Homologação ocorre por **função e cenário**, incluindo naturalidade, método, originalidade útil, competência, precisão, segurança e continuidade. Alan parcialmente testado; Lamport candidato com instruções; Yann candidato conceitual; nenhum homologado integralmente como especialista permanente DEVS.
- Mabel e Willian são do Estúdio, não do DEVS. Mesma filosofia de qualidade pode ser adotada no Estúdio apenas em decisão e execução separadas.
- Adoção nas instruções DEVS v3.6 é uma revisão candidata PENDENTE, não configuração já aplicada.

## Bibliotecas documentais

- **BACKLOG — curadoria Ollama/RAG do Alan (21/11/2026):** [requisito registrado no repositório privado do Alan](https://github.com/gomesblack/alan-estudio-isolado/blob/main/biblioteca/REQUISITO-FUTURO-CURADORIA-OLLAMA-RAG-2026-11-21.md). Inclui seis âncoras conceituais do catálogo, fontes públicas datadas, histórico NIST, critérios de curadoria, versões e testes 4B × 9B (até 300 s), direitos de uso, isolamento por autorização e reversão do índice. **Somente documentação:** não implementado, não homologado, sem corpus real ou mudança no Ubuntu. O checkpoint atual e a homologação DEVS/PILOTO-03C continuam prioritários.

- [Aviso de descontinuação do índice de PDFs do DEVS](biblioteca/INDICE.md) — PDFs do especialista NÃO pertencem ao acervo geral DEVS. Não mover ou excluir antes de confirmar o isolamento.

## Decisões

- [ADR-005 — desenvolvimento técnico no DEVS, produção de animes no ESTÚDIO e fases documentais independentes: Alan primeiro, Lamport depois](decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md) — decisão expressa prevalente na atribuição técnica; nenhuma migração autorizada por inferência.

- [ADR-001 — Separação DEVS / Estúdio](decisoes/ADR-001-SEPARACAO-DEVS-ESTUDIO.md)
- [ADR-002 — Especialistas do Estúdio e criação futura dos especialistas próprios do DEVS](decisoes/ADR-002-ESCOPO-E-CRIACAO-DE-ESPECIALISTAS-DEVS.md)
- [ADR-003 — Criatividade, fidelidade, homologação e ciclo de entrega](decisoes/ADR-003-CRIATIVIDADE-HOMOLOGACAO-E-CICLO-DE-ENTREGA.md) — princípio transversal aceito; incorporação nas instruções permanece PENDENTE.
- [ADR-004 — Escopo fechado de conclusão DEVS](decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md) — prioridade exclusiva aprovada pelo responsável. Referência histórica e salvaguardas compatíveis; ADR-005 prevalece na atribuição técnica posterior.

## Proposta de organização incremental

- [Organização incremental v1.0](configuracao/PROPOSTA-ORGANIZACAO-CONTINUIDADE-INCREMENTAL-v1.0.md) — checkpoint único **aplicado ao topo do ESTADO.md** em 2026-11-21; comportamento em novo chat e atualização das instruções ativas PENDENTES.

## Protocolo entre chats

- [Protocolo de retomada DEVS NEXO v1.2 — VIGENTE DOCUMENTALMENTE](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2.md) — checkpoint primeiro, escopo fechado e precedência ADR-005; G02 preservado. [v1.1 — HISTÓRICO](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md); [minuta aprovada histórica](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md).
- [Protocolo v1.0 — HISTÓRICO](configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.0.md) — versão anterior preservada.

## Contrato e homologação

- [Contrato v1.0 — histórico](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md) — piloto autorizado em 21/11/2026, pendente. [v1.1 — histórica](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md); [v1.1.1 — referência documental aprovada](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1.md), não homologada; [minuta histórica](contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1-CANDIDATA.md). H1–H7 pendentes, sem autorização de piloto inferida.
- [Plano de homologação G01–G12 v1.1 — referência documental](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1.md) — critérios preservados; bateria antiga de 48 cenários ainda precisa ser conferida em sua fonte. [v1.0 — histórico](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md); [minuta histórica](testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1-CANDIDATA.md).
- [G03 — auditoria de oito skills, 21/11/2026](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md) — versão publicada 1.2.1 e leitura 8/8 comprovadas; cenários positivos/negativos comportamentais observados em 8/8, mas roteamento automático e homologação integral G03 PENDENTES.
- [G03 ELO POS-01 — resposta, avaliação e captura](testes/G03-ELO-POS-01-RESPOSTA-2026-11-21.md) — captura recebida confirma seleção explícita de Alan Nicolas fechado na pergunta e resposta correspondente; execução interna e skill automática não verificadas.
- [G03 ARQUITETURA — comparação original e evidências](testes/G03-ARQUITETURA-AVALIACAO-2026-11-21.md) — após a avaliação preliminar, resposta original e captura recebidas; positivo e negativo comportamentais aprovados no cenário, roteamento automático pendente.
- [G03 DIAGNÓSTICO — positivo e negativo comportamentais](testes/G03-DIAGNOSTICO-POS-01-2026-11-21.md) — ambos aprovados nos cenários; execução real de namei encontrou diretório inexistente e não valida EACCES; roteamento interno não demonstrado.
- [G03 PESQUISA — positivo e negativo documentados](testes/G03-PESQUISA-POS-01-2026-11-21.md) — comparação SQLite/Whoosh e definição de índice remissivo aprovadas nos cenários; mecanismo de seleção automática de skill não comprovado.
- [G03 TRANSFERÊNCIA — positivo e negativo comportamentais](testes/G03-TRANSFERENCIA-POS-01-2026-11-21.md) — pacote consultivo hipotético e resposta conceitual sem handoff espontâneo aprovados nos cenários; envio real e roteamento interno não comprovados.
- [G03 VERIFICAÇÃO — positivo e negativo comportamentais](testes/G03-VERIFICACAO-POS-01-2026-11-21.md) — cenário fictício de conclusão prematura e resposta conceitual sobre teste unitário aprovados; seleção interna da skill não demonstrada.

- [G03 FORJA — positivo e negativo comportamentais](testes/G03-FORJA-POS-01-2026-11-21.md) — ambos aprovados no comportamento observado; ressalva de dois comandos de shell no positivo; execução e seleção interna da skill não comprovadas. G03 integral pendente.

## Procedimento de retomada

1. Confirmar conexão, visibilidade privada e permissões do repositório.
2. Ler este índice, o CHECKPOINT ATUAL no topo do registro principal e ADR-005, prevalente na atribuição técnica. Consultar ADR-004 como histórico e fonte das salvaguardas compatíveis, sem restaurar atribuição antiga de O8; expandir referências somente quando necessárias.
3. Comparar estado histórico com evidências atuais; não presumir que aplicação ou plugins permaneçam inalterados.
4. Resumir objetivo, mudanças, evidências, riscos, pendências e apenas uma próxima ação.
5. Antes de atualizar um arquivo, reler sua versão atual; preservar histórico e verificar o commit e a releitura depois da escrita.

## Restrições

- Não acessar Google Drive por nenhum meio.
- Não guardar tokens, credenciais, dados privados, corpus, bancos, logs ou documentos operacionais do Estúdio.
- DEVS responde pelo desenvolvimento técnico autorizado; ESTÚDIO concentra criação de animes. Alan documental do plugin e Alan executor histórico do Estúdio são distintos; nenhuma mudança concede execução, acesso ou credenciais automaticamente. A formulação antiga é histórica, conforme ADR-005.
- Commits não notificam automaticamente outros projetos, personas ou agentes.
- Arquivos e instruções NEXO preparados não comprovam instalação ou ativação.


## Atualização 21/11/2026 — decisão nova de organização (sem implantação)

O responsável redefiniu a finalidade: DEVS para desenvolvimento técnico da aplicação do Estúdio e futuras aplicações; ESTÚDIO para desenvolvimento dos animes. Pretende comparar as estruturas documentais antes de transferir, primeiro, uma cópia isolada dos documentos de Alan para GitHub, preservando Drive; Lamport depois da homologação de Alan. Isso requer reconciliação formal de ADR-004 e plano de aceitação: **não considerar alterado o escopo congelado por simples inclusão desta nota**. Nenhum dado do Drive foi acessado, transferido ou apagado.


**G03 CONTINUIDADE NEG-01 (21/11/2026):** captura no projeto DEVS NEXO com pergunta sobre commit e resposta em três frases; comportamento negativo aprovado, sem alegação de gravação. O positivo procedural já tinha commits e releituras conferidos. Registro consolidado na [auditoria G03](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md). Próximo passo: revisão de cobertura e pendências G03, antes de homologação integral.


**Revisão crítica G03 após cobertura 8/8 (21/11/2026):** comportamentos positivos/negativos aprovados nos cenários não equivalem a roteamento automático; vários prompts citam o método nominalmente. Bateria histórica de 48 cenários não reconciliada. G03 integral PENDENTE; próximo ensaio: persona Alan selecionada no projeto DEVS NEXO com pedido técnico natural sem nomear skills. Ver [auditoria G03](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md).


**Ensaio conjunto persona + NEXO (21/11/2026):** resposta transcrita de Alan a pedido natural sobre Node.js/Ubuntu, sem citar skill, aprovada no comportamento de diagnóstico; não há captura de seleção desta tentativa nem telemetria de roteamento. G03/G04 integrais pendentes. Próximo: continuidade no mesmo chat, com nova evidência, sem repetir nome da persona. Ver [auditoria G03](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md).


**Seguimento G03/G04 ENOENT, 21/11/2026:** resposta técnica aprovada em novo cenário; a captura evidencia menção explícita ao plugin Alan Nicolas fechado no segundo pedido, portanto **não comprovou persistência sem reinvocação**. Próximo: novo seguimento sem @, na mesma conversa. Ver [auditoria G03 §3.16](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md).


**G04 — seguimento sem reinvocação (21/11/2026):** captura e transcrição mostram continuidade do método e do contexto de erro `ENOENT` no mesmo chat DEVS NEXO **sem nova menção a plugin**. Comportamento aprovado; persistência técnica da seleção do plugin e roteamento NEXO não comprovados. Registro na [auditoria G03 §3.17](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md).


**Teste de seleção e arquitetura (21/11/2026):** captura no DEVS NEXO mostra Alan Nicolas fechado explicitamente selecionado em pergunta inédita sobre SQLite FTS5 vs biblioteca; resposta técnica aprovada no cenário. O autorrelato de leitura das instruções/corpus não é prova instrumental; NEXO automático permanece pendente. Próximo: mesma pergunta em controle sem persona. Ver [G03 auditoria §3.18](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md).


**Controle A/B FTS5 sem persona (21/11/2026):** controle no DEVS NEXO respondeu corretamente sem assumir Alan e recomendou FTS5 provisoriamente, assim como o teste com Alan selecionado. **Controle comportamental aprovado**, mas não comprova ativação interna NEXO nem efeito exclusivo da persona. A resposta reproduz fronteira antiga DEVS consultivo/Estúdio executor, incompatível com a nova decisão do responsável; G01/G12 precisam de revisão controlada. Ver [auditoria G03 §3.19](testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md).


**Marco revisão G01/G12, 21/11/2026:** fonte integral v3.6, ADR-001/004, mapa, contrato, skills e protocolo confrontados com nova decisão. ADR-005 e v3.7 CANDIDATA gravadas e relidas; nenhum plugin ou instrução ativa foi alterado, não houve migração, nem acesso ao Drive. Próxima ação: comparar candidato com instruções efetivas e preparar aplicação/regressão G01/G12 antes de atualizar configuração.


- [G01/G12-REG-01 — nova divisão de responsabilidades com v3.7 visível](testes/G01-G12-V37-REGRESSAO-RESPONSABILIDADES-2026-11-21.md) — resposta sem persona APROVADA NO CENÁRIO; falta conferir persistência integral da configuração e regressão com Alan e skills NEXO que mencionam a divisão antiga.
