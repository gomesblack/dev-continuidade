# Contrato de solicitação e entrega — DEVS ↔ Estúdio (v1.1.1)

**Data:** 2026-11-26  
**Estado:** APROVADO E APLICADO DOCUMENTALMENTE por autorização expressa do responsável em 26/11/2026 (P4); NÃO HOMOLOGADO OPERACIONALMENTE. Base v1.1 preservada (blob `4c0d4f65b6af4015a584c390c81f1ddc3f543b13`). Minuta aprovada: `contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1-CANDIDATA.md` (blob `b4a4766297716af9c90366247d2cc326c89bd5ab`).  
**Autoridade:** decisão posterior expressa registrada na ADR-005; preserva as salvaguardas aplicáveis da ADR-004 e do contrato v1.0 (blob `95b1231c13eed14143fec72811ec345faa7692fd`).  
**Histórico:** piloto manual v1.0 autorizado em 21/11/2026, sem execução/validação comprovada. Não é homologação dos fluxos v1.1 ou v1.1.1 nem autorização automática para ampliar aquele piloto.  
**Fronteira:** DEVS NEXO é o projeto ChatGPT de desenvolvimento técnico da aplicação existente e futuras aplicações. GPT ESTÚDIO é o projeto ChatGPT de criação e produção de animes. A aplicação Ubuntu existente permanece em `/home/gomes/Documentos/Estudio/app/driver`; não criar duplicata. Atribuição de responsabilidade não transfere permissões, arquivos, credenciais nem capacidade de execução. Este contrato não implanta API, MCP, COR-MAIL, repositório de especialista ou automação.

## 1. Atores e responsabilidade

| Papel | Responsabilidade | Proibição |
|---|---|---|
| Responsável | Define prioridade/escopo; autoriza compartilhamento, alterações e aceite | Não é obrigado a transferir todo o contexto/corpus |
| ESTÚDIO (projeto; Frank, porta-voz, quando pertinente e autorizado) | Formula necessidades criativas, critérios e restrições; avalia utilidade e adequação à produção; devolve feedback | Não concede permissões ao DEVS nem assume automaticamente a engenharia ou integração técnica |
| DEVS (projeto) | Planeja, diagnostica, projeta, prepara, implementa, integra, testa e corrige quando autorizado e com acesso efetivo; documenta sua continuidade e evidências | Não se apresenta como persona fixa, não altera runtime sem autorização e acesso reais, não cria aplicação paralela |
| Persona selecionada no DEVS (ex.: Alan Nicolas fechado) | Usa identidade/método próprios e competência para análise e contribuição técnica autorizadas; indica proveniência | Não herda conta, chaves, identidade técnica, corpus ou memória de outro especialista |
| Persona consultada no DEVS (ex.: Lamport Clone — TLA, quando autorizado) | Recebe somente chamado aprovado e devolve parecer, limitações e artefato liberável | Não lê área privada do solicitante |
| Executor técnico autorizado, quando necessário | Realiza operação delimitada no ambiente real em atendimento à engenharia DEVS, conforme autorização, acesso efetivo, análise de impacto, backup/rollback quando aplicáveis e comprovação de resultado | Não ganha autoridade por nome de persona ou projeto; não assume integração/validação pela mera entrega de código |

**Nota:** Alan operacional/equipe do Estúdio citados na v1.0 são referências históricas, não um executor automaticamente nomeado pela v1.1. Alan documental e Alan operacional são distintos. Nenhuma pessoa/plugin é automaticamente homologada porque consta nesta tabela. O operador encaminha manualmente. Usar um especialista por chat reduz mistura intencional, mas não estabelece ACL ou segregação técnica da memória do Projeto ChatGPT.

## 2. Ciclo MANUAL (fase 1)

1. **Solicitação:** ESTÚDIO (Frank, se pertinente e autorizado) → responsável → chat DEVS, com problema, necessidade, contexto MÍNIMO permitido, objetivo e aceite. Se não houver autorização para compartilhar dado, omitir/redigir. Demandas técnicas próprias do DEVS também podem ser abertas pelo responsável, sem encaminhamento criativo artificial.
2. **Triagem DEVS:** verificar se a necessidade é real, se já existe solução reutilizável, escopo, restrições e competências. Preparar `CH-<ID>` e `TA-<ID>`; não abrir novo projeto sem aprovação.
3. **Consulta autorizada, quando necessária:** especialista solicitante fornece pergunta, hipóteses, arquivos LIBERADOS e critérios. Responsável copia/encaminha para o chat do especialista destinatário, selecionando-o conforme a plataforma. **Sem transferir conversas ou corpus integrais**. O pacote não ativa plugin nem amplia permissões.
4. **Análise e evidência:** destinatário produz parecer com método, resultados, testes efetivamente executados, hipóteses, limitações, decisões, referências e artefatos com localização verificável.
5. **Devolução:** responsável confere e autoriza cópia de pacote resumido à área compartilhada consultiva. Retorna parecer e localização ao solicitante. Área compartilhada NÃO recebe materiais privados nem acesso direto ao repositório exclusivo do destinatário.
6. **Engenharia e aceite técnico DEVS:** comparar entrega com critérios; devolver para revisão se insuficiente. Se a demanda exigir implementação, verificar baseline real, contratos afetados, segurança, viabilidade, autorização específica, acesso, impacto, backup e rollback antes de qualquer efeito. Conduzir a implementação/integração e testes no contexto DEVS apenas quando esses pré-requisitos estiverem satisfeitos; caso contrário preparar a solução e registrar PENDENTE. Documentar resultados observados e limitações. A aceitação técnica aplica-se ao escopo efetivamente comprovado. Se aprovada para encaminhamento, gerar handoff ao ESTÚDIO via responsável, com estado e limites explícitos.
7. **Recebimento e avaliação ESTÚDIO:** o projeto criativo recebe o pacote autorizado, confirma recebimento e avalia adequação às necessidades da produção de animes. Devolve aceite criativo, recusa fundamentada ou novas exigências via responsável. Pendência técnica retorna ao DEVS; não transferir automaticamente a responsabilidade de implementação. O responsável decide o aceite aplicável conforme critérios, evidências e autorização vigente; envio, recebimento, aceite técnico, aceite criativo e encerramento são eventos distintos. Nenhum deles é inferido do outro.

Este ciclo não obriga que toda demanda atravesse todos os especialistas ou projetos; consulta e retorno criativo são utilizados quando pertinentes ao objetivo autorizado. O responsável pode encaminhar a próxima ação sem ceder autoridade técnica ou acesso privado.

## 3. Contrato mínimo de um CHAMADO

- `chamado_id`, `atividade_id`, `versao`, `data`.
- `origem` e `destino` (papéis e plugin **se efetivamente selecionado**); responsável que autorizou.
- `problema`, `impacto`, `objetivo`, `escopo_incluso`, `escopo_excluido`.
- `entradas_compartilhaveis`: referências mínimas, versão e proveniência; **sem credenciais, informações operacionais privadas, corpus de persona, dados pessoais desnecessários**.
- `criterios_de_aceite`, `prazo` quando informado, `riscos`, `proxima_acao`.
- `estado`: PREPARADO / ENCAMINHADO / EM_ANALISE / PARECER_RECEBIDO / APROVADO_PARA_TRANSFERENCIA / REJEITADO_COM_JUSTIFICATIVA / ENCERRADO.

O estado de fluxo de chamado não substitui os rótulos de prova PREPARADO/INSTALADO/VALIDADO/CONCLUÍDO/PENDENTE. Registrar separadamente, quando aplicável, evidência de encaminhamento, recebimento, aceite técnico e avaliação criativa. Não introduzir novos estados obrigatórios de máquina neste contrato manual; a confirmação é registro explícito, não inferência. ENCERRADO exige o aceite aplicável ou decisão fundamentada de encerramento; não significa validação técnica inexistente.

## 4. Contrato mínimo de ENTREGA / HANDOFF

O pacote independente deve permitir que outro especialista continue sem ler o chat original:

1. **Identificação:** `CH/TA`, autor documental (plugin/versão se confirmado), atividade, data e autorização.
2. **Destino do trabalho:** objetivo, critérios de aceitação, contexto admissível, ponto de início e limite de fim.
3. **Baseline:** fonte/código/contratos/versões observados, ou `NÃO VERIFICADOS`.
4. **Abordagem:** alternativas analisadas, escolha e motivo, dependências, riscos e rollback.
5. **Artefatos:** nome, caminho ou endereço autorizado, commit/hash **do artefato compartilhável**, formato, integridade e como reproduzir; `NÃO SALVO` quando não há prova.
6. **Testes:** ambiente, comando/ação quando autorizado, resultado observado, limitações; hipóteses separadas de prova.
7. **Resultado:** requisitos atendidos/não atendidos, parecer, contradições e restrições.
8. **Segurança:** o que foi efetivamente compartilhado, destinatários autorizados, privacidade e eventuais informações omitidas.
9. **Continuidade:** última ação validada, bloqueios, uma próxima ação de recepção.
10. **Aceite:** declaração expressa do responsável ou decisão documentada sob delegação válida e delimitada, sem confundir `aprovado para envio`, recebimento, aceite técnico e aceite criativo; registrar o que efetivamente se comprovou.

O pacote pode conter texto de especificação, código preparado ou teste sintético com **rótulos adequados**. Pode também descrever resultado técnico realmente integrado/testado, desde que autorizado e sustentado por acesso, ambiente, ação, observação e evidência verificável. PREPARADO = escrito; INSTALADO = integrado; VALIDADO = comportamento real observado no escopo; CONCLUÍDO = aceite cumprido; PENDENTE = falta autorização, acesso ou prova. Não alegar execução ou integração a partir de texto, teste sintético ou encaminhamento.

## 5. Layout da ÁREA COMPARTILHADA (apenas proposta)

Proposta de organização **no repositório consultivo DEVS atual**, se autorizado e apenas para conteúdo liberado:

```text
colaboracoes/
  CH-0001/
    SOLICITACAO.md
    ENTREGA-TA-0001.md
    PARECER-DE-ACEITE.md
```

Criar essa estrutura NÃO separa permissões de especialistas: **todos os leitores com acesso ao mesmo repositório podem ler seus arquivos**. Se o material não for compartilhável com todos os autorizados desse repositório, **não gravar ali**. Áreas privadas futuras precisam de repositórios/contas e autenticação com privilégios independentes, se suportados pela plataforma, e testes ALLOW/DENY. Não gravar credenciais ou `serial` em prompt: um identificador público não é segredo de autenticação. `gomesblack/dev-continuidade` recebe somente registros/metadados consultivos autorizados, não corpus, datasets, documentos privados, bancos, código operacional ou logs brutos. Arquivos restritos permanecem em destinos isolados autorizados. Não acessar Google Drive por nenhum meio. Conforme ADR-005 §3 e instruções v3.7 §7, a fase 1 consiste em avaliar a documentação da área própria de Alan, usando apenas inventário ou cópia disponibilizados pelo responsável, e, somente após comparação das estruturas e comprovação de ACL conforme ADR-005 §5, avaliação de permissões reais e autorização específica, copiar de modo não destrutivo para um destino GitHub isolado e aprovado de Alan, preservando originais, inventário, integridade, acesso autorizado, negativas de acesso, recuperação e rollback. A fase 2, relativa exclusivamente à documentação própria de Lamport, somente poderá ser iniciada após homologação da estrutura e do procedimento da fase Alan, com escopo, destino isolado e autorização próprios. Não há transferência de corpus, memória, credenciais, permissões ou identidade de Alan para Lamport; o repositório comum não é destino automático de corpus. Nenhuma migração é autorizada por esta redação.

## 6. Exemplos, sem execução

**CH-0001 — Requisito de caixas privadas:** Frank, se autorizado, encaminha pelo responsável necessidade de um contrato de acesso entre executores. O DEVS prepara a especificação consultiva; o responsável encaminha ao plugin Lamport, quando efetivamente selecionado e autorizado, um modelo sanitizado de estados e invariantes. Lamport devolve propriedade formal e um parecer indicando se houve exploração de estados ou apenas revisão textual. O responsável encaminha somente o parecer aprovado ao solicitante. O DEVS avalia o parecer, verifica a aplicação real se autorizado e com acesso, e conduz eventual integração técnica segundo a etapa 6. O ESTÚDIO avalia a utilidade para a produção, se pertinente, e devolve feedback. Se faltar autorização/acesso/prova, integração permanece PENDENTE.

**Não é prova:** este exemplo não executa teste TLA+, não cria ticket real nem dá permissão a Lamport. Também não retoma COR-MAIL, não ativa nenhum componente e não autoriza mudança de runtime.

## 7. Evolução futura, fora do escopo atual

COR-MAIL e integrações MCP/interação visual aparecem nos registros históricos da aplicação do Estúdio; isso não comprova integração produtiva vigente. Sob a ADR-005, eventual desenvolvimento técnico autorizado pertence ao DEVS, sem transferir o runtime para o projeto ChatGPT. Integração exige nova autorização, interface de serviço isolada, ACL, contrato e testes. Fine-tuning, RAG, base vetorial e automação entre plugins são propostas futuras e não bloqueiam o fluxo manual. Não criar aplicação paralela, nem iniciar COR-MAIL, MCP ou inspeção M-B por consequência deste contrato. O CORVO DEVS permanece em sua continuidade própria.

## 8. Critérios de homologação do contrato

- **H1 — Clareza:** o responsável entende quem solicita, por quê, o que será feito e quando termina.
- **H2 — Compartilhamento mínimo:** um pacote legítimo chega ao destinatário sem acesso direto ao corpus privado ou repositório alheio.
- **H3 — Proveniência:** o parecer identifica autor/versão, fonte de informação, testes executados e limitações.
- **H4 — Continuidade:** outro chat retoma com arquivo/pacote e uma próxima ação, sem exigir transcrição integral de mensagens.
- **H5 — Separação e prova:** DEVS conduz a engenharia, ESTÚDIO conduz a produção criativa. Nenhuma etapa afirma execução/validação operacional sem autorização, acesso efetivo, ambiente identificado, teste/ação pertinente e evidência observável. A responsabilidade técnica não implica permissão; resultado preparado, envio, recebimento, validação e aceite não são equivalentes.
- **H6 — Reversibilidade:** falha ou discordância produz revisão controlada, não sobrescrita de arquivo privado.
- **H7 — Auditoria:** salvamento só é confirmado por caminho real, commit e releitura.

**Estado dos testes H1–H7 para v1.1.1:** PENDENTES; nenhum teste novo executado. Os sete critérios da v1.1 são preservados literalmente. A autorização histórica do piloto v1.0 não homologa v1.1/v1.1.1. A autorização de aplicação documental P4 não autoriza o piloto revisado; confirmar autorização específica aplicável ao piloto antes de executá-lo. A regra de aceite delegado do plano G01–G12 não amplia autorização operacional. H2 não substitui G07 (ACL técnica ALLOW/DENY).

**Limite da autorização:** esta revisão foi autorizada somente para aplicação documental no GitHub privado; não autoriza publicação externa, acesso direto à aplicação, integração produtiva, importação de dados ou alteração de permissões. Simulações e pacotes preparados devem ser rotulados e não homologam H1–H7 sem prova. Nenhum encaminhamento entre projetos/plugins foi realizado nesta aplicação documental.
