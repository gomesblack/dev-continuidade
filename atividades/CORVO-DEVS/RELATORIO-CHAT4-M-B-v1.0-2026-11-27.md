# CORVO DEVS — CHAT 4 → CHAT 1 — Relatório consolidado M-B
**Versão:** 1.0 | **Data:** 27/11/2026 | **Estado:** ENTREGA DOCUMENTAL PREPARADA PARA ACEITE DA COORDENAÇÃO — INSPEÇÃO PARCIAL COM LACUNAS EXPLÍCITAS; NÃO HOMOLOGADA.

## 1. Missão, autorização e alcance
Inventariar o ambiente existente por inspeção não invasiva, sem implantar ou repetir pilotos. Encaminhamento v1.0 de 26/11; D01 aprovada exclusivamente arquiteturalmente. Após suspensão anterior, responsável autorizou expressamente a retomada M-B em 26/11 às 19h25: exclusivamente inspeção não invasiva, preservando portões/bloqueadores e sem repetir verificações. G01/G12 formalmente encerrados no escopo documental/comportamental comprovado, com ressalvas visuais R3–R5/R7 aceitas. Não equivale a homologação integral. G02 documental preservado; demais G nos estados próprios, G07 não homologado; H1–H7 não autorizados. M-C–M-H bloqueadas. Nenhuma autorização de implementação.
Origem da evidência local: saídas e capturas fornecidas pelo operador no Chat 4, não execução remota independente pelo assistente. Zero novos testes operacionais V01–23 ou pilotos. Nenhum serviço iniciado/interrompido, banco aberto, instalação, alteração de código/configuração/permissão, download de modelo, benchmark, treinamento, criação de túnel/app/token ou acesso ao Google Drive nesta inspeção; apenas leitura local e gravação documental autorizada no GitHub. Clipboard usado para transportar resultados sanitizados. Não copiar código operacional, capturas, logs brutos, corpus ou credenciais ao repositório.

## 2. Fontes e rastreabilidade
- [Índice](../../INDICE.md), consultado integralmente na entrada original; não reauditar links por rotina.
- [Encaminhamento M-B v1.0](ENCAMINHAMENTO-CHAT4-M-B-v1.0.md), blob 1cd28170bc37be5184ed27b5936eccc849fa5a89, relido; critérios e escopo a–g.
- [Checkpoint CORVO](ESTADO.md), baseline imediatamente anterior a esta entrega: blob 2e1b27f9b8ce58714a8e0cce92978b28a8cf75b4, commit 1b9f21b67f21f8cde56057ff1043e71ad1912293; adendos precedem rótulos históricos.
- [Checkpoint DEVS NEXO](../DEVS-NEXO/ESTADO.md), blob 2846ce0c986996f8cad8f97195d16f4f2fdb4f7e, fechamento delimitado G01/G12; sua suspensão M-B histórica superada exclusivamente pela autorização posterior registrada no CORVO.
- [Pacote Chat 3 v0.1](CORVO-DEVS-PACOTE-CHAT3-CHAT1-v0.1.md), blob 5635397a357b3a2cbcb594c998a49bb679e636b9, commit 6995b4d50d1aa0f3c6ca3232d2d27a55cb4ae9bc; consultadas seções/matrizes pertinentes AG/V/D, sem reabrir pesquisa inteira. Original permanece intacto.
- [Relatório anterior M-B parcial](RELATORIO-CHAT4-M-B-v0.1-PARCIAL-2026-11-26.md), commit 330ea432870b6c80d489bd23dd9de0b60bc2b195, blob ccda77c76de505ddd83cb1579672e9332094f700; preservado.
- [Retomada Guardião/COR-MAIL](../NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md), blob d387712598e061813f6935ead4a3de25a065c88e; [COR-MAIL-01](../COR-MAIL-01/ESTADO.md), blob cff7df8cb3a75d798fe4b744552e34e09d97a51f; [Ollama](../../testes/OLLAMA-4B-9B-BONSAI-AVALIACAO-PENDENTE-2026-11-21.md), blob d293b7110e3307f77d7fb47fcdb0bab5a8a29868. Históricos.
- [REG04-R2](../../testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md), blob 317771da45cd504305821d7fe6d89a6cff657bf3; listagens anteriores raiz/src e buscas específicas não repetidas.
- Evidência local 27/11, registrada nos commits 1413aef9f82ee3c95205266ed231094e2c7c9a7c (driver/Gateway), 400f477e31851b95d9df5c562801adaefd1d52bb (permissões/COR-MAIL), bed3a1a99c17cea7e8fafe6293b2ce234804a0cc (composição COR-MAIL), 69aef39289df186356c29c97b9974ff41297f12b (hardware), 118b01584cc81b95662f53a7c8e3a0a111977bc4 (Plus), 1b9f21b67f21f8cde56057ff1043e71ad1912293 (interface MCP). Nova evidência visual Platform às 09h49 descrita abaixo.
- Documentação oficial dirigida consultada em rodadas anteriores de 27/11: https://help.openai.com/pt-br/articles/12584461-connecting-custom-mcp-servers-in-chatgpt e https://developers.openai.com/api/docs/guides/secure-mcp-tunnels (referências do checkpoint; não reconsulta geral nesta consolidação). Permissões, suporte de cliente e custos mutáveis devem ser reconfirmados antes de implementação.
- O09/O10/O02/P01, 11 critérios, 90 IDs históricos, ressalvas de proveniência e NOTA 04 permanecem nas fontes canônicas; não afirmar cotejo integral independente dos originais.

## 3. Inventário a–g e evidências
| Trilha | COMPROVADO no alcance observado | HIPÓTESE / NÃO VERIFICADO |
|---|---|---|
| A — Ubuntu/driver | Caminho existente /home/gomes/Documentos/Estudio/app/driver. Tentativa de leitura package.json na raiz retornou FileNotFoundError; find até profundidade 3, com exclusões, não encontrou os manifestos pesquisados. app.mjs contém seis importações node: e dez locais; os dez módulos referenciados estão presentes, incluindo quatro mail, Ollama e host sintético. Análise regex não detectou imports externos diretos nos onze arquivos examinados. | Dependências dinâmicas/transitivas, versão declarada do driver, runtime efetivo, configurações e funcionamento não atestados. Reuso preferível a reconstrução; nenhum manifesto criado. |
| B — Gateway | Diretório histórico encontrado; módulos Discord adapter (600/5448 B), Core (600/17183 B), piloto (600/7471 B), bot original (600/10024 B), MCP stdio (664/10012 B). Dois hashes de referência (Core e bot) iguais aos históricos. Home 750 e três diretórios superiores 700, mesmo proprietário/grupo, sem links nos elementos examinados. Busca delimitada em /proc não identificou processos dos três scripts do próprio usuário. | MCP 664 não comprova exposição efetiva; acesso entre executores no mesmo UID, ACL, privilégios e outros processos não verificados. Versão/revisão MCP, configuração não secreta completa, hash do adapter/piloto/MCP e teste pós-patch fim a fim pendentes. Não alterar permissões. |
| C — COR-MAIL | Leitura estática: autoridade produtiva contém erro MAIL_VERIFIED_AUTHORITY_REQUIRED; app usa requireEffectFence:true, mas admite host criado com db ou preexistente; serviço durável default false e permite ausência de fence quando opcional. Quando presente, fence aceita somente retorno booleano true. Transações BEGIN IMMEDIATE/COMMIT/ROLLBACK e MAIL_COMMIT_UNKNOWN presentes; envio/resposta/encaminhamento passam por lockedEffect dentro da transação nos trechos vistos. | Não atestada mesma conexão host/writer, cobertura integral de efeitos, revogação, assinatura real ou recuperação. B1/B3 críticos; B2/B4/B5 pendentes. Não alterar barreira. |
| D — Hardware/Ollama | i3-3250 3,50 GHz, 4 CPUs lógicas; RAM 15,56 GiB total/12,87 disponível; disco 456,35 GiB total/228,14 livres; GPU AMD Lexa PRO PCI 1002:699f, VRAM 2 GiB. Node e Ollama no PATH; pacote nodejs 24.22.3-1nodesource1 instalado. Manifestos 4B e 9B Q4_K_M em local padrão do serviço Ollama. | Versão efetiva do binário Node/Ollama, pesos completos, diretórios personalizados do daemon, aceleração, desempenho e Bonsai exato não verificados. 4B referência provisória, 9B candidato; sem seleção. |
| E — Plataforma | Capturas 27/11: 05h03 Plus US$20/mês; 09h34 plugins Alan/GitHub instalados; 09h38 formulário MCP personalizado, URL/Túnel e OAuth visíveis; 09h49 seção Tunnels da organização OpenAI Platform acessível, lista vazia, botões criar e baixar cliente exibidos. GitHub leitura/escrita documental comprovada pelos commits. | Permissões efetivas Manage/Use, workspace associado, instalação de cliente, custos/créditos, autenticação, conexão e descoberta de tools não demonstrados. Botão não é prova de permissão de mutação. Nenhum túnel criado. |
| F — Integração/segurança | Candidatos de transporte e pontos de controle mapeados abaixo com base em A–E e história. Conector GitHub documental ativo; piloto stdio/Discord fictício e negativa 404 são históricos, não reexecutados. | D05/D06/D07 continuam bloqueantes; não há principal autenticado por plugin nem exclusividade de rota comprovados; sem integração atual. |
| G — Prioridade/recuperação | G01/G12 encerrados no alcance aceito; retomada M-B expressa posterior; continuidade Git confirmada; requisitos de recuperação abaixo. | Backup/restore, laboratório, RPO/RTO, revogação preservada e rollback reais não verificados/não executados. Outros portões preservados. |

**Diferenças frente ao relatório parcial e histórico:** dois hashes Gateway iguais; módulos e contexto de permissões agora observados; COR-MAIL confirma presença das barreiras e risco da composição opcional (não teste); manifestos 4B/9B e hardware agora identificados; plano e recursos MCP/Tunnel visíveis e seção Platform acessível, lista vazia, corroborando ausência de túnel exibido no momento da captura. Não inferir que não houve outras mudanças; não afirmar integridade dos módulos sem hash de referência. A tentativa inicial de package.json assumiu localização incorreta; corrigida por busca delimitada. Primeira releitura de bed3a1a9 retornou versão anterior; segunda consulta no commit/main confirmou a atualização.

## 4. F — mapa de caminhos e fronteiras
| Caminho | Evidência | Dependência / risco |
|---|---|---|
| ChatGPT → GitHub direto | Leitura/escrita do repositório documental autorizado | Não confere identidade de especialista. Histórico de acesso cruzado via conector, mitigação delimitada e 404; não sondar repositórios protegidos nem ampliar instalação. |
| Cliente local → MCP stdio → Guardião | Arquivo presente; piloto sintético histórico | Cliente/revisão, patch, autenticação, escopos e efeito real não verificados. |
| ChatGPT → Secure MCP Tunnel → cliente local → MCP | Opções de interface e seção Platform observadas; arquitetura de transporte documentada | Candidato para evitar publicação direta de endpoint de entrada. Requer direitos de organização/workspace, cliente compatível, autenticação do serviço e revisão de exposição/escopos; não confere principal individual. |
| ChatGPT → endpoint HTTPS MCP | Opção URL visível | Endpoint, TLS, proteção e exposição não verificados; não publicar portas/serviços nesta fase. |
| Executor externo autenticado iniciado pelo operador → Gateway → recurso protegido | Alternativa arquitetural anterior | Caso identidade do plugin não seja demonstrável, restringir plugin a análise sem privilégio; execução manual externa não prova origem no plugin. Mudança de fluxo exige decisão própria. |
| Discord ↔ Guardião / COR-MAIL | Piloto histórico de decisão fictícia; barreiras estáticas atuais | Discord não autoriza tecnicamente nem identifica executor; COR-MAIL não invoca plugins; efeitos reais bloqueados. |

**Recomendação candidata:** preservar driver, Core e COR-MAIL, avaliar primeiro identidade/autorização no Executor e exclusividade da rota, depois compatibilidade de transporte stdio/túnel. Não criar aplicativo paralelo. Não adotar túnel como decisão definitiva antes da aprovação e evidência dos portões. Modelo local e inferência não devem possuir credenciais protegidas por conveniência. Custos: somente preço Plus exibido; não calcular custo API/túnel, nem recomendar upgrade ou aquisição de hardware sem medição e necessidade.

## 5. D01–D08 e B1–B5
| ID | Estado / condição que permanece |
|---|---|
| D01 | APROVADA arquiteturalmente. Etapa 0 própria de avaliação no destino 2A, proporcional ao risco; decisão final do usuário; implementação/validação pendentes. |
| D02 | Proposta aceita, sem aprovação definitiva: ACK autenticado, durável e correlacionado. |
| D03 | Proposta aceita: checkpoints versionados, recuperação verificável. |
| D04 | Proposta aceita: idempotência, expiração/reenvio controlado; parâmetros pendentes. |
| D05 | BLOQUEANTE: principal individual verificável, credencial e escopo no servidor; OAuth ou nome da persona não bastam. |
| D06 | BLOQUEANTE: impedir contorno por conectores, endpoints alternativos, permissões e armazenamento; ALLOW/DENY futuros reais. |
| D07 | BLOQUEANTE: integração híbrida efetiva, compatibilidade MCP e autenticação; interface não é conectividade. |
| D08 | Proposta aceita: decisão humana correlacionada, aplicada pelo Guardião. |
| B1 | CRÍTICO: mesmo estado/conexão entre autorização e writer não obrigatório demonstrado. |
| B2 | Pendente: Ed25519 individual ponta a ponta. |
| B3 | CRÍTICO: default false permite host sem fence; caminho principal exige true, sem prova de exclusividade. |
| B4 | Pendente: revogação e consentimento efetivos. |
| B5 | Pendente: migração, backup/restore, reinício e commit incerto; presença de código não comprova recuperação. |

## 6. Rastreabilidade AG-01–26 (impacto de inventário, não nova avaliação tecnológica)
Todos os requisitos e testes originais permanecem no pacote Chat 3. Classificação original: AG-04 documentada em alcance delimitado; outros 25 condicionais, sem promoção. V01–23: zero novas validações. Preservar também 11 critérios originais, 90 IDs históricos sem presumir equivalência e seis cenários D01.
| AG | Impacto / lacuna desta fase |
|---|---|
| AG-01 | Plugins instalados/selecionáveis observados; identidade versionada e separação técnica ainda pendentes. |
| AG-02 | Ambiente e modelos candidatos inventariados; especialização medida não verificada. |
| AG-03 | Permissões locais e histórico GitHub mapeados; ACL por principal não comprovada. |
| AG-04 | Nenhum novo teste de contexto; classificação documental anterior preservada. |
| AG-05 | Módulos SQLite/continuidade identificados; memória por agente não demonstrada. |
| AG-06 | Experiência recuperada como registro histórico; nenhum aprendizado validado. |
| AG-07 | Módulo corpus presente; ingestão/retrieval e proveniência efetivos não verificados. |
| AG-08 | Git documental versionado confirmado; promoção de procedimentos e regressão futuras. |
| AG-09 | Inspeção humana por etapas executada; não prova iniciativa autônoma de agente. |
| AG-10 | Gateway presente, D05/D06/D08 pendentes para controle de efeitos. |
| AG-11 | COR-MAIL estático inventariado; entrega bilateral/ACK não demonstrados. |
| AG-12 | Checkpoints Git relidos; recuperação transacional/backup não testados. |
| AG-13 | Recursos locais e interface visíveis; manifesto autoritativo do Executor pendente. |
| AG-14 | Nenhuma alteração de persona; integridade de identidade e controle de escrita não testados. |
| AG-15 | Decisão Discord histórica, sem correlação de efeito real nesta fase. |
| AG-16 | Zero novos testes/benchmarks, avaliação independente futura. |
| AG-17 | D01 aprovada no papel; procedimento Orien ainda não implementado. |
| AG-18 | Fluxo de etapas preservado; máquina de estados do Executor não verificada. |
| AG-19 | Estado técnico/entrega/encerramento separados no registro, não em runtime demonstrado. |
| AG-20 | Fence/transações localizadas; reenvio, idempotência/expiração e reconciliação não testados. |
| AG-21 | Rotas mapeadas; principal, deny-by-default e prevenção de contorno não comprovados. |
| AG-22 | Registro somente metadados; compartilhamento mínimo por COR-MAIL não validado. |
| AG-23 | Requisitos futuros de backup/rollback mapeados; restauração não executada. |
| AG-24 | CPU/RAM/VRAM e manifestos conhecidos; treinamento não indicado sem lacuna mensurada e autorização. |
| AG-25 | Nenhuma promoção de competência C0–C3. |
| AG-26 | Limites de dados preservados; retenção/exclusão, ACL e recuperação não testadas. |

## 7. G — próximos portões candidatos (não autorizados por esta entrega)
Antes de qualquer alteração, inventário de versão/config não secreta pertinente, ambiente de laboratório segregado com fixtures não produtivas, identificação individual e autoridade do Executor, política deny-by-default e prova negativa de contorno. Preservar barreira COR-MAIL até tratar B1/B3 e demais bloqueadores. Avaliar cliente/protocolo/túnel com permissões efetivas e autorização específica; primeiro prova mínima de transporte sem recursos protegidos, depois testes de segurança autorizados. Propor gates com sequência e critérios ao Chat 1; não executar nesta fase nem modificar M-C–M-H.
Backup futuro: delimitar arquivos/configuração e SQLite, preservar schema/versões, cópia consistente por método suportado com segredos separados e acesso mínimo; registrar integridade, destino, RPO/RTO e dependências. Restauração deve ser provada em ambiente isolado, incluindo revogações e ausência de duplicação de efeitos; rollback de código não desfaz efeitos externos, requer reconciliação/compensação autorizadas. Nenhum backup ou restore executado. Sem alteração de dados.
**Invariantes preservados:** 12 componentes originais, quatro identidades candidatas Orien/Féron/Vigra/Lúmen, invocação humana e etapas 0/1…N, 2A D01 e 2B nova 0, checkpoint inicial opcional/final obrigatório, sete estados conceituais conforme O10, distinção entre conclusão, entrega/ACK e encerramento. Nenhuma nova entidade aprovada.

## 8. Veredito e retorno
Inspeção acessível consolidada em sete trilhas, com lacunas de inventário (versões efetivas, configuração não secreta completa, direitos efetivos Platform), além de lacunas operacionais deliberadamente fora do escopo. Portanto **INSPEÇÃO PARCIAL COM LACUNAS EXPLÍCITAS; ENTREGA DOCUMENTAL PARA ACEITE**, não homologação, não liberação de implantação. Não repetir capturas/listagens/testes já suficientes; novas inspeções apenas por lacuna material, mudança ou decisão específica. Não pedir mais ação de operador nesta rodada.
**PRÓXIMA AÇÃO ÚNICA:** Chat 1 receber e avaliar este relatório, decidir se aceita o alcance delimitado M-B e ordenar os portões remanescentes (incluindo D05/D06/D07, B1–B5 e demais G/H). Nenhuma M-C–M-H automática. Entrega manual por referência GitHub; commit não notifica outro chat.
