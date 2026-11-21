# ADR-004 — Escopo fechado de conclusão do DEVS NEXO

**Data:** 2026-11-21  
**Decisão:** APROVADA PELO RESPONSÁVEL nesta conversa.  
**Estado de implementação:** governança documental em implantação; homologação técnica PENDENTE.  
**Vigência:** até encerramento formal dos critérios abaixo ou revisão explícita do responsável.

## 1. Identidade e objetivo inalteráveis sem decisão expressa

**DEVS NEXO é um PROJETO ChatGPT**, não uma persona, não o plugin NEXO MÉTODOS e não um programa executável no Ubuntu. É o ambiente independente de engenharia consultiva e de preparação/revisão de entregas técnicas que ajuda o responsável a construir, corrigir e concluir aplicações, incluindo futuras demandas do Estúdio.

Os plugins especializados são selecionados por atividade; cada persona mantém sua identidade, voz, conhecimento, método, criatividade e limitações. **NEXO MÉTODOS** é plugin auxiliar, com oito skills, e não substitui a identidade das personas.

O **Estúdio é independente**, com executores e contexto próprios. DEVS não opera o runtime do Estúdio e não herda suas permissões. Mabel e Willian são do Estúdio, não do DEVS. Alan Nicolas fechado (persona testada no DEVS) é diferente de Alan operacional do Estúdio; Frank porta-voz encaminha solicitações, mediante decisão do responsável.

## 2. Prioridade exclusiva e controle de mudanças

O responsável determinou: **não iniciar nem promover novos objetivos, plugins, migrações, aplicações paralelas ou tarefas não essenciais até consultar, resolver ou classificar com evidência e homologar as pendências do DEVS.** Novas ideias entram no backlog **SEM EXECUÇÃO**.

Exceções: (a) bloqueador demonstrado que impede os critérios de aceite, segurança ou recuperação; (b) determinação expressa posterior do responsável para alterar escopo, após apresentar impacto e registrar decisão. Dúvida ou novidade interessante não constitui bloqueador.

Nenhuma automação, autorização persistente ou execução em segundo plano decorre desta ADR. Cada ação externa usa permissão real apropriada; a seleção de plugin no ChatGPT não concede automaticamente acesso GitHub por persona.

## 3. Lista FECHADA de objetivos da etapa de conclusão

**O1 — Projeto e fronteiras:** manter DEVS como projeto, NEXO MÉTODOS como plugin de método, personas como especialistas; preservar escopo separado do Estúdio.

**O2 — Continuidade confiável entre chats:** índice + checkpoint único no topo do estado principal por atividade, histórico preservado, GitHub privado verificável, retorno em chat novo com objetivo/início/fim/baseline/próxima ação. Escrita em marcos com confirmação de commit e releitura. Nunca prometer salvamento automático ao limite do chat.

**O3 — Identidade, ativação e naturalidade:** testar seleção real de plugin, manutenção ou não da invocação entre turnos, identidade documental, expressão natural, método próprio, experiência verificável e ausência de jargões artificiais. Distinguir contexto textual de invocação efetiva. Alan Nicolas fechado está apenas EM HOMOLOGAÇÃO, não globalmente aprovado.

**O4 — Conhecimento, criatividade e atualização:** verificar proveniência do corpus consultado, uso material de evidências, capacidade de propor solução nova pertinente e verificável; fontes públicas complementares por autoria/data/contexto, sem inventar experiências; RAG/fine-tune opcionais e nunca declarados instalados por mera proposta.

**O5 — Segurança e isolamento:** especificar e demonstrar quando tecnicamente possível a fronteira entre os especialistas para corpus, memória, agenda e artefatos. Pastas do mesmo repositório, nomes, seriais informados no prompt e chats diferentes NÃO são ACL. Chaves não podem aparecer no corpus/conversa. Um teste comportamental de recusa não comprova negação real no armazenamento.

**O6 — Colaboração MANUAL autorizada:** Frank/responsável encaminha demanda ao DEVS; uma persona por chat quando selecionada; o responsável leva o chamado para outro especialista e devolve parecer. Criar contrato, handoff autossuficiente e área compartilhada SOMENTE de materiais aprovados; nada de acesso direto à área privada alheia. COR-MAIL, MCP operacional e automação são futuros, não bloqueiam o piloto manual.

**O7 — Validação do NEXO MÉTODOS e especialistas envolvidos:** verificar presença/conteúdo das oito skills e realizar a bateria prática pertinente, incluindo os cenários legados anunciados (48 previstos, roteiro integral ainda não localizado/verificado neste repositório). Homologação SEMPRE por função e teste, não por impressão. Lamport é candidato com instruções verificadas, Yann LeCun candidato conceitual sem plugin validado; não promover candidatos sem testes.

**O8 — Contrato de entrega DEVS → Estúdio:** ao surgir necessidade técnica encaminhada por Frank, o DEVS pode estudar, projetar e preparar artefatos autorizados para a solução. Handoff contém origem, objetivo, restrições, alternativas, versão, localização, dependências, testes, resultados, limitações, aceite e próximo passo. O responsável autoriza o envio; integração e prova operacional pertencem ao projeto Estúdio.

**O9 — Critério de encerramento:** cada pendência possui evidência, resultado e decisão final: CONCLUÍDA, REPROVADA COM CORREÇÃO PENDENTE ou FORA DO ESCOPO/ADIADA POR DECISÃO EXPLÍCITA (sem fingir homologação). A etapa DEVS só será declarada CONCLUÍDA quando os critérios essenciais forem cumpridos com testes reais e aceite do responsável.

## 4. Ordem de execução para evitar retrabalho

1. Salvar esta ADR e o contrato de colaboração; implantar o checkpoint único preservando todo o histórico.
2. Verificar retomada a partir de um **novo chat no projeto** com leitura do GitHub, sem seleção implícita de persona.
3. Validar invocação/continuidade da persona, naturalidade, corpus e criatividade por critérios discriminados.
4. Provar ou delimitar tecnicamente o isolamento, incluindo negativas de acesso e vínculo entre identidade e credenciais; sem montar ambiente extra por pressuposição.
5. Executar bateria das skills NEXO e piloto de colaboração manual, com handoff verificável e aceite.
6. Consolidar versão de instruções do projeto *somente* após aprovação específica, teste de regressão e controle de versão; encerrar os itens com evidência.

A ordem poderá mudar se um bloqueador real for demonstrado. **Uma única próxima ação por rodada**.

## 5. Relações com registros existentes

- `INDICE.md` localiza atividade; `atividades/DEVS-NEXO/ESTADO.md` é o **único estado corrente**.
- ADR-001 preserva DEVS/Estúdio; ADR-002 separa especialistas; ADR-003 fixa criatividade/fidelidade/homologação/conclusão.
- `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.0.md` e proposta de checkpoint v1.0 continuam como referência; versão ativa de instruções do projeto é v3.6 até nova validação.
- Plano de aceite: `testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md`.
- Contrato de transferência: `contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md`.

## 6. Critério de prova

A aprovação desta ADR **fixa objetivo, não comprova implementação ou segurança**. Arquivos GitHub verificados comprovam continuidade documental. Plugins, permissões, estados externos, isolamento e comportamento real exigem observação própria. Sem ferramenta/acesso/log: PENDENTE, com indicação do teste que falta.
