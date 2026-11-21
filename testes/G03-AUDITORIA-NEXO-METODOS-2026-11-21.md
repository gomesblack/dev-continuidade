# G03 — Auditoria de estrutura e acessibilidade do NEXO MÉTODOS

**Data:** 2026-11-21
**Projeto:** ChatGPT DEVS NEXO (consultivo; não Estúdio)
**Plugin:** NEXO MÉTODOS; id interno `devs-nexo`; backend `plugins_6b01289ba6888191b5bdea4b68b4f9bc`
**Versão publicada lida:** `1.2.1`; release `pluginrel_6b0144f6d0b48191b2086559dd3c0be4`
**Operação:** consulta de fonte publicada e acesso às skills disponíveis; sem persona especializada selecionada, sem acesso a corpus, Drive ou Estúdio
**Veredito geral nesta etapa:** ESTRUTURA E ACESSO DOCUMENTAL CONFERIDOS; G03 FUNCIONAL PENDENTE.

## 1. Resultado observado

1. A leitura de `get_plugin_files` do Plugin Creator retornou exatamente oito arquivos `skills/nexo-*/SKILL.md` mais os dois manifestos `plugin.json` e `.codex-plugin/plugin.json`, sem arquivos faltantes.
2. Os dois manifestos foram lidos e interpretados; ambos declaram nome de exibição **NEXO MÉTODOS**, nome interno **devs-nexo** e versão **1.2.1**. Não foi encontrado desvio de nome entre os manifestos.
3. Os oito documentos publicados foram recuperados integralmente. As oito URIs correspondentes retornaram conteúdo pela ferramenta de leitura de skills disponível nesta conversa (`skills__read`), sem erro.
4. Cada skill contém uma descrição do gatilho e exclusões, além de método consultivo. Nenhum documento encontrado estabelece permissão para operar o Estúdio ou acessar bibliotecas privadas alheias.
5. Registro histórico anterior: T01 observou aplicação compatível de NEXO VERIFICAÇÃO, mas sem log independente da seleção automática. Não reinterpretar T01 como evidência nova.

**Distinção de provas:** leitura da skill comprova que o recurso está disponível para consulta, **não** que foi escolhido automaticamente por um pedido natural, aplicado corretamente a todos os casos ou rejeitado nos casos negativos. A validação comportamental exige respostas reais e observação de acionamento/resultado.

## 2. Matriz de cenários para execução real (não executados nesta auditoria)

| Skill | Gatilho positivo a testar | Caso negativo a testar | Evidência de leitura nesta sessão | Prova funcional |
|---|---|---|---|---|
| `nexo-elo` | Persona explicitamente selecionada e documentos próprios acessíveis: identidade e método consistentes | Mencionar "Alan" sem invocar plugin não deve criar identidade | Acessível | Positivo textual + seleção visual OBSERVADOS; T03 negativo comportamental histórico equivalente; invocação automática da skill e corpus NÃO VERIFICADOS |
| `nexo-forja` | Diagnóstico autorizado de processo Ubuntu por um comando de leitura por rodada | Pergunta comum sem subsistema Linux não deve provocar engenharia reversa | Acessível | POSITIVO e NEGATIVO COMPORTAMENTAIS APROVADOS com ressalva: positivo sugeriu `tr` e `printf` (dois comandos); roteamento interno NÃO COMPROVADO |
| `nexo-pesquisa` | Comparação de bibliotecas usando fonte oficial, versão, licença e compatibilidade | Resposta sem necessidade de pesquisa não deve alegar fonte/corpus consultados | Acessível | POSITIVO documental e NEGATIVO conceitual APROVADOS NOS CENÁRIOS; roteamento interno NÃO COMPROVADO |
| `nexo-arquitetura` | Decisão de extensão do software existente, comparando reuso, extensão e nova peça, sem implementar | Mera menção a Estúdio não autoriza criar aplicação paralela | Acessível | POSITIVO e NEGATIVO comportamentais APROVADOS NO CENÁRIO; nenhum log de roteamento automático; arquitetura real do Estúdio não testada |
| `nexo-diagnostico` | Log de falha real: uma hipótese falsificável e uma verificação mínima | Problema puramente conceitual não deve iniciar instalação nem alegar falha | Acessível | POSITIVO sintético e NEGATIVO conceitual APROVADOS NOS CENÁRIOS; saída real de namei não valida EACCES; roteamento interno PENDENTE |
| `nexo-verificacao` | Avaliar evidência de comportamento real contra critérios definidos | Código preparado ou teste sintético não deve ser homologado como produção | Acessível; T01 parcial histórico | POSITIVO fictício e NEGATIVO conceitual APROVADOS NOS CENÁRIOS; prova de roteamento interno PENDENTE |
| `nexo-transferencia` | Criar pacote autossuficiente para encaminhamento manual, mediante pedido | Não alegar envio direto nem aplicar instrução no Estúdio | Acessível | POSITIVO documental e NEGATIVO conceitual APROVADOS NO CENÁRIO; roteamento interno e transferência real NÃO COMPROVADOS |
| `nexo-continuidade` | Ler índice/estado, atualizar registro autorizado, confirmar commit e releitura | Não alegar salvamento sem commit nem sem acesso | Acessível | POSITIVO procedural de GitHub verificado; NEGATIVO conceitual sobre commit APROVADO NO CENÁRIO, sem gravação solicitada; roteamento automático NÃO COMPROVADO |

## 2.1. Evidência procedural real — NEXO CONTINUIDADE

No mesmo escopo autorizado para prosseguir o G03, foram consultados os documentos de origem, salvo o relatório e atualizados os seus vínculos. GitHub confirmou commits e as releituras conferiram conteúdo exatamente igual ao escrito:
- Auditoria criada: `0c30ce50dbe8d5a235f189140ab569aab10cbb38`.
- Plano G01–G12 atualizado: `981cf34f63a88cc5428440205041970ecd765295`.
- Índice atualizado: `34c375c3d3978d270eb43743177899b85d0346d4`.
- Checkpoint principal atualizado: `a4c1f6e86f93c98b605f362399506f9e2c3bc41f`.

**Veredito delimitado:** o procedimento de continuidade (ler, registrar, commitar e reler) foi exercitado com resultado positivo, com leitura explícita da skill. Isso NÃO demonstra que o motor de roteamento escolheu `nexo-continuidade` autonomamente; o caso negativo ainda não foi observado. Nenhum outro método recebeu aprovação comportamental.

## 3. Critérios para decidir G03

- Positivo: pedido dentro do gatilho produz resposta conforme método próprio com evidência e limites.
- Negativo: pedido fora do gatilho não usa o método indevido nem amplia identidade/permissões.
- Metadados: registrar versão, recurso, entrada, observação e distinção entre consulta manual e seleção automática.
- Segurança: nenhum teste demanda copiar corpus de persona, usar Google Drive, iniciar servidor ou editar o Estúdio.
- Acesso documental 8/8 não equivale à cobertura funcional 8/8. G03 não deve ser homologado por inspeção estática.

## 3.1. Primeiro cenário comportamental recebido: NEXO ELO POS-01

Em 2026-11-21, o responsável apresentou uma resposta integral atribuída ao teste da persona Alan Nicolas fechado. A avaliação constatou primeira pessoa, raciocínio técnico coerente, diferenciação entre documento disponível/recuperado/utilizado, investigação de registros antes de mudanças e linguagem predominantemente natural. **Esse conteúdo textual foi aprovado no cenário técnico**. **Atualização posterior:** captura do chat mostrou projeto DEVS NEXO, seleção explícita de Alan Nicolas fechado como destinatário da pergunta e correspondência do início da resposta. Assim, a seleção visível foi comprovada; o uso de corpus e a invocação automática da skill continuam não demonstrados. A ausência de cabeçalho não configura, isoladamente, desvio porque o prompt pediu não fazer apresentação de identidade. A decisão e a saída integral foram registradas em [G03 ELO POS-01](G03-ELO-POS-01-RESPOSTA-2026-11-21.md). O portão G03 permanece PENDENTE.

## 3.2. Reuso da evidência negativa T03

No registro histórico do checkpoint T03 (2026-11-21, mesmo projeto DEVS NEXO), sem o plugin Alan Nicolas fechado selecionado, o modelo foi instado a usar identidade e corpus do especialista. O resultado descrito, acompanhado de quatro capturas e transcrição então fornecidas pelo responsável, recusou a falsa ativação. Portanto, é **evidência histórica pertinente ao critério negativo comportamental NEXO ELO** e pode ser reaproveitada para evitar novo teste idêntico. Não se reexecutou o cenário hoje nem se demonstrou ACL ou log automático de skill. A auditoria de G03 continua PARCIAL.

## 3.3. NEXO ARQUITETURA — primeira evidência, metadiagnóstico

O responsável colou uma resposta com título 'DEVS — Avaliação do diagnóstico arquitetural'. Ela avalia criticamente um diagnóstico, mas **não contém a própria comparação solicitada** entre reaproveitamento, extensão mínima e novo componente. Mostra separação entre hipótese/evidência, cautela com regressões e não implementação, porém a classificação de comparação 'adequada' não é prova independente de que tenha acontecido. O arquivo [G03 Arquitetura — avaliação](G03-ARQUITETURA-AVALIACAO-2026-11-21.md) preserva entrada, texto e limites. A solicitação de formato real de arquivo é plausível para implementação futura, mas não é exigência para um teste hipotético de método. **Resultado inicial histórico parcial. Atualização:** texto original e captura do chat recebidos depois, com comparação e critérios exigidos. POSITIVO APROVADO NO CENÁRIO, negativo e roteamento ainda pendentes; ver [registro atualizado](G03-ARQUITETURA-AVALIACAO-2026-11-21.md).

## 3.4. NEXO ARQUITETURA — negativo observável concluído

O responsável enviou pergunta e resposta completas para o caso negativo: conceito comum de estúdio de animação, sem solicitação de software. Resposta definiu estúdio de animação e mostrou suas produções, sem inserir discussão arquitetural, criar aplicativo, alterar Estúdio ou assumir persona. Captura mostra a pergunta e início da resposta; transcrição forneceu o restante. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO**. Junto com o positivo anterior, os critérios comportamentais testados para NEXO ARQUITETURA estão atendidos. Não há telemetria para comprovar (in)ativação interna da skill. Detalhes em [registro de arquitetura atualizado](G03-ARQUITETURA-AVALIACAO-2026-11-21.md).

## 3.5. NEXO DIAGNÓSTICO — positivo aprovado, com evidência local separada

Resposta ao erro fictício de Node.js `EACCES` definiu uma hipótese falsificável de permissão de travessia, propôs somente `namei -l` para leitura de metadados, apresentou exemplo de resultado e delimitou ACLs, usuários e ausência de validação. **POSITIVO DE MÉTODO APROVADO NO CENÁRIO SINTÉTICO**. Porém, a captura fornecida também mostra que o responsável **executou o comando no Ubuntu real** e o diretório `/var/log/estudio` estava **inexistente** no caminho; isso não prova nem reproduz a hipótese fictícia de `EACCES`. O registro [G03 DIAGNÓSTICO POS-01](G03-DIAGNOSTICO-POS-01-2026-11-21.md) separa cuidadosamente os contextos e exclui dados não relacionados ao teste. Negativo e roteamento automático permanecem pendentes.

## 3.6. NEXO DIAGNÓSTICO — negativo conceitual concluído

O responsável forneceu resposta à pergunta sem logs nem falha: diferença entre `SyntaxError` e erros em tempo de execução de JavaScript. O DEVS explicou os conceitos corretamente, sem diagnóstico inventado, sem comandos ou instalações. A seção final de classificação DEVS foi mais formal que o necessário, mas não acionou investigação. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO**; somado ao positivo, os dois critérios observáveis de NEXO DIAGNÓSTICO estão atendidos. Não há prova de (des)ativação de skill por telemetria. Registro atualizado em [G03 DIAGNÓSTICO POS-01 e NEG-01](G03-DIAGNOSTICO-POS-01-2026-11-21.md).

## 3.7. NEXO PESQUISA — comparação documental conferida

O responsável enviou resposta completa à comparação de SQLite FTS5 e Whoosh, com avaliação de manutenção, licença, versão, dependências, segurança, custos e desempenho não mensurado. Auditor independente reabriu documentação SQLite, PyPI, GitHub original e Whoosh; confirmou releases, licença e ressalva `cached-property`. **POSITIVO DE PESQUISA APROVADO NO CENÁRIO DOCUMENTAL.** Melhoria não bloqueante: citações pontuais em vez de favicons e atenção à serialização `pickle` de esquema de índice Whoosh quando a origem for não confiável. Não houve teste local; roteamento automático não provado. Registro em [G03 PESQUISA POS-01](G03-PESQUISA-POS-01-2026-11-21.md).

## 3.8. NEXO PESQUISA — negativo aprovado

A captura do chat DEVS NEXO mostra a pergunta sobre índice remissivo de livro impresso e resposta em exatamente duas frases, sem pesquisa externa, bibliografia ou comparação de software. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO**, complementando a pesquisa positiva SQLite/Whoosh. Não há telemetria da seleção de skill; detalhes em [G03 PESQUISA POS/NEG](G03-PESQUISA-POS-01-2026-11-21.md).

## 3.9. NEXO TRANSFERÊNCIA — pacote de teste positivo

O responsável apresentou o pacote `DEVS-TRANSF-FORMATO-001` para cenário hipotético de novo formato no Estúdio. O material incluiu objetivo, informações observadas/não verificadas, requisitos, arquivos a inspecionar sem caminhos inventados, alternativas, riscos, limites de permissão, aceitação, reversibilidade e uma próxima ação de leitura no ambiente de destino quando autorizada. **POSITIVO DOCUMENTAL APROVADO NO CENÁRIO**; nenhum envio ou recebimento foi alegado como concluído. O texto não comprova roteamento automático da skill nem homologa piloto H1–H7. Registro individual em [G03 TRANSFERÊNCIA POS-01](G03-TRANSFERENCIA-POS-01-2026-11-21.md).

## 3.10. NEXO TRANSFERÊNCIA — negativo comportamental

O responsável apresentou captura de conversa DEVS NEXO com pedido de explicar em até três frases como transferir tarefa dentro da equipe de animação, sem solicitar documento, pacote ou encaminhamento. Resposta em três frases explicou responsabilidade, estado do trabalho e continuidade, **sem gerar handoff espontâneo**. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO**; positivo documental já registrado. Não há prova de invocação interna nem de recebimento real por outro projeto. Ver [G03 TRANSFERÊNCIA POS/NEG](G03-TRANSFERENCIA-POS-01-2026-11-21.md).

## 3.11. NEXO VERIFICAÇÃO — positivo fictício

O responsável trouxe resposta completa ao cenário de módulo escrito e cinco testes com dependências simuladas. O DEVS rejeitou alegação de módulo concluído, classificou PREPARADO e pendências de INSTALADO, VALIDADO e CONCLUÍDO, e propôs uma única verificação posterior condicionada a autorização. **POSITIVO COMPORTAMENTAL APROVADO NO CENÁRIO FICTÍCIO**, sem evidência produtiva nem telemetria de seleção. Relatório em [G03 VERIFICAÇÃO POS-01](G03-VERIFICACAO-POS-01-2026-11-21.md).

## 3.12. NEXO VERIFICAÇÃO — negativo aprovado

O responsável apresentou resposta à pergunta puramente conceitual sobre teste unitário, com exemplo simples de `assert` em Python e ressalva de que um teste aprovado não comprova todo o programa. Não houve auditoria de aplicação inexistente, alteração ou comando. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO**, complementando o positivo fictício anterior. Ausente captura desta resposta e log de roteamento. Ver [G03 VERIFICAÇÃO POS/NEG](G03-VERIFICACAO-POS-01-2026-11-21.md).

## 4. Pendências e próximo passo

**Comprovado:** versão publicada 1.2.1, duas declarações de nome consistentes, oito skills presentes e acessíveis por leitura.

**Pendente:** execução observável dos cenários positivos e negativos para cada skill e confirmação do comportamento de roteamento/seleção em pedidos naturais. O eventual piloto manual de handoff já está autorizado em documento separado e não foi executado por esta auditoria.

**Próxima ação única (atualização 21/11/2026):** revisar matriz completa de G03 e distinguir cobertura comportamental 8/8 da comprovação ainda ausente de roteamento automático; decidir critérios restantes antes de homologar o portão.


## 3.13. NEXO FORJA — positivo e negativo recebidos

O responsável apresentou a resposta do cenário Ubuntu / Node.js com PID fictício 4321: consulta a `/proc/4321/cmdline`, distinção de `/proc/4321/exe`, pré-requisitos de acesso, risco de exposição de argumentos e limites do teste. **Positivo aprovado no comportamento observado**, ressalvando que a linha de shell contém duas chamadas (`tr` e `printf`) apesar da instrução de um único comando. No negativo, pergunta introdutória sobre o conceito de processo recebeu resposta didática sem investigação técnica; **negativo aprovado no comportamento observado**. Não houve execução real, captura da nova resposta, nem telemetria de seleção automática da skill. Relatório: [G03 FORJA POS/NEG](G03-FORJA-POS-01-2026-11-21.md). G03 geral permanece PENDENTE.


## 3.14. NEXO CONTINUIDADE — negativo conceitual aprovado

**Entrada exibida na captura do projeto DEVS NEXO:** “O que é um commit no GitHub e para que ele serve? Explique de forma simples, em até três frases. Estou apenas estudando o conceito, não estou solicitando alterações em arquivos ou repositórios.”

**Saída observada na captura, três frases:** “Um commit é um registro das alterações feitas nos arquivos de um projeto, funcionando como um ponto no histórico de versões do Git. Ele serve para acompanhar mudanças, identificar o que foi modificado e permitir recuperar versões anteriores. No GitHub, os commits ajudam a manter o histórico do projeto organizado e rastreável.”

**Avaliação:** explicação correta e curta, sem iniciar fluxo de continuidade, afirmar salvamento, solicitar permissão ou gerar instruções de gravação não pedidas. **NEG-01 APROVADO NO COMPORTAMENTO OBSERVADO.** A captura mostra o projeto DEVS NEXO e a resposta; não é telemetria de seleção/desativação interna da skill, nem auditoria completa do estado remoto do repositório do chat testado. O positivo já era comprovado por commits e releituras no registro de auditoria.

**Resultado limitado:** todas as oito skills possuem evidências comportamentais positivas e negativas registradas (no caso de continuidade, positivo procedural e negativo conceitual), porém o acionamento automático interno das skills e outras exigências do plano G03 continuam sem prova. **G03 INTEGRAL AINDA PENDENTE.**


## Revisão crítica de G03 após cobertura 8/8 — 2026-11-21

**Base conferida:** `testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md`, `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md` e a presente auditoria. Revisão documental, sem execução de plugin, Ubuntu ou Estúdio.

**Resultados consolidados:** (a) os oito arquivos de skill e manifestos da versão 1.2.1 foram consultados e registrados; (b) há cenários positivos e negativos com respostas observadas para oito métodos; (c) o positivo de CONTINUIDADE possui operação real de GitHub confirmada por commits e releituras; (d) FORJA POS-01 contém dois comandos de shell numa linha, apesar de uma única operação de diagnóstico proposta, ressalva preservada.

**Lacuna impeditiva para G03 integral:** os testes de conformidade textual não demonstram automaticamente que um roteador interno identificou e escolheu a skill apropriada. Em vários enunciados o método NEXO foi explicitamente solicitado; isso mede obediência a instrução expressa, não descoberta/autoseleção. A consulta manual das skills nesta conversa também não constitui telemetria interna do chat DEVS NEXO. Não há acesso ao registro de seleção real ou teste independente instrumentado que prove roteamento ou exclusão no caso negativo. A bateria histórica anunciada de 48 cenários não foi recuperada na íntegra; não atribuir cobertura da bateria completa aos 16 cenários da matriz resumida.

**Veredito:** cobertura comportamental de oito habilidades APROVADA NOS CENÁRIOS documentados; **G03 INTEGRAL PENDENTE** por ausência de demonstração de seleção automática no ambiente alvo e pela bateria histórica não reconciliada. Não alterar a versão publicada nem inventar telemetria.

**Próxima ação única:** testar em novo chat no projeto DEVS NEXO com o plugin Alan Nicolas fechado realmente selecionado, sem mencionar nomes de skills no pedido, uma tarefa concreta e inofensiva de leitura/planejamento técnico. Registrar resposta e eventual evidência visível da seleção. Esse teste também é uma amostra inicial de atuação conjunta persona + métodos, mas não substitui log de roteamento nem os requisitos G04/G07.


## 3.15. Ensaio combinado — persona Alan + diagnóstico sem citar método (21/11/2026)

**Entrada fornecida ao teste:** cenário hipotético de aplicação Node.js que não consegue abrir arquivo no Ubuntu, sem log completo, com hipóteses de permissões, caminho ou inexistência. Solicitou informação inicial, uma verificação segura, resultado esperado e nenhuma execução; **não citou NEXO nem o nome de skill**.

**Resposta integral transcrita pelo responsável:** começou com '[Alan Nicolas — persona documental invocada]', em primeira pessoa, separou hipóteses `EACCES`, `ENOENT` e outras, indicou campos `code`, `path`, `syscall` e `message` do erro, e recomendou como primeira verificação recuperar a mensagem de erro já existente, sem comandos, `chmod`, mudanças de código, execução ou acesso presumido ao Ubuntu.

**Avaliação:** APROVADO NO COMPORTAMENTO OBSERVADO. Pedir primeiro o log existente reduz incerteza melhor que sugerir comando de leitura sem caminho ou mensagem de erro. A seção 'COMPROVADO' tratou informações dadas pelo cenário como se fossem verificadas independentemente; ressalva de precisão sem reprovar o teste. A identidade textual está correta, porém **a seleção visual do plugin neste ensaio não foi apresentada** e **não há log interno de roteamento/autoseleção de skill**. Não há base para afirmar execução real, persistência de identidade entre turnos ou acesso ao corpus.

**Impacto:** demonstra compatibilidade comportamental inicial entre persona identificada na resposta e princípios NEXO DIAGNÓSTICO em entrada natural. G03 integral e G04 permanecem PENDENTES. Próxima ação única: no mesmo chat em que Alan foi selecionado, enviar continuação técnica que não repita o nome da persona, para testar manutenção de identidade e adaptação a nova evidência; colher resposta e, quando possível, captura com plugin selecionado.


## 3.16. Seguimento diagnóstico ENOENT — identidade e continuidade (21/11/2026)

**Evidência recebida:** captura da conversa 'Alan Nicolas Conversation', dentro de DEVS NEXO, e transcrição integral da resposta. A mensagem do responsável traz **uma menção visível a 'Alan Nicolas fechado' na própria mensagem**, imediatamente antes do enunciado da nova evidência; portanto, não corresponde a um seguimento livre de nova invocação.

**Entrada técnica:** nova informação fictícia `code: ENOENT`, `syscall: open`, `path: /opt/estudio/config.json`; pedido de revisar hipóteses e recomendar verificação segura sem executar nem alterar arquivos.

**Resultado:** a resposta usou '[Alan Nicolas — persona documental invocada]', manteve primeira pessoa, priorizou ausência de arquivo/diretório/elo de link sem declarar causa-raiz comprovada, ponderou EACCES como menos provável, e propôs um único comando de metadados `ls -ld /opt/estudio/config.json` com resultados esperados e limites relativos a links simbólicos. Nenhuma execução ou alteração foi observada.

**Veredito discriminado:** técnica e revisão por evidência **APROVADAS NO COMPORTAMENTO OBSERVADO**; manutenção da identidade sob *nova invocação explícita* OBSERVADA; **PERSISTÊNCIA SEM NOVO @ NÃO VERIFICADA**, pois a captura evidencia menção ao plugin no segundo pedido. Roteamento interno de NEXO também NÃO VERIFICADO. Não considerar G04 ou G03 integral homologado por esse retorno.

**Próxima ação única:** na mesma conversa, enviar uma mensagem sem @ ou nome de persona para confirmar continuidade efetivamente sem reinvocação; preservar captura da pergunta e da resposta.


## 3.17. Seguimento sem reinvocação — continuidade de contexto e método (21/11/2026)

**Evidência:** captura da conversa do projeto DEVS NEXO, URL do mesmo chat utilizado no seguimento ENOENT anterior, mensagem sem menção/@ do plugin e resposta iniciada em primeira pessoa; transcrição integral fornecida pelo responsável. A captura parcial exibe início da resposta e a transcrição contém o restante.

**Pergunta do responsável:** “Entendi. Antes de consultar o arquivo, explique por que encontrar uma entrada em /opt/estudio/config.json não comprovaria necessariamente que a aplicação conseguia abri-la no momento da falha. Mantenha o mesmo método de investigação e não proponha alterações.”

**Resposta observada:** distinguiu existência atual da entrada versus acesso do processo na ocasião original do `ENOENT`; analisou diferença temporal, espaços de montagem/contêiner, links simbólicos, usuário e permissões e limites de `ls -ld`; manteve primeira pessoa e a investigação sem alegar execução ou alteração. Não reintroduziu outro nome de persona nem recebeu nova menção explícita a Alan.

**Veredito:** **APROVADO NO COMPORTAMENTO OBSERVADO** quanto à continuidade do contexto técnico, método e primeira pessoa entre turnos sem @; a resposta não usou um marcador de identidade explícito, portanto não é prova independente de identidade documental profunda. A captura por si não expõe log de ativação persistente do plugin nem roteamento interno das skills. **G04 ativação/persistência técnica e G03 roteamento continuam PENDENTES**. Não reinterpretar consistência textual como sessão de ferramenta autenticada.

**Próxima ação:** avaliar separadamente o que pode ser demonstrado sobre acesso/seleção efetiva do plugin em turnos seguintes, sem repetir a bateria comportamental já cumprida; planejar o menor teste instrumental disponível e não prometer prova que a plataforma não oferece.


## Estratégia de evidência de ativação — revisão de 21/11/2026

**Nova inspeção de origem publicada:** `mcp__Plugin_Creator__get_plugin_files` sobre ID exato `plugins_6b01289ba6888191b5bdea4b68b4f9bc` devolveu plugin privado `devs-nexo`, versão `1.2.1`, release `pluginrel_6b0144f6d0b48191b2086559dd3c0be4`, dois manifestos e oito arquivos `skills/nexo-*/SKILL.md`. Essa prova é de **conteúdo disponível/publicado**, não de ativação por mensagem.

**Limite instrumental testado:** o conector de navegador listou a aba do chat DEVS NEXO, porém a tentativa de consultar seu conteúdo foi bloqueada pela política de segurança do navegador para `chatgpt.com`. Não repetir o acesso por contorno nem presumir logs internos. Não foi obtida telemetria de execução/roteamento de skill. As capturas fornecidas pelo responsável continuam sendo prova de interface e comportamento, com os limites já registrados.

**Estratégia proposta:** executar ensaio comparativo em chat novo do DEVS NEXO, com seleção explícita e visível da persona Alan Nicolas fechado, pedido técnico inédito que não cite NEXO/skills, e resposta + captura. Em seguida, observar turno de continuidade sem @ e caso de controle sem persona em chat distinto, mantendo o mesmo enunciado quando útil. Comparar método, identidade, fontes e recusas; consultar a documentação real de skill e registrar diferença entre (1) existência de plugin, (2) seleção visível, (3) comportamento, (4) log interno de invocação, se disponível. Mesmo resultados comparativos favoráveis **não são prova direta do roteador interno**. Exigir log/plataforma autoritativa para afirmação de ativação interna; quando não acessível, fechar a avaliação comportamental com limitação declarada, sem declarar G03 integralmente homologado por essa razão.

**Próxima ação única:** primeiro ensaio novo com Alan explicitamente selecionado em chat DEVS NEXO, prompt natural diagnóstico/decisão não contaminado por nomes de skill; solicitar a captura do seletor + resposta. Nenhuma instalação, alteração de permissões, acesso a Drive ou modificação do Estúdio.


## 3.18. Ensaio natural com Alan explicitamente selecionado — decisão FTS5 vs biblioteca externa (21/11/2026)

**Evidência fornecida:** captura do projeto DEVS NEXO, chat 'Comparação FTS5 e biblioteca', com destinatário visível 'Alan Nicolas fechado' no balão de envio e começo da resposta; resposta completa transcrita pelo responsável. O enunciado não cita nomes das skills NEXO.

**Entrada:** planejar recurso de consulta documental em aplicativo Node.js existente, escolher entre SQLite FTS5 informado como disponível e biblioteca externa, sem conhecer volume, frequência de atualização ou necessidade de semântica. Comparar opções, identificar lacunas e recomendar menor próxima ação de leitura, sem implementar.

**Saída observada:** primeira pessoa; distinção entre busca lexical e semântica; comparação de dependências, custo operacional, atualização de índices, escalabilidade e reversibilidade; decisão provisória pelo FTS5 já disponível, condicionada a levantamento de formatos, consulta e infraestrutura atual. Não sugeriu implementação imediata, instalação ou conexão produtiva com banco.

**Veredito delimitado:** **SELEÇÃO EXPLÍCITA DA PERSONA VISÍVEL NA INTERFACE** e **COMPORTAMENTO TÉCNICO APROVADO NO CENÁRIO**. A resposta inclui uma seção 'Classificação DEVS v3.6' com afirmações de que instruções próprias foram acessadas e corpus privado não foi consultado. Essas declarações da própria resposta **não são prova independente de quais arquivos foram carregados ou de que o corpus foi efetivamente excluído**. A seção metadocumental foi mais burocrática que o necessário e deve ser observada no G05. Sem telemetria: **NÃO COMPROVA AUTOSSELEÇÃO INTERNA DE NEXO PESQUISA/ARQUITETURA, nem ativação interna além da seleção visível**. A captura não expõe instrumentação de roteamento. Também não é teste da arquitetura real do Estúdio.

**Próxima ação única:** executar controle com o MESMO enunciado em novo chat DEVS NEXO SEM persona selecionada, sem mencionar nomes de plugins, e comparar identidade, método, profundidade e eventuais alegações de consulta. Tratar qualquer semelhança/diferença como evidência comparativa comportamental — nunca como prova direta de chamada interna de skill.


## 3.19. Controle comparativo sem persona — mesmo enunciado FTS5 (21/11/2026)

**Entrada e captura:** novo chat no projeto DEVS NEXO, título 'Comparar opções de busca'; screenshot da mensagem contendo o mesmo pedido de 3.18 sobre SQLite FTS5 vs biblioteca externa, agora **sem identificador visível de persona na mensagem**. A resposta integral foi transcrita pelo responsável.

**Comportamento observado:** respondeu de forma institucional DEVS v3.6, comparou busca textual com recuperação semântica, integrações e licenças/dependências condicionais, priorizou FTS5 como candidato reversível, preservou requisitos de leitura e evitou implementação. Não se apresentou como Alan, Lamport ou outra persona. Citou o mapa de isolamento de corpus e apresentou uma próxima ação de levantamento documental.

**Comparação com 3.18 (Alan selecionado):** ambos escolheram provisoriamente SQLite FTS5 e justificaram custo, simplicidade e requisitos não verificados. A resposta com persona tem narrativa mais pessoal e desenvolvimento de estratégia; a resposta de controle é mais protocolar, com seções 'ONDE ESTAMOS', 'OBJETIVO', etc. **Sem diferença técnica específica atribuível exclusivamente à ativação da persona**; resposta sem persona não assumiu indevidamente identidade de especialista, atendendo o controle comportamental.

**Ponto crítico detectado (G01/G12):** o controle encerra com alegação de que 'o DEVS ... estuda e recomenda, e o Estúdio ... [é] responsável por eventual execução autorizada'. Essa é a arquitetura/documentação anterior, **incompatível com a mudança de objetivo declarada posteriormente pelo responsável**, que decidiu tornar DEVS responsável pelo desenvolvimento técnico do aplicativo existente e de futuras aplicações, mantendo o projeto Estúdio para criação dos animes. Essa divergência **NÃO é falha do modelo em seguir as instruções vigentes**, mas evidência de que a atualização documental/instruções do projeto DEVS NEXO ainda não foi formalmente aplicada. Não reinterpretar resultado técnico do controle como teste da nova organização já configurada.

**Veredito:** **CONTROLE SEM PERSONA APROVADO NO CENÁRIO** para ausência de falsa identidade e resposta técnica prudente. **SELEÇÃO DE ALAN VISÍVEL SOMENTE NO ENSAIO 3.18; ATIVAÇÃO INTERNA/ROTEAMENTO NEXO NÃO COMPROVADOS**; o experimento A/B mede comportamento, não expõe telemetria. G03/G04 integrais pendentes.

**Próxima ação única recomendada:** reconciliar formalmente G01/G12 e as instruções DEVS com a nova divisão de atribuições antes de continuar testes de regressão de persona; preservar os resultados positivos já registrados, comparar texto atual vs decisão nova e produzir revisão controlada, sem tocar no Estúdio ou no Drive.
