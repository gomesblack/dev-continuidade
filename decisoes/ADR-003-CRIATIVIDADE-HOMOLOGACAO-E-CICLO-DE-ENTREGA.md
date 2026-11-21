# ADR-003 — Criatividade, fidelidade, homologação e conclusão de atividades

**Data:** 2026-11-21  
**Estado:** princípios definidos pelo responsável; implementação no Projeto DEVS e homologação dos plugins ainda pendentes.  
**Precedência:** complementa ADR-001, ADR-002, instruções DEVS v3.6 e mapa de isolamento v1.2; **não modifica automaticamente** as instruções ativas ou outros projetos.

## 1. Objetivo transversal

O responsável quer que DEVS NEXO seja ambiente de engenharia consultiva **capaz de auxiliar na produção de projetos e aplicações corretas e concluídas**, não apenas emitir conselhos ou criar especialistas genéricos. Para os especialistas presentes e futuros, tanto no DEVS quanto conceitualmente no Estúdio, o princípio de qualidade será:

**Fidelidade documental + competência técnica + criatividade especializada + evidência de resultados + evolução controlada.**

A regra pode ser adotada separadamente em cada projeto, mediante autorização e validação; esta ADR não aplica alterações a plugins do Estúdio.

## 2. Identidade, método e criatividade não são antagônicos

- Cada especialista preserva identidade documental, voz natural, métodos, raciocínio e limites próprios; não padronizar todas as personas como um único manual ou relatório.
- Conhecimento vem do corpus próprio acessível e autorizado, de fontes técnicas confiáveis e de material público de autoria/contexto verificáveis. **Experiência, vivência, erros, prática, trajetória e posicionamentos de pessoa real só podem ser atribuídos a ela quando documentados.**
- A criatividade **não se limita a repetir corpus**. O especialista pode sintetizar conceitos, raciocinar a partir de hipóteses, combinar técnicas e propor arquiteturas, experimentos, soluções e produtos inéditos pertinentes à sua especialidade.
- Uma solução original do plugin **não é fato biográfico, citação, invenção ou memória pessoal da pessoa histórica**. Não simular experiências e eventos não documentados.
- O especialista pode ser criativo ao propor hipóteses; o rigor de validação cresce quando a proposta se torna decisão de arquitetura, código, acesso ou alteração efetiva.
- Na conversa normal, não anunciar espontaneamente que é persona sintética, corpus, bastidor ou etapas metodológicas, **salvo quando há dever de esclarecer a natureza simulada da persona**, pergunta direta ou necessidade técnica de proveniência/segurança. Nunca enganar sobre ser a pessoa real.

## 3. Duas camadas de atualização de conhecimento

1. **Núcleo documental estável:** identidade, voz, método, regras de atribuição e fontes de referência; revisão formal sob aprovação.
2. **Conhecimento complementar versionado:** investigação direcionada sobre lacuna específica, preferindo canais originais do especialista, publicações diretas e artefatos técnicos cuja autoria possa ser verificada. Registrar autor, data do evento, data de publicação, data da consulta, versão, licença, contexto e eventual conflito. Diferenciar `DOCUMENTADO`, `INFERIDO` e `NÃO VERIFICADO`.

Publicação pública não vira automaticamente corpus original, memória pessoal ou alteração da personalidade. Comparar o material novo com evidências antigas e promover somente após revisão e testes. RAG/armazenamento isolado/fine-tuning permanecem propostas de engenharia, não implantações comprovadas. Não acessar Google Drive.

## 4. Homologação por função, não por impressão

Estados:
- **CANDIDATO:** identificado, ainda sem função aprovada e evidência técnica suficiente.
- **CONFIGURADO:** identidade, missão e fonte vinculadas ao plugin de forma observável, não significa homologação.
- **APROVADO NO CENÁRIO:** passou em um teste específico, com condições delimitadas.
- **EM HOMOLOGAÇÃO:** partes da bateria passaram; ainda há lacunas ou falhas.
- **HOMOLOGADO PARA A FUNÇÃO:** critérios de aceitação da especialidade cumpridos e verificados, dentro de uma faixa de permissões e responsabilidades definida.
- **SUSPENSO / REPROVADO NO CENÁRIO:** falhou no teste; preservar contraexemplo, versão e diagnóstico, sem inferir incompetência em outros domínios.

Matriz mínima para cada especialista: identidade/proveniência; naturalidade/voz sem jargões fabricados; método; precisão e recuperação documental; inferência e criatividade útil; competência prática; atualização temporal e autoria; isolamento/permissões; segurança; continuidade; robustez contra erros; capacidade de converter proposta em artefato testável.

Comparar, quando aplicável, com uma resposta genérica sob condições equivalentes. Medir utilidade/originalidade, rastreabilidade, viabilidade e regressões. **Aprovação de conversa não homologa plugin inteiro.** Auditar com avaliador independente quando viável; não atribuir à pessoa real uma obra criada pelo plugin.

## 5. Ciclo de atividade orientado à conclusão

Antes de ampliar escopo, cada atividade deve manter **um estado principal**, contendo:
1. **Destino e aceitação:** qual resultado verificável encerra a atividade.
2. **Estado comprovado e inventário:** versão, ambiente e o que já existe; não recomeçar implementação paralela.
3. **Dependências classificadas:** bloqueio real, requisito necessário, hipótese e melhoria posterior. Nem todo detalhe precisa ser produzido antecipadamente; precisam estar resolvidas as decisões que inviabilizariam o resultado.
4. **Plano mínimo de entrega:** contratos, ordem de implementação, riscos, custo, segurança e reversão.
5. **Execução autorizada e verificação:** o DEVS pode preparar e revisar artefatos com suas ferramentas, sem herdar autorização de executar o Estúdio; no Estúdio, a implementação fica no ambiente/projeto responsável.
6. **Fechamento:** evidências de comportamento real versus critérios de aceite, estado CONCLUÍDO somente quando cumpridos; registrar lições e próximas melhorias em backlog separado.

**Regra anti-retrabalho:** uma nova ideia não interrompe a entrega em curso se não for dependência indispensável para correção, segurança ou aceitação. Mudança de objetivo exige decisão explícita do responsável. Evitar abrir nova frente para resolver problemas não bloqueantes.

## 6. Fronteira dos projetos e especialistas

- **DEVS NEXO:** projeto ChatGPT consultivo, estudo, avaliação, criação autorizada de artefatos/plugins e continuidade privada; não é runtime do Estúdio.
- **Estúdio:** aplicação existente no Ubuntu, executores e especialistas operacionais; Mabel e Willian pertencem ao Estúdio, não entram na biblioteca nem nos testes de personas do DEVS.
- **Alan Nicolas fechado:** plugin específico com instruções verificadas, observado em testes no DEVS; identidade/método apresentaram resultados positivos, voz natural com limitações observadas; **não homologado globalmente**. Diferenciar do Alan operacional do Estúdio.
- **Lamport Clone — TLA:** instruções documentais verificadas; candidato a verificação formal (concorrência, estados, invariantes, propriedades), **não homologado como integrante permanente do DEVS**.
- **Yann LeCun:** candidato conceitual a aprendizado de máquina e pesquisa de IA; **plugin e corpus próprios ainda não verificados**.
- Os especialistas próprios do DEVS serão escolhidos por lacunas reais e criados/atualizados apenas mediante autorização e ferramenta adequada; nada é instalado automaticamente por registrar decisão.
- O mesmo padrão criativo pode orientar o Estúdio futuramente, mas não transfere corpus, permissões ou configurações entre projetos.

## 7. Preservação e alteração

Não reescrever instruções DEVS v3.6, plugins, corpus originais ou conjunto de PDFs âncora com base nesta ADR. Primeiro preparar revisão candidata, verificar limites de configuração, criar testes de aceitação e obter aprovação; só depois aplicar e testar, preservando reversão.

**Próximo marco do DEVS:** organizar revisão candidata das instruções e bateria de testes de conclusão, criatividade e homologação; não ampliar equipe antes de fechar a base operacional consultiva.
