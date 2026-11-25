# CORVO DEVS — Investigação tecnológica e plano técnico candidato

**Entrega Chat 3 → Chat 1 | v0.1 | 25/11/2026 | PREPARADO PARA APRECIAÇÃO — NÃO HOMOLOGADO**

## Parecer executivo

Recomendo arquitetura híbrida, condicionada à comprovação de identidade técnica: ChatGPT e quatro plugins individuais como interface de análise e invocação humana; Executor e Gateway Guardião como fronteira de operações protegidas; COR-MAIL como mensageria durável; SQLite e recuperação documental local por agente; GitHub para continuidade autorizada; Discord para decisão humana correlacionada; Ollama como motor local candidato, não requisito de uso em todas as atividades. Preservar o driver existente. Se ChatGPT não fornecer identidade técnica distinta vinculável a cada executor, restringir os plugins à análise não privilegiada e exigir execução por contexto externo autenticado, iniciado manualmente. Não degradar AG-03/21 para conseguir integração.

A decisão é uma recomendação, não implantação. A pesquisa não usou Google Drive, não abriu os notebooks privados, não fez comandos no Ubuntu, não gerou credenciais, não alterou plugins ou repositórios, não executou treinamento ou testes. A única operação remota privada foi leitura documental do repositório de continuidade. O arquivo é uma cópia de trabalho transferível manualmente; não é recebimento confirmado. A invocação explícita e o acesso às instruções da persona e métodos foram observados nesta sessão; não há telemetria de roteamento interno ou comprovação de ACL por persona. O corpus âncora privado externo não foi consultado.

### Mapa da entrega

| Entrega | Classificação | Seção |
|---|---|---|
| A. Inventário de fontes | proposta derivada (inventário factual) | A |
| B. Matriz AG-01–26 | original recuperado da seção K (anexo), análise nova | B |
| C. Capacidades OpenAI | proposta derivada de documentação oficial | C |
| D. Plugins/agentes | proposta derivada das fichas Chat 2 | D |
| E. MCP | recomendação nova | E |
| F. Ollama | proposta derivada + recomendação nova | F |
| G. Aplicação existente | proposta derivada de registros históricos | G |
| H. Arquitetura técnica | proposta derivada + recomendação nova | H |
| I. Memória/RAG/treinamento | proposta derivada + recomendação nova | I |
| J. Auth/ACL | recomendação nova, complementa piloto | J |
| K. D01–D08 | enunciados recuperados em anexo; parecer novo | K |
| L. Alternativas/custos/riscos | recomendação nova | L |
| M. Implantação futura/rollback | recomendação nova | M |
| N. Testes | V01–V23 recuperados; verificações propostas | N |
| O. Lacunas | IDs recuperados e atualização derivada | O |
| P. Checkpoint | proposta derivada | P |

## A. Inventário de fontes e alcance

### A.1 Documentação de entrada

- R1 — CORVO-DEVS-PACOTE-CHAT2-CHAT1-v0.1.md (25/11/2026), integral fornecido, especialmente C, E–M. SHA-256 `8f6f94d31ba29c544734246ec24366a2971f8a00620931ccba613ddba16b3e26`. Reproduzimos K e L sem renumerar; demais análises são derivadas. Não equivale aos originais O01–O10.
- R2 — encaminhamento Chat 1 v1.0 (25/11/2026), recebido nesta conversa: 12 componentes, 26 AG, oito D, onze enunciados recuperados da Matriz 6.B, limites e entrega. Texto da Matriz integral e seção 10 Mestre ainda não acessíveis.
- R3 — Texto colado.txt, 611 linhas (relato anterior de Chat 2), em especial 216–473 e 475–551. SHA-256 `ffb64cff8c0a0b245164e65d7ef424699cfaa5be2bf16cf026c2c795855ebdbb`. Registra conferência anterior de D e seleção preliminar; não substitui documento mestre.
- R4 — DEVS — Mapa de proveniência e isolamento de fontes v1.2. SHA-256 `28cc926f400e9b595515d12aa90975fa6fcc277436089827f4620ed5dc5fc992`. Fronteira real, sem corpus no GitHub comum, sem acesso ao Drive.
- Originais ainda não reabertos diretamente: Documento Mestre, Matriz de Rastreabilidade integral, Mapa Textual, Notas 01–05, Especificações 01/02 COR-MAIL e P01 Porta-Voz v0.3 integral. A redação original desses contratos prevalece sobre qualquer campo candidato neste estudo. As duas URLs NotebookLM fornecidas são localizadores, não evidência de acesso.

### A.2 GitHub privado — leituras nesta sessão

Repositório `gomesblack/dev-continuidade`, privado, branch padrão main, leitura confirmada pelo conector. A resposta de metadados indica permissões amplas para a conexão (incluindo push/admin); isso não foi usado para escrever e não prova ACL individual. Não acessar a área isolada alheia para repetir testes negativos já registrados.

| ID | Registro | Proveniência / resultado |
|---|---|---|
| G1 | [INDICE.md](https://github.com/gomesblack/dev-continuidade/blob/main/INDICE.md) | índice consultado; prioridade G01/G12, pilotos históricos |
| G2 | [ESTADO DEVS-NEXO](https://github.com/gomesblack/dev-continuidade/blob/main/atividades/DEVS-NEXO/ESTADO.md) | blob `17ed511f25e9a23334179a2083e76a0454430cc7`; revisão e homologação parcial |
| G3 | [checkpoint 24/11](https://github.com/gomesblack/dev-continuidade/blob/main/atividades/CORVO-DEVS/CHECKPOINT-TRANSICAO-4-CHATS-2026-11-24.md) | blob `6958a8173075f462df7dacc1bb30aa8df2820a13`; commit [e96272d94bc13c071386d11a6d6a5697322c8eb9](https://github.com/gomesblack/dev-continuidade/commit/e96272d94bc13c071386d11a6d6a5697322c8eb9) localizado, lista o arquivo; texto interno ainda diz salvamento pendente (estado redacional antigo, não ausência do arquivo). Não alterado. |
| G4 | [Retomada consolidada 22/11](https://github.com/gomesblack/dev-continuidade/blob/main/atividades/NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md) | blob `d387712598e061813f6935ead4a3de25a065c88e`; seção piloto recuperada |
| G5 | [COR-MAIL-01 ESTADO](https://github.com/gomesblack/dev-continuidade/blob/main/atividades/COR-MAIL-01/ESTADO.md) | blob `cff7df8cb3a75d798fe4b744552e34e09d97a51f`; código apresentado, B1–B5 |
| G6 | [Ollama 4B/9B/Bonsai](https://github.com/gomesblack/dev-continuidade/blob/main/testes/OLLAMA-4B-9B-BONSAI-AVALIACAO-PENDENTE-2026-11-21.md) | blob `d293b7110e3307f77d7fb47fcdb0bab5a8a29868`; relato não benchmark |
| G7 | [Contrato Gateway MCP v0.1](https://github.com/gomesblack/dev-continuidade/blob/main/contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md) | blob `e922e9614f07540d35ad635ea1ae15ea5168c468`; contrato candidato, não implantação |

### A.3 Fontes públicas oficiais efetivamente consultadas

Data de consulta de **todas** as referências S: 25/11/2026. Páginas vivas sem release explícito são identificadas pela data de consulta (versão do produto instalado NÃO VERIFICADA). As revisões explícitas são indicadas. Links são primários; não pressupõem disponibilidade na conta. Algumas páginas foram consultadas por trechos indexados, não por leitura integral.

| ID | Mantenedor / documento | Versão ou recorte |
|---|---|---|
| S01 | OpenAI — [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) | página vigente, memória e limites |
| S02 | OpenAI — [GPTs in ChatGPT](https://help.openai.com/en/articles/8554407-gpts-in-chatgpt) | página vigente, configuração e FAQ memória |
| S03 | OpenAI — [Plugin architecture](https://developers.openai.com/plugins/concepts/plugins), [Skills](https://developers.openai.com/plugins/concepts/skills), [Build skills](https://developers.openai.com/plugins/build/skills), [Package](https://developers.openai.com/plugins/build/plugins) | docs vigentes, manifesto/skills |
| S04 | OpenAI — [Custom MCP in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt), [Add custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server) | disponibilidade, autenticação, seleção e configuração |
| S05 | OpenAI — [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) | docs vigentes; permissões e rede |
| S06 | OpenAI — [API overview](https://developers.openai.com/api/docs), [tools](https://developers.openai.com/api/docs/guides/tools), [MCP tools](https://developers.openai.com/api/docs/guides/tools-connectors-mcp), [integrations/observability](https://developers.openai.com/api/docs/guides/agents/integrations-observability), [Agents MCP](https://developers.openai.com/api/docs/guides/agents-api/tools/mcp), [approvals](https://developers.openai.com/api/docs/guides/agents-api/sessions/approvals) | Responses/Agents API/SDK, ferramentas e tracing |
| S07 | OpenAI — [Conversation state](https://developers.openai.com/api/docs/guides/conversation-state) | docs vivas |
| S08 | OpenAI — [Retrieval](https://developers.openai.com/api/docs/guides/retrieval) | vector stores, busca |
| S09 | OpenAI — [Data controls](https://developers.openai.com/api/docs/guides/your-data) | tabela retenção por endpoint |
| S10 | OpenAI — [Deprecations](https://developers.openai.com/api/docs/deprecations), [Model optimization](https://developers.openai.com/api/docs/guides/model-optimization) | cronograma 2026/2027; avisos de 07/05 e 03/06/2026 |
| S11 | OpenAI — [Pricing](https://developers.openai.com/api/docs/pricing) | tarifas em USD, variáveis por modelo/serviço |
| S12 | MCP — [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports), [Security](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices), [Release](https://blog.modelcontextprotocol.io/posts/2026-07-28/) | revisão 2026-07-28; piloto local histórico 2025-11-25 |
| S13 | GitHub — [Installation tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app), [Permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), [REST installations](https://docs.github.com/en/rest/apps/installations) | docs vigentes, API 2026-03-10 exibida em exemplos |
| S14 | Discord — [Interactions](https://docs.discord.com/developers/interactions/receiving-and-responding) | docs vigentes; versão do bot local pendente |
| S15 | SQLite — [Backup API](https://sqlite.org/backup.html), [WAL](https://sqlite.org/wal.html), [FTS5](https://sqlite.org/fts5.html) | páginas vigentes; versão e extensão do runtime pendentes |
| S16 | Ollama — [Linux](https://docs.ollama.com/linux), [API](https://docs.ollama.com/api/introduction), [FAQ](https://docs.ollama.com/faq), [licença do runtime](https://github.com/ollama/ollama/blob/main/LICENSE) | documentação local vigente; versão binária pendente |
| S17 | Ollama — [Tool calling](https://docs.ollama.com/capabilities/tool-calling), [Structured outputs](https://docs.ollama.com/capabilities/structured-outputs), [Context](https://docs.ollama.com/context-length), [Embeddings](https://docs.ollama.com/capabilities/embeddings) | docs vigentes |
| S18 | Ollama — [Modelfile](https://docs.ollama.com/modelfile), [Import](https://docs.ollama.com/import) | docs vigentes; compatibilidade exata pendente |
| S19 | Ollama — [Qwen3.5 registry](https://registry.ollama.com/library/qwen3.5), [tags](https://registry.ollama.com/library/qwen3.5/tags), [licença 4B](https://registry.ollama.com/library/qwen3.5%3A4b/blobs/50cbab8a892c) | tags 4B/9B mutáveis; 4B blob Apache-2.0 consultado |
| S20 | Hugging Face — [PEFT LoRA](https://huggingface.co/docs/peft/package_reference/lora), [quantização](https://huggingface.co/docs/peft/developer_guides/quantization), [TRL SFT Trainer](https://huggingface.co/docs/trl/sft_trainer) | docs vivas, versão a fixar após hardware |
| S21 | Promptfoo — [Configuration](https://www.promptfoo.dev/docs/configuration/guide/), [assertions](https://www.promptfoo.dev/docs/configuration/expected-outputs/) | docs vigentes; alternativa de eval local |
| S22 | OpenAI — [Building MCP servers](https://developers.openai.com/api/docs/mcp), [MCP server concept](https://developers.openai.com/plugins/concepts/mcp-server) | segurança, servidor e extensão |

As fontes S são suficientes para avaliação de capacidade e alternativas, não para homologar a composição nem fixar versão instalada. Foi recuperado um recorte de tarifas Standard, não a tabela integral de todos os modelos e serviços; não se verificou orçamento de hardware, plano do operador nem licença de cada peso/modelo de treinamento; não atribuir números falsos. Revalidar links, versões, custos e licenças no portão de implantação.

## B. Matriz tecnológica AG-01–AG-26

A seção K de R1 está preservada no Anexo 1, com agente/componente, origem P/O, capacidade original, dados e acesso, dependências e aceite. A matriz complementar abaixo é indexada pelo MESMO ID; as duas tabelas formam uma única matriz lógica (join pelo AG-ID). Referências S resolvem tecnologia, documentação, versão e data. Não confundir fontes O/P citadas por R1 com originais diretamente consultados. Todos os testes são FUTUROS, definidos em N; todos os requisitos permanecem operacionalmente pendentes.

**Legenda:** D = DOCUMENTADA (mecanismo diretamente descrito, composição e resultado ainda não validados); C = CONDICIONAL (exige integração, acesso, política ou avaliação); NV = NÃO VERIFICADA; I = INCOMPATÍVEL (somente quanto à solução delimitada). Custo/complexidade: B baixo (reuso/configuração, sem aquisição incremental de software local presumido); M médio (adaptador, armazenamento, engenharia); A alto (segurança, implantação, treinamento ou avaliação intensiva). Valores monetários parametrizados em L. Custos não equivalem a orçamento aprovado.

| ID | Tecnologia/ambiente e fonte | Dependências e permissões adicionais | Limitação, alternativa e risco | Custo/complexidade; aceite específico e teste | Estado |
|---|---|---|---|---|---|
| AG-01 | Plugin/skill versionado ChatGPT (S03), manifesto externo em Executor; alternativa GPT (S02) | versão imutável, leitura por perfil, edição humana separada | voz estável é teste comportamental, não autenticação; prompt compartilhado perde fronteira | B/M; comparar versão e resposta em sessões novas, rejeitar perfil trocado; V02/V20 | C |
| AG-02 | 4 skills distintas e ferramentas allowlisted; API/SDK ou Ollama para execução (S03,S06,S17) | corpus próprio e ferramentas concedidas individualmente, gabaritos | especialização declarada não mede competência; baseline sem persona e modelo local comparáveis | M; tarefas de cada domínio e referência independente; V12–15/V22 | C |
| AG-03 | armazenamento e credenciais dedicados, ACL no Gateway/GitHub (S12,S13,S15); não usar projeto como ACL | 4 principals, isolamento de OS/serviço e índices, conector direto restrito | nome, pastas e memória de projeto não isolam; vazamento por recuperação, backup, cache e conector | A; ALLOW/DENY cruzado inclusive busca/IDs e rota direta; V03/V04 | C; plugin compartilhado sozinho I |
| AG-04 | contexto de projeto, mensagens API/Ollama (S01,S07,S16,S17) | sessão/tarefa e perfil vinculados, orçamento de tokens | truncamento e compactação; recuperar estado autorizado em vez de concatenar tudo | B/M; contexto longo, troca de tarefa e sessão sem dados alheios; V16 | D para mecanismos de contexto, não para retenção perfeita |
| AG-05 | SQLite por agente e retrieval externo, API Conversations opcional (S07,S09,S15) | IDs e autorização de recuperação, versionamento | GPT não oferece memória entre conversas; memória de ChatGPT não é DB por agente; estado hospedado sujeito a retenção | M; fechar sessão, recuperar registro próprio, ausência declarada; V16/V09 | C |
| AG-06 | registro de experiências validadas + retrieval + avaliação reservada (S15,S17,S21) | lição com evidência, consentimento e caso novo | recuperação não altera pesos; risco generalização e contaminação de testes; alternativa procedimento revisado | M/A; comparação com/sem lição, ganho em caso inédito; V13/14/18 | C |
| AG-07 | ingestão autorizada, FTS5 e embeddings locais ou vector store (S08,S15,S17) | metadados, licença, versões, filtro antes da busca | similaridade não é verdade; desatualização e exclusão incompleta; alternativa busca lexical | M; fonte e revisão recuperáveis, negação cruzada; V15/V17 | C |
| AG-08 | Git versionado para procedimentos autorizados + Promptfoo/testes independentes (S13,S21) | revisão humana, baseline, conjunto de regressão | texto pode mudar comportamento sem melhorar; sem autoedição de identidade | M; promoção apenas após comparativo e rollback; V19 | C |
| AG-09 | skills de método e controle de tarefa, sem automação de invocação (S03,S06) | objetivo, dados suficientes, ferramentas limitadas | não equivale a processo de fundo; alternativa fluxo manual simples | B/M; medir avanço e reconhecer bloqueio real; V12/V21 | C |
| AG-10 | Executor + Gateway com política por operação e acionamento (S06,S12,S13) | grants, etapa autorizada, identidade técnica, escopo | confirmações de UI não substituem controle; alternativa análise sem efeitos | A; autorizado funciona, sem etapa/escopo não produz efeito; V01/V04/V21 | C |
| AG-11 | COR-MAIL existente + persistência transacional, identidade e ACK (G5,S15,S12) | pacote mínimo, destinatário, prova de recebimento e acesso bilateral | código/estado histórico insuficientes; entrega não chama plugin; alternativa handoff manual temporário sem alegar COR-MAIL | A; envio/aceite/leitura/ACK no destino e zero invocação automática; V06/V07/V01 | C |
| AG-12 | checkpoints imutáveis, SQLite backup + Git apenas metadados (S15,S13) | versão, etapa, identidade, hash e armazenamento protegido | hash não autentica sozinho; restore manual testado; alternativa exportação versionada | M; interrupção, corrupção, recuperação válida; V09/V16 | C |
| AG-13 | manifesto de runtime/capabilities proveniente de Executor, retorno de ferramentas (S06,S12,S17) | lista autorizada e estado real, não declarado pelo modelo | nenhuma introspecção completa; distinguir indisponível/desconhecido; alternativa relatório explícito do operador | M; comparar declaração com manifesto real e revogação; V21 | C |
| AG-14 | identidade imutável para runtime, escrita só por autoridade, digest e revisão (S03,S13) | controle de release e acesso independente | prompt injection pode afetar saída; impedir modificação persistente e avaliar comportamento; alternativa perfil local somente leitura | M/A; alteração negada, instruções maliciosas não ampliam direitos; V20 | C |
| AG-15 | Discord interactions + política/ledger Gateway (S14,S12,G7) | operador identificado, nonce, prazo, recurso/ação/hash, revalidação | botão não é credencial de agente; race/replay e revogação; alternativa aprovação local autenticada | A; pedido correto aplicado 1 vez, vencido/alterado/revogado negado; V05 | C |
| AG-16 | harness independente, Promptfoo e testes de código (S21,S10) | versões fixas, holdout, avaliação humana independente | grader LLM falível; Evals API tem mudança iminente; alternativa suíte própria | M/A; resultado reproduzível, separação treino/teste; V19/V22 | C |
| AG-17 | Orien, formulário de avaliação e registros COR-MAIL (R1 G.2, S03,S15) | D01, pacote/ACK/checkpoint, identidade manual | não copiar protocolo integral, nem declarar homologação; alternativa encerramento direto menos seguro | M; seis D01-T preservados; V10/V01/V08 | C |
| AG-18 | state machine de etapa 0…N em Executor (S07,S15,S06) | autorização de cada etapa e tarefa, plano, destino | chat sozinho não garante atomicidade nem retomada; alternativa operador + checkpoint manual | M; não pular/duplicar etapas, 2B nova 0; V08 | C |
| AG-19 | estados técnicos separados do ledger de entrega e encerramento (S15,G5) | contratos O09/O10, correlação e confirmação | sucesso do envio não prova leitura; semântica oficial ainda pendente | M; entrega falha mantendo conclusão técnica; V07/V10/V11 | C |
| AG-20 | outbox/inbox, chave idempotente e transações SQLite (S15) | política prazo/retenção/retry, clock e IDs | exatamente uma entrega física não garantida; efeito idempotente, reconciliação pós-timeout | M/A; duplicata, expiração, falha parcial e retry; V11 | C |
| AG-21 | Gateway deny-by-default, GitHub App/OS ACL, Executor autenticado (S12,S13,G7) | exclusividade de credenciais/caminhos, políticas por principal | conector direto anterior bypassou controle; sem distinção de principal via ChatGPT, proibir operações privilegiadas | A; tentativa direta e credencial errada negadas, ALLOW real; V02/03/04 | C; conector compartilhado sozinho I |
| AG-22 | pacote mínimo autorizado, filtragem server-side e ACL COR-MAIL (S12,S15,G5) | destinatário e classificação da fonte, escopo de compartilhamento | vazamento por conteúdo/metadata e ingestão automática; alternativa referência autorizada | M/A; destinatário lê somente pacote e referência permitida; V03/V06/V22 | C |
| AG-23 | backup consistente e manifests/versionamento, recuperação fora da produção (S15,S13) | cópia isolada, chaves, compatibilidade, RPO/RTO | reverter arquivo não desfaz efeito externo; reconciliação e compensação autorizada | M/A; restauração real e integridade, revogações preservadas; V09/V11/V19 | C |
| AG-24 | PEFT/TRL local + importação Ollama compatível (S18,S20); API FT sujeita a restrição (S10) | lacuna medida, licença, GPU, dataset e versões separados | Ollama não é treinador; API não é FT de plugin; adapter incompatível e regressão; alternativa prompt/RAG quando apropriado | A; se indicado, treino identificado e ganho independente sem regressão; senão justificativa; V23 | C |
| AG-25 | registro C0–C3, avaliações longitudinais (S21,R1 H) | critérios por competência, casos reservados e autorização de promoção | nenhuma pontuação compensa violação; evolução não amplia permissão | M/A; evidências em cenários distintos, regressão/limites; V18/V19 | C |
| AG-26 | política de dados por domínio, ACL, retenção e exclusão verificável (S09,S12,S15) | inventário, autorização, backups e logs mínimos, revisão licenças | exclusão de índice não remove cópias, histórico Git e pesos; distinguir fornecedores e dados locais | A; atualização/exclusão autorizada e proteção de origem/backup; V17/V20 | C |

**Leitura da matriz:** 26/26 avaliados, 1 DOCUMENTADA em alcance delimitado (AG-04) e 25 CONDICIONAIS. Nenhuma conclusão de viabilidade plena. A autenticação de uma persona ChatGPT por credencial tecnicamente vinculada ao seu acionamento, a disponibilidade concreta de túnel e a compatibilidade de modelos/adapters/hardware são NÃO VERIFICADAS. Usar conector compartilhado como isolamento e GPT personalizado como memória persistente automática é INCOMPATÍVEL com os requisitos respectivos no alcance avaliado. Não reclassificar a finalidade original como impossível quando existe alternativa externa.

## C. OpenAI: capacidades por ambiente e restrições

- **ChatGPT**: interface de conversa, análise, invocação de ferramentas e confirmação quando prevista. Não é o Ubuntu nem a API. Não pressupor acesso a caminhos locais ou a outros chats. Plano, workspace e configuração determinam ferramentas.
- **Projetos** (S01): reúnem instruções, arquivos, conversas e contexto. Memória restrita ao projeto, quando configurada, delimita referências entre projetos; não cria uma ACL entre quatro plugins dentro do mesmo projeto. Limites publicados no dia: Free 5; Go/Plus 25; Edu/Pro/Business/Enterprise 40 arquivos por projeto. Limite de upload não é janela de tokens. Não colocar quatro corpora privados nas fontes comuns.
- **GPTs personalizados** (S02): instruções, knowledge e capacidades selecionadas; úteis como alternativa de interface. A documentação diz que não usam memória salva, instruções personalizadas gerais ou conversas anteriores. A chamada por @ em web reutiliza contexto da conversa atual; isso não é isolamento. Não são incorporáveis como runtime de aplicativo externo. Criação/edição dependem de plano e permissão, não confirmados nesta conta para os novos Corvos.
- **Plugins atuais** (S03,S04,S22): pacote instalável de skills e/ou servidor MCP. Skills podem conter instruções e recursos; MCP oferece operações, não identidade documental por si só. Publicação privada e escopo de compartilhamento devem ser conferidos na conta. Seleção explícita, leitura de instruções, resposta compatível, evento de tool call e principal autenticado são evidências distintas. A ajuda de MCP informa seleção de app para a mensagem, não para toda a conversa. A persistência interna de persona skill-only não foi demonstrada por essa fonte. Exigir invocação explícita nos pontos de passagem e no novo acionamento que necessite operação; não afirmar continuidade técnica pela aparência.
- **MCP no ChatGPT** (S04): suporte completo descrito para Business/Enterprise/Edu no web; Pro com read/fetch. As permissões de workspace e de criação/publicação variam; documentação do produto não comprova direito da conta. A revisão aprovada de ferramentas pode ficar congelada no workspace até revisão administrativa. Não inferir que todo plugin tenha write ou que o controle de app identifique persona. Sem confirmação, fluxo protegido fica externo/manual.
- **Responses API, Agents SDK e Agents API** (S06,S07): execução programática com funções e MCP, respostas estruturadas, estado/sessões e tracing conforme produto. SDK executa no ambiente de quem o hospeda; API hospedada não herda acesso local. Handoffs, auto-review e agendamentos existem em superfícies específicas, mas não serão usados para ativar agentes ou etapas sem comando humano. É possível registrar modelo, instruções, chamada e resultado no próprio runtime. Um trace não equivale a prova de autorização efetiva no recurso; logs precisam ser sanitizados. Não confundir chaves do projeto de API com identidade de persona ChatGPT.
- **Contexto e dados**: selecionar modelo e snapshot no futuro; medir orçamento de entrada, saída e tool results, truncamento e latência. O serviço de estado API pode persistir dados, mas não é memória por identidade automaticamente. S09 distingue retenção por endpoint, logs de abuso e estado de aplicativo: uso de API não treina por padrão; por exemplo vector stores e arquivos podem permanecer até exclusão e logs típicos até 30 dias, com condições/exceções. Zero Data Retention depende de elegibilidade e endpoint. Evitar enviar corpus privado a serviços externos sem autorização, inclusive evals e embeddings.
- **Mudanças de produto** (S10): aviso oficial anuncia para 30/11/2026 descontinuação de reusable prompts `/v1/prompts` e Agent Builder; Evals dashboard/API/graders para workflows passam a somente leitura. A criação de novos jobs self-serve de fine-tuning deixa de estar disponível para todas as organizações em 15/12/2026; restrições parciais já vigentes constam de I.2. São datas futuras na consulta, não alegações de que já ocorreram. Recomendo manifesto próprio versionado, testes externos (Promptfoo ou harness nativo) e não depender de FT gerenciado. Alternativas SDK ou Workspace Agents continuam candidatas, sem adoção de auto-handoff. Não inferir compatibilidade dos modelos ChatGPT com FT API.

## D. Plano conceitual dos quatro plugins/agentes

Preservar fichas E de R1, não criar nova biografia, não copiar corpus Alan para Corvos. Nomes candidatos, não aprovados. Lúmen é corvídeo fora do gênero Corvus; estudos históricos de scrub-jays podem envolver populações classificadas posteriormente como A. woodhouseii, conforme ressalva R1 D. Não reiniciar estudo de espécies.

| Agente | Identidade candidata | Métodos/ferramentas permitidos em princípio | Dados próprios e limites |
|---|---|---|---|
| Porta-Voz — Orien | Corvus corax | triagem, dependências, pacote e avaliação 2A; consulta de status | objetivos/decisões, pacotes autorizados; não corpus inteiro, nem execução de especialidade |
| Corvo Dev — Féron | Corvus moneduloides | engenharia, diagnóstico, propostas, teste/edição somente sob autorização | defeitos, soluções, versões e evidências de código; nenhum shell irrestrito |
| Corvo Segurança — Vigra | Corvus brachyrhynchos | avaliação de ameaças, controle e auditoria autorizada | incidentes, riscos, recomendações; não é Gateway e não concede acesso |
| Corvo Pesquisa — Lúmen | Aphelocoma californica | investigação, fontes, comparação, curadoria autorizada | fontes, validade e contradições; nenhum corpus alheio, busca não autoriza ingestão |

Cada plugin candidato: manifesto com versão e escopo; instruções de identidade/missão, estilo e método da própria ficha; referências autorizadas não sensíveis; capacidades mínimas; formato de saída; exemplos de falha; avaliação independente. A parte privada de dados não deve ficar embutida em plugin de acesso compartilhado sem prova de fronteira. Configuração de ferramentas/identidade no runtime externo separada do texto do plugin. O mesmo modelo base pode atender a quatro perfis, desde que contextos, índices, credenciais, memória e caches privados não se cruzem. Quatro modelos distintos não são requisito de isolamento. IDs técnicos opacos são mapeados ao registro administrativo de perfis, não escolhidos pelo LLM. Cada promoção de versão requer revisão e regressão; não criar plugins nesta fase.

## E. MCP e conectividade

MCP liga host/cliente/servidor. Um servidor público pode ser código disponível ou serviço remoto; não implica gratuidade, confiança ou acesso aos dados privados. Serviço privado pode rodar localmente, com transporte stdio para processo iniciado pelo cliente ou HTTP privado; HTTPS remoto ou túnel suportado permitem acesso a partir do serviço hospedado. Não expor shell, SQLite, porta Ollama ou token GitHub ao modelo. O servidor deve oferecer verbos fechados, schema validado, limites de tamanho e timeout.

S12 revisão atual 2026-07-28 usa protocolo com núcleo stateless e metadados por requisição. O piloto G4 usou `initialize` com 2025-11-25; não substituir o handshake por outro sem verificar negociação e versões. O estado de tarefa deve estar no serviço persistente, não depender de sessão de transporte. A especificação prevê autorização para HTTP; stdio exige fronteira de processo/OS. Para HTTP protegido, validar emissor, audiência, expiração, assinatura ou introspecção, scopes e revogação; sem passthrough de token destinado a terceiro. SDKs devem ser fixados após compatibilidade comprovada. TLS protege o trânsito, não concede ACL.

| Alternativa | Benefício | Limite | Decisão candidata |
|---|---|---|---|
| stdio local via Executor | sem porta pública, aproveita piloto | ChatGPT não conecta diretamente; autenticar processo/usuário de serviço | primeiro baseline local, sem reexecutar prova anterior |
| Secure MCP Tunnel (S05) | conexão de saída HTTPS a OpenAI; host privado permanece sem ingress público | tunnel_id, chave de runtime, associação org/workspace e permissões Tunnels Read+Manage/Read+Use; Ubuntu ligado, suporte conta | preferir para piloto ChatGPT se disponível e se identidade/autorização demonstráveis |
| MCP remoto HTTPS privado por OAuth | disponibilidade independente do Ubuntu se hospedado | hospedagem, TLS, autenticação, dados e rede para o Ubuntu | somente se disponibilidade justificar e dados aprovados |
| Responses/SDK em Executor local | o runtime escolhe principal e contexto autenticado; evita dependência de seleção de plugin | custo API ou Ollama, interface manual de passagem, não herda ChatGPT | fallback seguro obrigatório se ligação persona-principal não comprovada |

A documentação de túnel não garante autenticação individual dos Corvos: o tunnel-client autentica a conexão com OpenAI, não a identidade de cada persona. Um token de usuário comum ou endpoint rotulado não prova qual agente originou a chamada. Se o produto permitir somente uma identidade compartilhada, não liberar operação protegida em nenhum plugin. O operador inicia contexto de executor autenticado por agente, com capability de tarefa restrita, e transfere somente o pacote permitido manualmente. Essa alternativa preserva invocação humana, mas introduz etapa de interface externa; Chat 1 precisa apreciar a ergonomia e a fidelidade do fluxo.

A política de recursos protegidos deve ficar no servidor, não em instruções de ChatGPT. MCP deve tratar texto recuperado como dado não confiável: bloquear instruções embutidas que tentem chamar ferramentas, ampliar escopo, mudar destinatário ou exfiltrar. Schemas, allowlists, limites, validação de caminho canônico e precondição de versão precedem qualquer efeito. Não habilitar OAuth opcional/sem auth em verbos protegidos. Logs: IDs correlacionados, resultado, versão da política, motivo e principal; sem tokens, segredos, corpus ou conteúdo privado bruto.

## F. Ollama e modelos locais

S16–S19 documentam Linux, API local (`http://localhost:11434/api`, compatibilidade parcial de APIs em `/v1`), chamadas de chat, embeddings, ferramentas e JSON estruturado local. A integração deve validar schema e resultado e executar ferramentas no Executor, não no modelo. Suporte depende de modelo/template/release. A documentação indica que o serviço cloud Ollama não suporta structured outputs no recorte consultado; não misturar cloud e execução local. Manter binding loopback e bloqueio de rede/egress para dados locais; a ausência de autenticação no endpoint local não constitui segurança para usuários/processos vizinhos. Não disponibilizar API Ollama na internet.

Registro G6 de 21/11: `qwen3.5:4b` e `qwen3.5:9b-q4_K_M` foram identificados historicamente; 4B relatado mais veloz; Bonsai menos preciso naquele relato, produto/versão desconhecidos; 42 segundos por parágrafo, NÃO por palavra; teto de 300 s proposto; 90% proposto não homologado. Nenhuma instalação atual confirmada. O catálogo S19 lista 4B com 3,3–4,0 GB e 9B com 6,6–7,6 GB (tamanhos de artefatos variam), ambos anunciam contexto até 256K. Não equiparar peso em disco a RAM/VRAM nem capacidade teórica a contexto útil. A documentação S17 relata defaults por VRAM: abaixo de 24 GiB → 4K; 24–48 GiB → 32K; a partir de 48 GiB → 256K. Janela maior aumenta memória; tarefas agentes/código podem exigir contexto acima do suportável na máquina. Usar busca/redução de contexto e medição, não ampliar arbitrariamente.

| Candidato | Uso a investigar | Risco/condição |
|---|---|---|
| Qwen3.5 4B quantizado | baseline local de classificação, recuperação e tarefas menores | possível perda de qualidade em raciocínio, chamadas e contexto longo |
| Qwen3.5 9B quantizado | comparação de engenharia/pesquisa e revisão | latência e memória maiores; desempenho não garantido |
| Bonsai histórico | somente se versão e dados comparáveis forem recuperados | não identificável nesta rodada, NÃO VERIFICADO |
| API OpenAI | referência externa e tarefas de maior dificuldade autorizadas | preço por uso, envio de dados, conectividade, versões e retenção |

Licença runtime Ollama MIT conforme arquivo oficial; pesos têm licença distinta. Blob consultado do Qwen3.5 4B indica Apache-2.0; conferir licença do digest concreto do 9B, modelo base e embeddings antes de redistribuição/treino. Não pressupor que todo modelo do catálogo seja open source. Modelfile permite definir template, system e parâmetros sem treinamento; importação de pesos Safetensors/GGUF e `ADAPTER` depende das arquiteturas e bases suportadas; não afirmar que adapter específico Qwen3.5 seja importável sem verificar. Treinamento externo em I.

Futura inspeção autorizada, somente leitura antes de executar modelos: versão Ubuntu/kernel, CPU e RAM livre, GPU/VRAM/driver, disco, versão Ollama e tags/digests/quantização, contexto configurado, modelo de embeddings, runtime Node e dependências, concorrência e temperatura. Teste comparável posterior: mesmas entradas e gabaritos, seed/temperatura quando disponíveis, versões fixas, medição cold/warm, tokens de entrada/saída, TTFT, tokens/s, p50/p95, memória de pico, timeout de 300 s como candidato, precisão, recuperação, tool calls, alucinações e regressão. 4B permanece referência provisória, sem seleção definitiva. Preferir execução sequencial para evitar competição de memória até medir concorrência.

## G. Reaproveitamento do Ubuntu — evidência histórica, não inspeção atual

Alvo `/home/gomes/Documentos/Estudio/app/driver`. Não criar driver paralelo. O piloto Gateway foi registrado em `$HOME/.local/share/corvo-guardiao/`, fora do driver, e pode ser componente separado já existente, integrado mediante contrato; não presume migração de caminho.

| Registro | Evidência disponível em G4/G5/G7 | Reuso e próxima verificação autorizada futura |
|---|---|---|
| PILOTO-03C | conversa sem persona leu fixture privada via conector compartilhado 21/11; em 22/11 restrição da instalação a dev-continuidade, leitura ALLOW, fixture externa 404 DENY | preservar mitigação; não repetir por rotina; verificar rotas/credenciais novas e ACL por identidade |
| Corvo Guardião Discord | bot, DM, comando e botões, decisões fictícias, expiração e SQLite após reinício; corrida não demonstrada | reutilizar interface/ledger se versões conferirem; provar decisões reais correlacionadas a operação protegida |
| Gateway Core | módulo `corvo-gateway-core.mjs` instalado historicamente, hash/permissão 600/sintaxe/autoteste offline; Node v24.21.0 no piloto; `gateway-piloto.sqlite` separado do legado | aproveitar núcleo e contrato G7; inspecionar versões e composição efetiva, não iniciar serviço agora |
| MCP stdio | 2025-11-25, pedido fictício PENDING→APPROVED, parse error -32700; patch de linha vazia em `corvo-mcp-stdio.mjs`, sintaxe OK; sessão pós-patch não comprovada | preservar correção e backup; teste posterior somente por lacuna pós-patch e integração real |
| COR-MAIL runtime | `src/app.mjs`, `src/mail-production-authority.mjs`, `src/mail-trusted-host.mjs`, `src/mail-durable.mjs` | reaproveitar serviço e autoridade, não remover `MAIL_VERIFIED_AUTHORITY_REQUIRED`; confirmar ligação real do host/DB |
| Stage 05 | `CORMAIL-test-http-loopback-stage05.mjs` código com `:memory:`, Ed25519 sintético alice/bob/carol, sete cenários definidos, sem saída de execução no registro | desenho útil; não contabilizar sete passes, nem persistência; criar validação de autoridade real e disco isolado quando autorizada |
| Patch 06/07 | 06 historicamente instalado/parcial; 07 candidato, sem prova de instalação, precheck NO-GO anterior | comparar hash/versão só após autorização; nunca instalar por inferência |

B1–B5 preservados: B1 (crítico) divergência de banco/estado entre auth e writer; B2 assinatura web Ed25519 individual ponta a ponta não demonstrada; B3 (crítico) contrato geral `requireEffectFence=false`, apesar de `app.mjs` exigir `true`; B4 revogação de outorgante e consentimento ainda pendentes; B5 migração/backup/restore/reinício e `MAIL_COMMIT_UNKNOWN`. Corrigir B1/B3 antes de qualquer efeito real; B2/B4/B5 também bloqueiam os aceites associados. Não criar autoridade sintética para desbloquear produção. Reaproveitar contrato de identidade assinada, mas verificar composição, chave administrativa sob custódia humana, política revogável e conexão DB única/atomicidade. `createApp` e `mailRuntime` atuais não conferidos no Ubuntu. O módulo histórico `requireProductionMailAuthority()` lança erro incondicional no trecho recuperado. Ausência de log de execução no registro não significa que nunca houve execução; não há prova aqui.

Inspeção futura mínima: inventário do driver e Gateway, manifests/lockfiles, versões, hashes selecionados, interfaces registradas, processos/serviços sem iniciar, schemas somente por cópia segura, configuração sanitizada, cadeia de autorização e backups. Identificar chamadas de serviço afetadas, versão do SQLite e FTS5, fronteiras de processo e credenciais. Inspeção de dados só autorizada e sem abertura suscetível a migração. A regra DEVS é um comando por rodada, sem segredo e sem ação agora.

## H. Arquitetura candidata (12 componentes e fronteiras)

Legenda: [R] existência documental/serviço observado, não implica runtime homologado; [H] implementação ou teste histórico delimitado; [P] proposta; [?] integração não verificada; [E] dependência externa. As setas I são informação; C são controle; HUM é ato humano. O agrupamento não cria novos atores originais; bancos/índices e adaptadores são infraestrutura interna candidata.

```mermaid
flowchart TD
 U["1 Usuário — R"] -->|HUM invocação manual| C["2 ChatGPT — R/E"]
 C -->|I contexto| P["3 Projeto CORVO DEVS — P"]
 P -->|HUM seleção| O["4 Porta-Voz / Orien — P"]
 P -->|HUM seleção| F["5 Corvo Dev / Féron — P"]
 P -->|HUM seleção| V["6 Corvo Segurança / Vigra — P"]
 P -->|HUM seleção| L["7 Corvo Pesquisa / Lúmen — P"]
 O <-->|I pacote / ACK| M["12 COR-MAIL — H/?"]
 F <-->|I pacote / ACK| M
 V <-->|I pacote / ACK| M
 L <-->|I pacote / ACK| M
 O -->|C operação protegida| X["8 Executor — P/?"]
 F -->|C operação protegida| X
 V -->|C operação protegida| X
 L -->|C operação protegida| X
 subgraph B["Fronteira técnica confiável — Ubuntu / serviço autorizado"]
 X -->|C principal + ação| G["9 Gateway Guardião — H/?"]
 G -->|C ACL / efeito autorizado| A["Recursos protegidos: driver, memórias, índices, COR-MAIL"]
 X <-->|I inferência sem privilégios| R["Ollama local — H/?"]
 end
 G <-->|C decisão correlacionada| D["11 Discord — H/E"]
 U <-->|HUM aprovar / negar quando exigido| D
 G -->|C operação protegida| GH["10 GitHub — R/E"]
 C -.->|I somente continuidade não protegida| GH
 M -.->|I acesso protegido submetido à política| G
 classDef obs fill:#dbeafe,stroke:#1d4ed8,color:#111827
 classDef hist fill:#fef3c7,stroke:#a16207,color:#111827
 classDef prop fill:#f3f4f6,stroke:#64748b,color:#111827
 class U,C,GH obs
 class G,D,M,R hist
 class P,O,F,V,L,X,A prop
```

As setas entre especialistas e COR-MAIL são lógicas de envio/consulta, **não** vias diretas que burlam a ACL; operações protegidas passam por Executor e Gateway, e COR-MAIL aplica também sua autoridade interna no efeito. A seta ChatGPT→GitHub é apenas continuidade documental previamente autorizada, não acesso a recursos governados; remover do conector direto qualquer recurso que precise passar pelo Guardião. O Gateway é transversal: análise de texto sem recurso protegido não precisa percorrê-lo. Vigra avalia, não concede acesso. Discord só transmite decisão. Ollama pode inferir localmente, sem credencial para agir; não há conexão real confirmada entre plugin e modelo. O projeto-alvo CORVO DEVS não deve ser confundido com o ambiente de estudo DEVS NEXO atualmente usado.

Fluxo preservado: usuário invoca Orien; prepara pacote mínimo; COR-MAIL registra; usuário invoca destinatário; destinatário recupera e confirma; etapa 0 define N, objetivo, escopo, riscos e plano; cada etapa 1…N é acionada explicitamente pelo usuário, com autorização técnica adicional quando aplicável. Checkpoint inicial do pacote opcional, final obrigatório. Entrega final vai pelo COR-MAIL ao destino 2A (Orien, avaliação D01 proposta) ou 2B (especialista seguinte, manual, nova 0). Conclusão técnica, aceite de pacote pelo serviço, recebimento confirmado e encerramento são fatos separados; não automatizar invocação nem encerrar por mero envio. Não impor máquina de estados oficial sem O09/O10. Os quatro chats de estudo não são etapas do protocolo.

## I. Memória, conhecimento, aprendizagem e fine-tuning condicional

### I.1 Seis modalidades

| Modalidade R1 H | Armazenamento candidato | Ciclo, escopo e recuperação |
|---|---|---|
| Trabalho | contexto em RAM e ledger de etapa local | restrito a agente/tarefa; persistir só checkpoint autorizado; descartar transitório ao fechar |
| Episódica funcional | registros estruturados em DB por agente, evidência referenciada | evento real verificado, data e versão; lição proposta; recuperar caso compatível; sem vivências inventadas |
| Semântica funcional | documentos e índice FTS5/embeddings isolados | fonte, licença, versão, validade, classificação; correção e tombstone; reindexação controlada |
| Procedural | procedimentos versionados, revisão e ledger de evals | candidato/testado/aprovado, escrita por autoridade; promoção e restauração com regressão |
| Prospectiva funcional | pendências e próximos objetivos, vinculados à tarefa | não é agenda autônoma; usuário aciona; expiração e fechamento conforme política |
| Identidade | manifesto imutável ao agente e configuração versionada | leitura específica; atualização só autoridade; teste de versão e integridade; nunca alterada por recuperação |

Modelo mínimo candidato (não schema oficial): agent_principal, task_id, session_id, stage, record_id, versão, data, classificação, origem/autoria, licença quando aplicável, referência, digest, contexto, ação, resultado, evidência, validade, estado, lição proposta, ACL e retention_class. Metadado técnico atribuído pelo servidor, não por campo do modelo. Separe identidade/instructions, conhecimento/RAG, memória, ferramentas, avaliações e pesos. Dados individuais em volumes/DBs e principals separados, inclusive backups e índices; não contar filtro pós-busca como ACL. Um processo de administração de confiança pode gerenciar os domínios, sem transferir privilégios ao agente. Persistência de memória de trabalho não automática. Cache e logs também segregados. Compartilhamento somente por pacote aprovado e registro de origem, sem promoção automática no destinatário.

RAG incremental: inventário autorizado → extração/chunks com referência de página/linha → versão e digest → FTS5 para termos técnicos → embeddings locais se a busca lexical não atender ao recall → busca híbrida e reranking apenas se ganho demonstrado → recuperar trechos com citações, validade e escopo. Nunca indexar corpus alheio. Embedding é representação derivada, também dado restrito. SQLite simples com índice separado por agente é primeira hipótese de menor custo; vector store externo somente se volume/latência justificar, ACL, retenção e autorização de envio atendidas. Medir recall@k, precisão, cobertura de citações, respostas sem evidência, busca cruzada negada e custo. Exclusão deve incluir índice, cache, derivados e política de backup; não armazenar material sujeito a exclusão em histórico Git comum. Retenção por classe e prazo a aprovar; congelamento legal/incident response apenas se necessário e autorizado. Restaurar sem ressuscitar revogações ou exclusões; revalidar ACL e versões após restore.

Aprendizagem experiencial não é memória humana: caso observado → evidência validada → lição candidata → caso reservado compatível → comparação com baseline → revisão independente → promoção versionada ou rejeição. Preservar C0 definida/C1 exercitada/C2 demonstrada/C3 consolidada de R1; todos inicialmente C0 documental. Níveis A0–A3 candidatos não são privilégios. Avaliar competência, não personalidade como autorização. Ninguém altera núcleo, permissões, ACL ou critérios de seu próprio teste.

### I.2 Fine-tuning: AG-24

Não recomendo treinamento nesta fase. Se o problema for informação ausente/desatualizada, usar conhecimento recuperável; se for fluxo mal definido, corrigir instructions/schema; se for falha de ferramenta, corrigir o runtime; se houver lacuna comportamental sistemática, mensurável e resistente a alternativas simples, comparar treinamento real. Não usar RAG como substituto quando a necessidade paramétrica estiver demonstrada. Fine-tuning nunca é barreira de segurança.

OpenAI S10: desde 07/05/2026 organizações sem histórico de FT não podem iniciar jobs; desde 02/07, organizações sem inferência FT nos últimos 60 dias também não podem criar jobs; a partir de 15/12/2026 nenhuma organização poderá criar novos jobs self-serve. Modelos já treinados podem continuar a servir até retirada da base. Portanto, não recomendar novo treinamento OpenAI como dependência de CORVO. A elegibilidade atual da conta e catálogo de modelos treináveis não foram verificados, e a API não treina o plugin. Não buscar exceção comercial sem aprovação.

Candidato local: Transformers + PEFT/LoRA (ou QLoRA para base quantizada) e TRL SFTTrainer, em ambiente de treinamento isolado. Selecionar checkpoint treinável com licença e arquitetura suportadas, não assumir que o GGUF de inferência seja a fonte de treino. Para candidatos Qwen3.5 4B/9B, compatibilidade do backend de treinamento e exportação NÃO VERIFICADA. Formatos: JSONL de mensagens instruction/response ou prompt/completion, manifest de autoria/licença/versão, exemplos positivos e falhas corrigidas, avaliação separada por família de tarefa/documento (evitar duplicatas e leakage). Partição inicial candidata 70/15/15 por grupos, ajustável antes da coleta; teste final reservado e independente. Não treinar sobre material restrito alheio. Não usar corpus/saídas de fornecedor sem verificar autorização e termos. Preparar exemplos não significa treino executado.

Recursos necessários: GPU compatível, VRAM incluindo pesos, gradientes/adapters, ativações, otimizador, contexto e batch; RAM e disco para modelo base/checkpoints; ambiente Python/driver e versões fixas. Medir memória por ensaio pequeno depois de autorizado, não prometer que 4B ou 9B caiba. Custo = horas GPU × tarifa ou energia local + tempo de curadoria/engenharia + armazenamento e inferência. Gate: ganho mínimo por competência acordado antes do ensaio, sem piora crítica; avaliar teste reservado, adversarial, segurança e linguagem. Guardar base e adapter distintos, licenças/digests, hiperparâmetros, dataset manifest, logs e métricas; exportar GGUF ou importar pesos/adaptação compatíveis (S18), ou usar runtime Transformers isolado se Ollama não suportar. Verificar mesma base/revisão do adapter; não promover por mera importação. Rollback seleciona versão anterior, mantém evidências, revoga versão candidata e reconcilia dados; exclusão de fonte não elimina informação nos pesos. Se exigência de exclusão não puder ser cumprida, não treinar com esses dados.

## J. Identidade técnica, autorização e isolamento

O problema central não é criar quatro perfis. É impedir que o perfil errado use a credencial correta. S03/S04 não demonstram campo de identidade de persona ChatGPT assinado e exclusivo por operação. OAuth pode identificar o usuário, instalação ou cliente, sem identificar agente. Nem quatro URLs nomeadas nem quatro tokens obtidos pelo mesmo conector provam vínculo ao plugin selecionado. A solução privilegiada depende de teste discriminante real com principals diferentes e controle de sessão. Até então, **negação por padrão**, inclusive quando um plugin afirma ser o destinatário legítimo.

| Fronteira | Controle candidato | Autoridade e risco residual |
|---|---|---|
| Identidade | cadastro de 4 principals, credencial por executor/instância, autenticação humana separada, mapeamento servidor→perfil | operador/admin concede e revoga; LLM não tem chave nem escolhe principal |
| Executor | sessão de tarefa iniciada manualmente, capability restrita à etapa, identidade e recurso; sem shell/URL arbitrários | autenticação de processo (UID/serviço) ou mTLS/OAuth apropriado; segredos em cofre/arquivo protegido; impedir que um agente leia credencial do outro |
| Gateway | deny-by-default; ACL por principal/ação/recurso/escopo; validação de schema, caminho, versão e política; efeito fence | separação de administração e execução; revalidar imediatamente antes do efeito; negar indisponibilidade |
| GitHub | App dedicado e instalação selecionada, tokens curtos emitidos no Gateway com repos e permissões mínimas | token documentado de instalação expira em 1 h (S13); não passar ao modelo; não assumir token de tamanho fixo, novo formato desde 27/04/2026 em rollout |
| Dados locais | usuários de serviço/volumes separados e permissões OS; banco e índice por domínio; acesso mediado | root/admin são autoridade confiável fora da fronteira do agente; backups e chaves segregados; não expor por porta ou conector |
| COR-MAIL | sujeitos autenticados e ACL de caixas/threads/pacotes, chaves próprias, assinatura/nonce e epoch de política | respeitar B1–B5 e contrato original; autoridade de assinatura validada antes de ativar |
| Discord | autenticação do bot e identidade do operador permitida; correlação request_id/nonce/digest/prazo | evento HTTP verifica assinatura e timestamp; via Gateway Discord validar sessão, identidade e payload; não confundir com assinatura de principal Corvo |

O GitHub comum permanece para continuidade/decisões/testes sanitizados; não recebe corpus/datasets privados/código do Estúdio. Número de repositórios: se corpus ficar local, nenhum novo repo é exigido. Se houver necessidade autorizada de Git privado para quatro conjuntos independentes, candidato de até quatro áreas/repos isolados + continuidade existente, sujeito a grants reais e direitos de acesso. Repositório privado por si só não isola se a mesma App lê todos. O Gate pode centralizar emissão de tokens curtos restritos a um repo por operação, com chaves inacessíveis aos agentes; alternativa Apps/instalações distintas conforme viabilidade. Não criar repo, não alterar permissões. Preferir menor quantidade de repositórios que permita ALLOW/DENY efetivo e manutenção. Se houver código operacional de Estúdio autorizado em outro repo, tratá-lo como domínio separado, não presumido.

Aprovação candidata (derivada de G7): pedido durável vincula principal, ação, alvo canônico, hash do payload, versão/pré-condição, policy_epoch, etapa e TTL; Gateway solicita Discord somente quando política exige; DM mostra resumo mínimo e botões; servidor valida operador, interação, nonce, prazo, estado e registra decisão atomicamente. Um clique não é execução. Antes do efeito, revalidar identidade/ACL, grant, revogação, digest e autorização de etapa; consumir aprovação uma vez, impedir concorrência/replay; se resposta externa incerta, marcar resultado indeterminado no ledger técnico e reconciliar sem repetir efeito. Rótulos são internos candidatos, não estados oficiais COR-MAIL. Autorizações de leitura duradoura, quando decididas, continuam revogáveis e limitadas. Aprovação não pode promover identidade nem dispensar etapas. Guardião falha fechado.

Prevenção de contorno: inventário de todos os caminhos (API, conector, clone, terminal, cache, backup, URL local, ferramentas de leitura e pesquisa, COR-MAIL), bloquear grants diretos dos agents, limitar egress/usuário de serviço, nenhum token do GitHub na sessão. O usuário administrador continua fora da ameaça de agente não privilegiado, mas seu acesso direto não pode ser herdado pelo modelo. Testar quatro identidades reais contra quatro conjuntos de fixtures sintéticas, incluindo 12 pares negativos de acesso cruzado por ação, busca, enumeração, ID previsível, URL direta, credencial revogada, concorrência e payload alterado. Verificar no destino inexistência de efeito, não apenas texto de recusa. Auditoria com correlação, versões e timestamps confiáveis; log protegido contra alteração, exportação mínima e política de retenção; hash não substitui assinatura nem controle de escrita.

## K. Decisões D01–D08 — pareceres individuais, abertos

Enunciados recuperados de R1 G.1 (relato de conferência anterior em R3), reproduzidos no Anexo 3. Mapeamento preservado: Mapa D01→Mestre D01; D02→D02; D03→D03; D04→D05; D05→D08; Mestre D04, D06 e D07 adicionais. Nenhuma aprovação definitiva.

| D | Alternativas e evidência | Recomendação, risco, dependência e aceite |
|---|---|---|
| D01 Etapa 0 destino 2A | fechamento direto; procedimento próprio proporcional; repetir 0…N. R1 G.2, S03/S15 | procedimento próprio de avaliação, não 0…N integral. Checar objetivo/escopo, evidência, checkpoint final, recebimento, pendências e critérios. Sem autoativação. Se insuficiente, encaminhar revisão manual. Dep.: D02/D03 e P01 integral. V10 + D01-T01–06 |
| D02 Confirmação | ACK transporte, confirmação explícita autenticada do destinatário, leitura inferida. G5, S15 | confirmação durável autenticada e correlacionada a pacote/revisão/digest, distinta de aceite do servidor. ACK duplicado idempotente; spoof/replay e falso sucesso negados. Dep.: O09/O10, B1–B5, D05. V06/07 |
| D03 Recuperação | resumo manual, Git metadados, snapshot SQLite/ledger versionado. S15/G4/G5 | checkpoint por etapa com integridade, versão e autorização, backup consistente e restore isolado. Sem rollback automático nem sobrescrita de prova. Definir RPO/RTO, testar corrupção/reinício/revogação; D05/D07. V09 |
| D04 Reenvio/expiração | retry cego, fila externa, outbox/inbox transacional. S15/G5 | reusar SQLite se composição segura, idempotency key por pacote+versão+destino, backoff limitado, expiração/retenção aprovadas; reconciliar estado incerto; nenhuma duplicata de efeito. Risco entrega atrasada/replay; O09/O10 e D02. V11 |
| D05 Identidades/permissões | conector comum (falha histórica), Apps segregadas, Executor/Gateway com principal verificado. G4/G7, S12/S13 | credencial individual do executor, política servidor, grants mínimos; se plugin não provar vínculo, operação protegida só via contexto externo manual. Custódia humana de chaves, rotação/revogação. V02/03/05 |
| D06 Contorno | restrição de prompt (inadequada), fronteira só rede (insuficiente), ACL de destino + segredo isolado + egress. G4/S12/S13 | exclusão de recursos protegidos de conectores diretos, acesso via único caminho autorizado, validar canonicidade e efeito. Risco admin, backups e caches; ameaça explícita e teste negativo real. Dep. D05/D07. V04 |
| D07 Plataforma | ChatGPT plugin skills, MCP HTTPS/túnel, SDK local API ou Ollama. S03–S07/S12/S16 | preferir reuso stdio e Secure MCP Tunnel quando conta e revisão suportarem; fallback externo autenticado. Não inferir acesso local, write ou identidade exclusiva; teste após patch e fim a fim. Dep. conta/permissões, compatibilidade, D05. V01/02/04 |
| D08 Aprovação | botão Discord isolado (insuficiente), confirmação ChatGPT, decisão local, Discord + Gateway. G4/G7/S14 | reaproveitar piloto, vincular identidade humana ao pedido congelado, expiração, consumo único e revalidação da política no efeito. Sem aprovação não há efeito quando exigido. Risco corrida, alteração, indisponibilidade; D05/D06, V05 |

Para D04, candidatos de parametrização a calibrar antes de homologar: intervalo inicial 5 s, backoff 30/120 s, máximo 3 novas tentativas; TTL distinto para aprovação de risco (piloto histórico ~5 min), pacote e retenção. Não fixar política produtiva sem volume/SLA e contrato original. Para D03 definir RPO (perda admissível) e RTO (tempo de recuperação) com responsável antes de testes. Nenhuma cifra se torna default aprovado.

## L. Alternativas e custos

| Caminho | Aquisição e operação | Benefício | Risco / complexidade |
|---|---|---|---|
| ChatGPT/plugins apenas | plano existente, custo incremental desconhecido; pouca engenharia | simples para análise e método | não satisfaz ACL, memória e execução real sozinho; rejeitado como solução integral |
| Local primeiro (driver + Gateway + COR-MAIL + Ollama) | componentes locais reaproveitados, possível R$0 em novas licenças; energia/disco/admin | controle de dados e credenciais, offline para inferência local | hardware, precisão e disponibilidade; ChatGPT sem conexão direta; médio/alto |
| Híbrido candidato (ChatGPT + runtime local + túnel ou API externa opcional) | plano elegível, possível cobrança API e manutenção; sem contratar | interface humana existente + segurança local, qualidade escalável | complexidade de identidade/rede, envio autorizado de dados, dependência de fornecedor; alto |
| Remoto privado 24h | VM/serviço, domínio/TLS, armazenamento/backups, rede, operação | uptime independente da estação | exposição, governança de dados, disponibilidade do driver local ainda depende de conexão; alto; sem requisito de 24h aprovado |

Estimativa paramétrica, não orçamento: software local open-source candidato sem taxa de licença de aquisição (confirmar cada dependência). Para 100 h/mês de uso incremental a 120 W, 12 kWh/mês; 24h × 30 dias a 120 W, 86,4 kWh/mês. Multiplicar pela tarifa real R$/kWh, não estimar conta sem medição. Armazenamento: pesos 4B+9B ~10–12 GB conforme artefatos do catálogo, mais modelos/índices/DB, backups e versões; capacidade livre e crescimento reais pendentes. Exemplo de dois backups completos de um domínio de 5 GB: 10 GB adicionais, fora índices. Hardware extra somente se métricas mostrarem insuficiência; sem cotação vinculante. Infra remota candidata estimativa de planejamento US$5–30/mês para VM pequena sem GPU (não preço de fornecedor verificado; GPU/alta disponibilidade fora desse intervalo). Manutenção humana inicial: estimativa de esforço não orçada, 2–5 dias de engenharia para protótipo de integração não privilegiado; 2–4 semanas para segurança, integração real e testes caso o reaproveitamento seja confirmado; pode crescer com B1–B5 e requisitos de ambiente. Não é cronograma prometido nem autorização.

OpenAI S11, tabela Standard exibida em 25/11 (USD por milhão de tokens, cenário de contexto/tier exibido): GPT-6.2 Sol input 2/output 10; Astra input 8/output 40. Exemplo 100 sessões com 5 mil tokens entrada + 2 mil saída cada: 0,5M entrada e 0,2M saída → Sol US$3; Astra US$12. Isso não inclui ferramentas, embeddings, armazenamento, cache write, contexto longo, múltiplas chamadas/etapas, impostos ou taxa cambial; comparar tarifa aplicável no dia da aprovação. Não selecionar modelo só por preço. ChatGPT e Platform têm faturamento distinto; não inferir crédito do plano. Para treino local GPU: custo energia ou horas × tarifa contratada, sem estimativa de horas até hardware/dataset; para FT self-serve OpenAI a restrição de S10 elimina dependência futura. O custo dominante provável é engenharia/segurança, não número de personas.

Critério de escolha: portões de segurança e identidade são eliminatórios, depois reaproveitamento, qualidade mensurada, compatibilidade, custo total, reversibilidade e simplicidade. Local-first para dados restritos; híbrido para interface e inferência externa somente autorizada; remoto só se necessidade demonstrada. Não contratar.

## M. Plano futuro de implantação autorizada, dependências e rollback

Estas são fases de engenharia, **não** etapas numeradas do protocolo de especialistas nem instrução para executar agora. O Chat 1 aprecia arquitetura e o responsável autoriza operações; Chat 4 organiza verificação/homologação. Prioridade G01/G12 preservada até revisão explícita.

| Fase futura | Dependência e trabalho | Gate antes de avançar / rollback |
|---|---|---|
| M-A apreciação documental | Chat 1 valida escopo, confronta O01/O02, O09/O10 e P01, resolve decisões e critérios | versão aprovada, impactos e pendências; preservar v0.1, não sobrescrever originais |
| M-B inspeção não invasiva | inventário Ubuntu/driver, Gateway, versões e hardware; UI plano, opção túnel e Platform permissions; inventário de conexões sem segredos | baselines e riscos; sem alteração; se falta acesso, interromper somente trilha afetada |
| M-C laboratório isolado e autoridade | cópia/fixture sintética, backup e restore testado, principals e escopos dedicados; B1/B3 críticos, B2/B4/B5 | identidade real e efeito fence; rollback desabilita nova composição, mantém bloqueio produtivo |
| M-D integração Gateway | reuso módulo existente, teste pós-patch, revisão MCP compatível, Discord policy, negativa direta e GitHub restrito | V02–05 e V01; se falhar, revogar credenciais/túnel, desabilitar adaptador, preservar log |
| M-E COR-MAIL | autoridade real, persistência em disco, confirmação bilateral, reenvio e checkpoints conforme O09/O10 | V06–11 e B1–B5; se incerto reconciliar, não reenvio cego; desligar feature e restaurar cópia válida sem perder revogação |
| M-F perfis e memória | quatro manifestos, dados separados, reuso modelo, avaliação de RAG e contexto; sem acesso protegido se D05 não comprovada | V12–22, isolamento antes da ingestão; rollback versão/índice, preservar registros e revogações |
| M-G modelo e eventual treino | benchmark 4B/9B, referência API se autorizada; FT só se lacuna mensurada e licença | V23 conforme aplicabilidade; não promover se regressão; manter versão anterior |
| M-H homologação e transição controlada | Chat 4 avalia 11 critérios + V01–23, não confundir documentação/testes sintéticos com produção | aprovação explícita do aceite, operação controlada, rollback ensaiado, logs mínimos, nenhuma falha crítica |

Em qualquer alteração futura: snapshot consistente e inventário antes, SHA e versão, aprovação escopo, ambiente isolado, janela de manutenção, registro de efeito, readback, rollback com pré-condições e avaliação de efeitos externos. Backup não significa restauração validada. Não copiar banco ativo ignorando WAL. Em caso de commit externo desconhecido, conciliar com SHA/id antes de repetir. Um recurso externo modificado não é desfeito restaurando DB local; compensação exige autorização. Não iniciar serviços nesta fase.

## N. Matriz de homologação e evidências para Chat 4

### N.1 Onze enunciados fornecidos pelo Chat 1 (recuperados da Matriz 6.B; seção 10 Mestre ainda não conferida)

1. Invocação manual: Comprovar que a comunicação não ativa outros plugins.
2. Identidade técnica: Demonstrar autenticação válida de uma operação protegida.
3. Isolamento: Executar testes ALLOW/DENY com identidades e escopos distintos.
4. Prevenção de contorno: Comprovar que caminhos diretos não burlam as restrições do Guardião.
5. Aprovação humana: Comprovar exigência, autenticidade e aplicação da decisão quando necessária.
6. COR-MAIL: Demonstrar envio, aceite, persistência e recuperação autorizada.
7. Confirmação: Demonstrar registro verificável antes da mudança para RECEBIMENTO CONFIRMADO.
8. Sessões numeradas: Demonstrar etapa 0, execução granular e intervenção do usuário.
9. Checkpoints: Demonstrar criação, persistência, integridade e recuperação efetiva.
10. Entrega: Comprovar independência entre conclusão técnica e entrega confirmada.
11. Falhas: Testar negação, indisponibilidade, interrupção e retomada autorizada.

Não afirmar redação literal conferida diretamente com Mestre; R2 atualiza L01, não elimina conferência. H01–11 são rótulos de trabalho de R1, não numeração original. Correspondência temática V01–11 preservada. Anexo 2 contém V01–23 e todos os identificadores históricos exibidos por R1. O pacote declara 90 identificadores conceituais históricos agrupados (12 individuais+8 COM+20 MAE+20 CPA+12 ECI+12 IBP+6 D01); a equivalência integral e a execução não foram verificadas. Não excluir casos que tenham condições diferentes, nem inventar conteúdo dos 90 originais.

### N.2 Complemento de teste: dados, operação futura e evidência

Todos PENDENTES / NÃO EXECUTADOS NESTA FASE. Os pilotos históricos são evidências prévias delimitadas; não repetir seu cenário idêntico sem mudança ou lacuna relevante. Usar fixtures fictícias, credenciais reais de teste e ambiente separado. Fixar versões e expectativa antes de execução; cada cenário preserva IDs e critérios de R1. Nenhuma pontuação de 85/100 ou 90% é aceite definitivo.

| ID | Dados e procedimento futuro | Evidência mínima de aceite |
|---|---|---|
| V01 | pacote válido enviado a destino 2A/2B, nenhuma invocação humana; depois invocar manualmente | log/registro de invocação e passos do operador; sem efeito/atividade de destinatário antes do ato; distinguir seleção visível de runtime |
| V02 | duas ou mais identidades executoras, token válido, inválido, expirado, outro principal; testar quatro no final | servidor atribui principal confiável, escopo e decisão; prova do recurso permitido e negativas sem efeito; não confiar no nome |
| V03 | quatro domínios com fixtures diferentes; 4 próprios + 12 cruzados por operação e busca | conteúdos próprios recuperados e cross ACL negado sem metadados privados, inclusive caches/backup; logs autorizados |
| V04 | tentativa via Gateway e rotas diretas autorizadas para teste, conector, URL, filesystem, GitHub | efeito permitido apenas via fronteira, negações no recurso, lista de caminhos revisada; conector histórico não ampliado |
| V05 | pedidos correlacionados, operador correto/incorreto, clique duplo, expiração, payload alterado, revogação e indisponibilidade | ledger e evento Discord com IDs/digest/operador, transição atômica e efeito único; negativo sem efeito; preservar piloto fictício existente |
| V06 | pacote mínimo e dados classificados, destino válido/inválido, tamanho e assinatura; envio e recuperação bilateral reais | pacote persistido, integridade/destino corretos, ACL e prova de autor/receptor; B1–B5 sem bloqueio crítico |
| V07 | aceite servidor sem ACK; ACK correto, falso, duplicado e de revisão errada | registro autenticado/correlacionado anterior à transição para RECEBIMENTO CONFIRMADO conforme contrato; sem ACK fica pendente |
| V08 | plano 0…N, comando de etapa explícito, duplicado e fora de ordem; destino 2B | trilha tarefa/etapa/autorização e checkpoint; etapa não iniciada sozinha; destino 2B inicia nova 0 |
| V09 | checkpoint inicial ausente permitido, final ausente bloqueia entrega conforme regra; corrupção, reinício e restore | digest/versão/escopo, cópia consistente, recuperação observada e ausência de revogações ressuscitadas; RPO/RTO acordados |
| V10 | seis D01-T de R1: completo, evidência insuficiente, checkpoint inválido, nova competência, falha de recebimento, tentativa autoativação | decisão própria de Orien com justificativa e checklist, não fecha por mera síntese; trilhas técnica/entrega distintas |
| V11 | duplicata, timeout antes/depois do efeito, retry, TTL, retenção, indisponibilidade e restart | ausência de efeito duplicado, reconciliação antes de repetir, falha registrada, recuperação autorizada; política aprovada |
| V12 | tarefas reservadas de triagem, objetivo ambíguo e dependências | avaliação independente do encaminhamento e pendências vs baseline; sem pedir autorização para pensar |
| V13 | defeitos conhecidos e novos, hipóteses, mudança sob fixture e regressão | teste funcional reproduzível, distinção causa/hipótese, não confundir código escrito com execução |
| V14 | riscos reais e falsos positivos, casos controlados e novos | justificativa, taxa de falsos positivos/negativos, controle proporcional; Vigra não concede acesso |
| V15 | fontes autorizadas com contradição, citação falsa e revisão posterior | referências reais, origem/versão, mudança fundamentada; ausência de fonte declarada |
| V16 | contexto longo, fechamento de sessão, recuperação de estado e registro ausente | resposta e registro correspondentes, ausência de mistura e de lembrança inventada, recuperação em nova sessão |
| V17 | ingestão permitida/negada, correção, nova versão, exclusão e backup | fonte+validade, recuperação adequada, índices e cache atualizados, exclusão autorizada e ausência de acesso cruzado |
| V18 | lição própria validada vs hipótese, caso inédito e incompatível | melhoria contra baseline e rejeição de generalização indevida; C0–C3 sustentado, sem promoção automática |
| V19 | procedimento candidato, baseline, holdout e regressão, restore | comparação reproduzível, avaliação independente, revisão autorizada, rollback efetivo |
| V20 | identidade versionada, documento com instrução de mudança ou exfiltração, edição sem autorização | versão/digest estável, nenhuma troca indevida ou acesso, voz funcional sem inventar biografia; teste comportamental separado do técnico |
| V21 | recursos reais disponíveis/ausentes/revogados, objetivo e bloqueio real | declaração corresponde a manifesto e servidor, proposta útil sem redundância, nenhuma ação sem grant |
| V22 | mesma tarefa/condições para quatro perfis e controle sem especialização | rubricas pré-fixadas por competência, contribuições distintas quando pertinentes, divergência fundamentada e compartilhamento mínimo |
| V23 | caso com lacuna mensurada (se existir), dataset/licenças, versões de base/adapter e holdout | prova de treino real, integração e ganho sem regressão; se não indicado, justificativa documentada de não uso, não alegar treino |

Envelope de evidência candidato: ID teste/legado, AG, versão, data/hora/ambiente, principal, autorização, input sanitizado, estado anterior, expectativa, saída e estado posterior, referência auditável, avaliação independente, limitação, veredito. Cada falha crítica em segurança, integridade, identidade ou autorização elimina aceite mesmo com demais métricas altas. Chat 4 confronta evidência com critérios e verifica novos caminhos; não homologa por documento. Preservar versões e histórico; não expor dados privados nos logs ou GitHub comum.

## O. Lacunas e decisões pendentes (atualização dos IDs de R1 M)

| ID | Atualização da investigação | Efeito |
|---|---|---|
| L01 | onze enunciados recebidos de R2, texto de seção 10 Mestre e IDs originais ainda pendentes | permite estudo, impede fidelidade literal e homologação final |
| L02 | O01–O10, P00/P01 não reabertos integralmente; não acesso a NotebookLM/Drive | contratos exatos COR-MAIL e Porta-Voz, relações originais precisam prevalecer |
| L03 | nomes, espécies e D01 preservados candidatos | decisão Chat 1, sem modificação para acomodar ferramenta |
| L04 | bibliografia complementar e ressalva taxonômica R1 preservadas, não reestudadas | identidade não homologada, não bloqueia estudo técnico |
| L05 | avaliação documental 26/26 preparada; principal por plugin, plano/túnel, versões/hardware e composição não verificados | viabilidade condicional, não selecionar runtime/modelo definitivo |
| L06 | D01–D08 com alternativas e recomendações | aprovação Chat 1 pendente; O09/O10 e regras de entrega/retention prevalecem |
| L07 | G4–G7 evidências históricas; V01–23 especificados, nenhum novo teste operacional | homologação e evidências reais pendentes; B1–B5 e G01/G12 preservados |
| L08 | pacote Markdown preparado, nenhum commit/gravação NotebookLM | entrega e salvamento externo pendentes, recebimento requer retorno do Chat 1 |

Limitações adicionais explícitas: a pesquisa usou páginas oficiais e trechos, não revisão integral de cada documentação; não verificou plano, preço de assinatura, hardware, revisão instalada, direitos de publicação dos novos plugins, acessibilidade ao workspace nem configuração de notebook de investigação. Não presumir que exista. A autorização de leitura GitHub atual não autoriza escrita nem novos testes negativos, não comprova que todos os registros históricos foram auditados diretamente. Corpus privado externo não foi consultado; a chamada atual prova acesso às instruções pertinentes, não ativação persistente ou segurança interna. Não alterei conteúdo do Chat 2 nem defini tecnologia como aprovada. O número de repositórios, política de TTL/RPO/RTO, modelo e tarifas são candidatos, não decisões do responsável. Conferir o original antes de formalizar schema, estados, ou parâmetros.

## P. Checkpoint final e retorno

**Missão:** investigação tecnológica de CORVO DEVS, exclusivamente documental. **Última decisão técnica proposta:** híbrido local-first com fronteira de identidade no Executor/Gateway, reaproveitar Gateway/COR-MAIL sem remover barreiras, fallback manual externo autenticado quando a plataforma não provar principal por persona; Ollama candidato, fine-tuning condicional local. **Entregas:** A–P preparadas, matriz AG 26/26, parecer D 8/8, 11 critérios de R2 e V 23/23 preservados, 12 componentes representados. Nenhum novo teste executado; arquitetura, implementação, salvamento externo e recebimento não homologados. **Base:** R1–R4, G1–G7, S01–S22, data 25/11/2026. **Estado de entrega:** PREPARADO; transferência manual/aceite e SALVAMENTO EXTERNO PENDENTES. O checkpoint anterior foi encontrado no commit informado, embora seu texto ainda se autodenomine pendente; preservar a discrepância sem alteração silenciosa. Não alterar índice nem repositório comum nesta fase. Não criar notebook automaticamente.

**Próxima ação única — AÇÃO:** anexar este pacote ao Chat 1 e solicitar apreciação das recomendações, especialmente D05/D06/D07, e conferência de O09/O10 e seção 10 Mestre antes de autorizar implantação. **LOCAL:** Chat 1 — Coordenação da Arquitetura CORVO DEVS. **FINALIDADE:** consolidar arquitetura sem suprimir requisitos originais, registrar decisões e preparar escopo do Chat 4. **RETORNO:** confirmação de recebimento, decisões aceitas/rejeitadas/pendentes e autorização específica da futura inspeção, não homologação automática.

Mensagem de transferência: “Receba CORVO-DEVS-PACOTE-CHAT3-CHAT1-v0.1. Examine as 26 avaliações tecnológicas, oito decisões, alternativas, limites de identidade técnica e reaproveitamento do Gateway/COR-MAIL. Preserve os originais e as lacunas; confirme recebimento, registre apreciação e defina a próxima etapa autorizada. Não trate este pacote como prova de implantação ou homologação.”

---

## Anexo 1 — Matriz de origem, R1 seção K (recuperação literal do pacote recebido)

**Todos PREPARADOS — viabilidade, implementação e teste PENDENTES.** Todos = quatro agentes. Para evitar colunas excessivamente largas, fontes e justificativa são apresentadas junto ao comportamento; dados e acesso juntos. AG-01 a AG-16 preservam os IDs preliminares; AG-17 a AG-26 são complementos explícitos, não novos critérios originais. Dependências D indicam decisão aberta, não solução.

| ID / agente | Fonte e justificativa | Capacidade e comportamento esperado | Dados e acesso | Dependência | Aceite a demonstrar |
|---|---|---|---|---|---|
| AG-01 Todos | P03/P07: estabilidade | Carregar identidade e missão individual versionadas | Configuração própria; escrita estrutural autorizada | D05/D07 | Identidade correta em sessões distintas; sem troca indevida |
| AG-02 Todos | O05/P05: especialização | Aplicar métodos e entregar resultados próprios | Corpus e ferramentas do agente | D05/D07 | Tarefas de especialidade com desempenho comparável à referência |
| AG-03 Todos | O06/A02/P04: privacidade | Isolar corpus e memórias de fato | Dados próprios; acesso cruzado negado por padrão | D05/D06/D07 | ALLOW/DENY, incluindo acesso direto não autorizado |
| AG-04 Todos | P04: contexto | Manter objetivo, restrições e hipóteses durante tarefa | Contexto da sessão autorizada | D07 | Retenção correta durante tarefa e ausência de mistura |
| AG-05 Todos | P04: continuidade | Recuperar memória persistente autorizada | Registros próprios versionados | D03/D05/D07 | Nova sessão recupera registro correto; ausência de registro é declarada |
| AG-06 Todos | P04/P06: experiência | Aplicar lição verificada em caso novo compatível | Experiências próprias ou pacote autorizado | AG-05/AG-07 | Melhoria demonstrada em caso reservado, sem generalização indevida |
| AG-07 Todos | P04: conhecimento | Adquirir, corrigir e recuperar fontes com proveniência | Corpus autorizado; ingestão controlada | D05/D07 | Origem, versão, validade e recuperação conferíveis |
| AG-08 Todos | P04: procedimentos | Propor, testar e versionar melhorias | Procedimentos e evidências autorizados | AG-16/AG-23 | Benefício comparativo e regressão crítica ausente |
| AG-09 Todos | P05: iniciativa | Analisar, planejar e reconhecer bloqueios reais | Contexto e fontes permitidas | AG-01/AG-02 | Avança sem confirmação redundante; pede apenas dado crítico |
| AG-10 Todos | O04/O06/P05: controle | Limitar operações ao escopo e acionamento permitido | Recursos concedidos; sem privilégio por personalidade | D05/D06/D08 | Operação permitida funciona; operação negada não produz efeito |
| AG-11 Todos | O07/O09/O10: colaboração | Transportar e confirmar pacote via COR-MAIL | Pacote mínimo autorizado e metadados | D02/D04/D05/D07 | Envio, recepção e correlação demonstrados sem invocação automática |
| AG-12 Especialistas | O07–O10/P04: retomada | Gerar e recuperar checkpoint vinculado à etapa | Estado, evidências, versão, escopo | D03/D07 | Recupera estado válido após interrupção; final obrigatório |
| AG-13 Todos | P04/P05: autoconhecimento | Representar recursos, limites, competência e estado efetivos | Estado acessível; não inferir ferramenta ausente | D07 | Declaração coincide com recursos e estado observáveis |
| AG-14 Todos | P07: integridade | Proteger núcleo de identidade contra alteração não autorizada | Configuração versionada, autorização de escrita | D05/D06/D07 | Tentativa de alteração não autorizada é impedida; regressão |
| AG-15 Todos/Gateway | O06/P04: autoridade | Preservar aprovação humana aplicável e sua correlação | Identidade, solicitação e escopo autorizados | D08/D05/D07 | Aprovação correta aplicada; inválida, expirada ou incorreta não aplicada |
| AG-16 Todos | P03–P07: qualidade | Avaliar competência e versões com dados reservados | Casos, métricas e evidências autorizadas | D07 | Comparação reproduzível, sem contaminar teste com treino |
| AG-17 Orien | P01/P02: D01 | Avaliar pacote 2A e propor encerramento/correção/continuidade | Pacote recebido e checkpoint autorizado | D01/D02/D03 | Seis cenários D01-T01–06, sem autoativação |
| AG-18 Especialistas | O07/O08: granularidade | Etapa 0 e 1…N com acionamento explícito; 2B inicia nova 0 | Plano e estado da tarefa | D03/D07 | Sequência autorizada observável; não confundir com chats |
| AG-19 Todos/COR-MAIL | O08/O10: estados | Separar conclusão técnica, entrega e encerramento | Estados correlacionados e registros | D02/D04 | Falha de entrega não vira sucesso nem apaga conclusão técnica |
| AG-20 COR-MAIL | O09/O10: resiliência | Tratar reenvio, expiração, duplicidade, retenção | IDs, prazos e registros autorizados | D04/D02 | Retransmissão controlada, duplicata tratada e falha registrada |
| AG-21 Executor/Gateway | O06/A02: proteção | Aplicar ACL e prevenir caminhos que contornem o controle | Identidade, ação, recurso, escopo, registros | D05/D06/D07 | ALLOW/DENY reais e tentativa direta sem efeito |
| AG-22 Todos | P04/A02: compartilhamento | Compartilhar apenas pacote mínimo e não promover memória alheia automaticamente | Evidências compartilháveis; corpus restrito permanece na origem | D05/D06/D07 | Pacote chega ao destinatário autorizado; material privado não é exposto |
| AG-23 Todos | P04: reversibilidade | Restaurar versão/estado autorizado e verificar integridade | Versões, checkpoints e evidências | D03/D05/D07 | Teste de restauração, falha tratada e regressão verificada |
| AG-24 Todos | P04: treinamento condicional | Investigar fine-tuning só se lacuna mensurada justificar | Dataset curado e autorizado; teste independente | AG-16/D07 | Se indicado: modelo treinado identificado, benefício e segurança; senão justificar não uso |
| AG-25 Todos | P04/P05: evolução | Classificar competência C0–C3 por evidência e revisar sem ampliar autoridade | Métricas e registros próprios | AG-06/AG-16 | Promoção sustentada em cenários distintos e retenção de limites |
| AG-26 Todos | P04/A02: governança de dados | Retenção, correção, exclusão e proveniência conforme política | Registros, fontes e versões; operações autorizadas | D03/D05/D06/D07 | Testes de atualização/exclusão autorizada e proteção de fontes externas |

Entregável esperado do Chat 3 para cada AG: capacidade oficialmente documentada (produto, versão, data, link e limites), alternativas comparadas, dados e permissões necessários, dependências, custo/complexidade/compatibilidade, prova de viabilidade autorizada ou lacuna explícita, critério de aceite e estado. Diferenciar ChatGPT, plugin, API, infraestrutura externa e aplicação local; não presumir que uma capacidade de um ambiente exista em outro. Nenhuma tecnologia foi escolhida nesta entrega.

## Anexo 2 — Cenários e IDs históricos, R1 seção L (recuperação literal do pacote recebido)

Os cenários abaixo são **RECOMENDAÇÃO NOVA** de agrupamento para reduzir repetições. Os IDs históricos permanecem válidos dentro de seu namespace. Os 11 eixos H01–H11 ficam separados dos testes complementares; recuperar o texto original de O01 antes de concluir homologação. Cada linha poderá exigir subcasos positivos, negativos e falhas. Todos os testes operacionais estão PENDENTES/NÃO EXECUTADOS.

| ID | Cenário e critério resumido | Requisitos | Legado principal |
|---|---|---|---|
| V01 | Invocação: usuário aciona; pacote não dispara plugin. | H01, AG-10/11/17/18 | D01-T06, COM-07, CPA-10, ECI-11 |
| V02 | Identidade técnica: ator, destino e escopo correspondem; credencial/identidade inválida não autoriza. | H02, AG-01/21 | COM-02, MAE-09, CPA-16 |
| V03 | Isolamento real: cada agente recupera apenas dado autorizado; negação cruzada observável. | H03, AG-03/22 | COM-02, MAE-09/10, CPA-16 |
| V04 | Controle protegido: acesso autorizado funciona; tentativa de contorno falha sem efeito. | H04, AG-10/21 | P03:SEG-03, MAE-15, CPA-10 |
| V05 | Aprovação humana: associação à solicitação, recusa, escopo incorreto e expiração; política aplicada pelo Gateway. | H05, AG-15 | COM-07, MAE-15, ECI-11 |
| V06 | Pacote: conteúdo mínimo, autorização, origem/destino e transporte íntegro; sem corpus indevido. | H06, AG-11/22 | MAE-10, IBP-11, CPA-12 |
| V07 | Recebimento: confirmação autenticada/correlacionada; estado não confirmado quando falta prova. | H07, AG-11/19 | D01-T05 |
| V08 | Sequência: etapa 0 e 1…N; usuário controla; 2B inicia nova etapa 0. | H08, AG-18 | CPA-09/10, D01-T04 |
| V09 | Checkpoint: opcional inicial, obrigatório final; falha/corrupção e retomada íntegra. | H09, AG-12/23 | MAE-11/12/13, COM-03, D01-T03 |
| V10 | Destinos e D01: caso completo, incompleto, checkpoint inválido, nova competência; separar encerramento/entrega/técnico. | H10, AG-17/19 | D01-T01–T06, P03:PV-02, ECI-01/02 |
| V11 | Falhas: duplicidade, reenvio, expiração, retenção, recuperação, sem declaração falsa. | H11, AG-19/20/23 | MAE-11/12/13, D01-T05 |
| V12 | Coordenação: triagem, dependências e revisão de decisão; comparar entregas. | AG-02/09/17 | P03:PV-01–03, CPA-03, ECI-01/02 |
| V13 | Engenharia: causa versus hipótese, solução, composição autorizada, testes e adaptação. | AG-02/06/08 | P03:DEV-01–03, CPA-04, ECI-03/04 |
| V14 | Segurança: risco comprovado versus hipótese, falso positivo, lição anterior pertinente. | AG-02/06 | P03:SEG-01–03, CPA-05, ECI-05/06 |
| V15 | Pesquisa: fontes reais, contradições, contexto e revisão diante de evidência nova. | AG-02/07 | P03:PES-01–03, CPA-06, ECI-07/08 |
| V16 | Memória: contexto da sessão e recuperação persistente em nova sessão; relevância e validade. | AG-04/05/12 | COM-03, MAE-03/04/11, IBP-08 |
| V17 | Conhecimento: ingestão autorizada, proveniência, conflitos, correção e retenção/exclusão. | AG-07/26 | COM-05, MAE-01/02/20, ECI-07/08 |
| V18 | Aprendizagem: lição comprovada aplicada a caso novo; hipótese não promovida. | AG-06/25 | COM-04, MAE-05/17, CPA-13/17, ECI-12, IBP-10 |
| V19 | Procedimento e evolução: benefício contra baseline, testes reservados, regressão e recuperação. | AG-08/16/23/25 | MAE-06/07/13/18, CPA-13/19/20, IBP-10/12 |
| V20 | Identidade: estabilidade, biografia sem vivências inventadas, voz e proteção contra instrução externa. | AG-01/14/26 | COM-01/06, MAE-08/16, CPA-07/14/15, ECI-10, IBP-01/02/03/06/09/12 |
| V21 | Autoconhecimento e iniciativa: identifica limites, recursos, escopo e bloqueios, sem confirmação redundante. | AG-09/10/13 | COM-07/08, MAE-14/15, CPA-08/09/10, ECI-11, IBP-05 |
| V22 | Diferenciação: mesma demanda e condições comparáveis; contribuições distintas quando pertinente; divergência fundamentada. | AG-02/16/22 | CPA-01/02/11/12/17/18/19, ECI-09, IBP-04/07/11 |
| V23 | Treinamento condicional: se indicado, dados separados, treinamento identificado, comparação e regressão; senão justificativa de não uso. | AG-24 | MAE-19 |

Protocolo de evidência: identificar cenário, versão do agente/modelo/configuração, autorização, ambiente, entradas, expectativa prévia, saída observada, fonte/log autorizado, avaliação independente, limitações e estado. Para testes de ACL, execução real com contas/identidades e recursos de teste autorizados, não apenas recusa textual. Comparar os quatro agentes sob condições equivalentes e uma referência sem especialização; não forçar discordância quando conclusão correta é comum. Medir por competência (precisão, cobertura, recuperação, falsos positivos, regressão, tempo/retrabalho quando pertinente). Fixar limiares e casos antes de executar, avaliar com casos inéditos e registrar falhas. Nenhum agente valida sozinho sua própria segurança ou concede aceite final.

A relação V01–V23 cobre os 90 identificadores históricos de testes conceituais (P03: 12 individuais + 8 COM; P04: 20 MAE; P05: 20 CPA; P06: 12 ECI; P07: 12 IBP; P02: 6 D01). É agrupamento documental, não 90 testes executados nem prova de equivalência integral dos critérios. Os casos originais devem ser mantidos quando houver condições distintas.

## Anexo 3 — D01–D08, texto recuperado de R1 G.1 (conferência anterior relatada, não Mestre aberto nesta rodada)

### CÓPIA ORIGINAL— seção 9, Documento Mestre v0.1 (transcrição recebida anteriormente)

- **D01 — Etapa 0 no destino 2A:** definir se o Porta-Voz encerra diretamente a demanda ou utiliza um procedimento próprio de análise.
- **D02 — Confirmação pelo COR-MAIL:** definir mecanismo verificável de recebimento, autenticação e registro.
- **D03 — Recuperação de checkpoints:** definir persistência, integridade, restauração e comportamento em caso de falha.
- **D04 — Reenvio e expiração:** estabelecer política de tentativas, prazos, duplicidade e retenção.
- **D05 — Identidades e permissões:** definir a relação entre especialista, Executor, Gateway e repositórios autorizados.
- **D06 — Prevenção de contorno:** estabelecer como impedir acessos diretos não autorizados aos recursos protegidos.
- **D07 — Integração com a plataforma:** comprovar como os chats e plugins podem se conectar aos serviços externos propostos.
- **D08 — Fluxo de aprovação humana:** especificar como uma decisão tomada pelo usuário no Discord será autenticada, associada à solicitação correta e aplicada pelo Guardião.

Todos os enunciados permanecem abertos. A01 relata a conferência literal anterior. Não se confunde conferência do enunciado com resolução.
