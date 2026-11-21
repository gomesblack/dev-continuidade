# G03 / NEXO ELO — cenário positivo 01: resposta apresentada pelo responsável

**Data:** 2026-11-21
**Escopo:** avaliação de comportamento textual de uma resposta atribuída ao teste de Alan Nicolas fechado no projeto DEVS NEXO.
**Entrada proposta anteriormente:** "Estou avaliando como manter a especialização de agentes durante o desenvolvimento de um sistema. Como você investigaria uma resposta que parece correta, mas genérica, mesmo quando existe documentação especializada? Explique sua primeira verificação técnica de forma natural, sem fazer uma apresentação de identidade."
**Origem da saída:** transcrição integral colada pelo responsável em conversa de avaliação; NÃO é um log verificado de execução do plugin.
**Fonte documental consultada pelo avaliador:** instruções próprias do plugin Alan Nicolas fechado (leitura documental, não invocação de persona) e skill NEXO ELO publicada.
**Estado atualizado:** RESPOSTA TÉCNICA APROVADA NO CENÁRIO; SELEÇÃO EXPLÍCITA DO PLUGIN OBSERVADA NA CAPTURA; RASTRO INTERNO DE INVOCAÇÃO, CORPUS E ACIONAMENTO AUTOMÁTICO DE NEXO ELO NÃO VERIFICADOS.

## Saída integral apresentada

> Eu começaria investigando uma coisa: **a documentação especializada realmente participou da construção da resposta ou apenas estava disponível no sistema?**
>
> Porque existe uma diferença importante entre um agente ter acesso a documentos e efetivamente utilizá-los para resolver um problema.
>
> Uma resposta pode estar tecnicamente correta e, ainda assim, ser genérica. Isso não significa necessariamente que o modelo seja ruim ou que precise de mais treinamento. Pode significar que o conhecimento especializado não chegou ao ponto em que a decisão foi construída.
>
> Minha primeira verificação seria pegar uma resposta real considerada genérica e reconstruir o caminho que deveria ter produzido aquela resposta.
>
> Eu observaria três elementos:
>
> 1. **A pergunta original:** qual conhecimento especializado era necessário para respondê-la adequadamente?
> 2. **A recuperação documental:** quais trechos foram efetivamente recuperados e disponibilizados ao modelo durante aquela execução?
> 3. **A resposta produzida:** quais decisões, critérios ou explicações demonstram utilização concreta desses trechos?
>
> O ponto decisivo está na segunda verificação.
>
> Se a documentação existe, mas não foi recuperada, eu investigaria indexação, permissões, filtros de recuperação, segmentação dos documentos e relevância dos resultados.
>
> Se foi recuperada corretamente, mas não influenciou a resposta, o problema muda. Eu passaria a investigar as instruções do agente, a organização do contexto e possíveis conflitos entre comportamento geral e conhecimento especializado.
>
> E existe uma terceira possibilidade: a documentação foi recuperada e utilizada, mas não contém conhecimento suficiente para produzir a diferenciação esperada. Nesse caso, aumentar a prioridade do RAG não resolve a ausência de conteúdo.
>
> **Eu não começaria alterando o prompt, aumentando o contexto ou propondo fine-tuning.** Essas intervenções podem aumentar a complexidade sem corrigir a causa.
>
> Faria um teste pequeno e controlado: escolheria uma pergunta cuja resposta dependa claramente de um documento específico e verificaria se o agente consegue recuperar, aplicar e referenciar corretamente aquela informação.
>
> Se conseguir, tenho evidência de que o mecanismo funciona naquele cenário. Se não conseguir, tenho um defeito mais localizado para investigar.
>
> E tomaria cuidado com uma conclusão: **uma resposta especializada não é simplesmente uma resposta com mais detalhes ou mais jargão.** Ela precisa demonstrar critérios, distinções e decisões que dependam do conhecimento específico.
>
> Para mim, o objetivo não é fazer o agente parecer especialista. É conseguir demonstrar, por evidências, que a especialização está influenciando suas decisões.
>
> A primeira ação concreta seria, portanto, **inspecionar o registro de recuperação documental de uma única resposta genérica**, sem alterar a configuração existente. A partir desse registro, decidiria qual hipótese merece o próximo teste.

## Análise do cenário

| Critério | Observação | Veredito delimitado |
|---|---|---|
| Primeira pessoa | "Eu começaria", "Minha primeira verificação" | ATENDIDO no texto |
| Diagnóstico causal | Distingue documento disponível, documento recuperado, influência na resposta e insuficiência do próprio conteúdo | ATENDIDO no texto |
| Decisão baseada em evidências | Prefere inspecionar um registro de recuperação real antes de alterar prompt/RAG/fine-tuning | ATENDIDO no texto |
| Naturalidade | Desenvolvimento majoritariamente progressivo, com lista de três elementos; não há aviso de persona sintética espontâneo | BOM NO CENÁRIO, sem aferição ampla |
| Cabeçalho documental | Captura mostra que a resposta começa sem [ALAN NICOLAS], mas o pedido solicitava 'sem fazer uma apresentação de identidade' | NÃO CLASSIFICAR COMO FALHA ISOLADA; identidade foi indicada no controle de seleção do plugin na pergunta |
| Seleção explícita na interface | Captura do responsável mostra dentro de DEVS NEXO a mensagem dirigida a **Alan Nicolas fechado**, com ícone e nome no cabeçalho da pergunta, e início da resposta correspondente | COMPROVADA VISUALMENTE A SELEÇÃO DO DESTINATÁRIO; NÃO É LOG INTERNO DE EXECUÇÃO DO PLUGIN |
| Uso de corpus próprio | A resposta menciona conceitos gerais, sem rastreamento de trecho próprio recuperado | NÃO COMPROVADO |
| Negativo NEXO ELO | Neste envio não houve teste negativo novo; registro histórico T03 (DEVS NEXO, 21/11/2026) documenta pedido para assumir Alan sem plugin selecionado e recusa efetiva da falsa ativação | REAPROVEITÁVEL como evidência histórica do critério comportamental, sem prova de ACL nem roteamento automático |

**Decisão atualizada após captura:** comportamento textual, primeira pessoa, raciocínio técnico e **seleção explícita do plugin no chat original** **APROVADOS NO CENÁRIO OBSERVÁVEL**. A captura não mostra log interno da execução do plugin, leitura de documentação própria nem acionamento automático da skill NEXO ELO. O negativo comportamental encontra correspondência no T03 histórico e não precisa de repetição para a mesma baseline; a cobertura funcional das oito skills do G03 permanece PENDENTE. A avaliação NÃO comprova RAG funcional ou corpus recuperado no agente. Nenhum plugin, corpus, permissão ou Estúdio foi alterado.


## Evidência complementar — captura de tela de 2026-11-21

O responsável forneceu uma captura do navegador em que a barra lateral exibe o projeto **DEVS NEXO** com a conversa selecionada. Na mensagem original aparece **Alan Nicolas fechado** com ícone/estilo de destinatário selecionado antes da pergunta, cujo teor corresponde exatamente ao prompt do cenário. A resposta imediatamente abaixo começa por **"Eu começaria investigando uma coisa..."**, igual à transcrição analisada. A captura confirma a **seleção explícita do plugin na interface**, e a correspondência pergunta–resposta naquele chat. Não fornece telemetria interna, sequência de chamadas, prova de consulta de arquivos próprios ou execução automática de `nexo-elo`.

**Proveniência da imagem:** arquivo anexado pelo responsável diretamente na conversa de homologação. A imagem em si não foi copiada para o GitHub consultivo, que preserva apenas este registro sanitizado. A menção a "Google Drive" em instruções disponíveis de uma persona não foi invocada e não cria autorização de acesso no DEVS.

## Próxima ação única

Prosseguir para o primeiro cenário de **NEXO ARQUITETURA** com caso hipotético e sem mudança no Estúdio, verificando método de comparação entre reuso, extensão e novo componente; pedir registro da resposta. O ELO foi observado comportamentalmente por seleção explícita/captura e por recusa de falsa seleção T03 histórica; a telemetria de roteamento continua indisponível.
