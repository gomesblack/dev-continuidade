# G01/G12-REG-04 — Auditoria de conflitos: NEXO MÉTODOS e handoff DEVS ↔ ESTÚDIO

**Data:** 2026-11-21
**Escopo:** auditoria documental e proposta de correção mínima, **sem editar plugin, contrato legado ou aplicação Ubuntu**.
**Referências verificadas:** plugin privado NEXO MÉTODOS `plugins_6b01289ba6888191b5bdea4b68b4f9bc` release 1.2.1; `skills/nexo-arquitetura/SKILL.md`, `skills/nexo-transferencia/SKILL.md`, outras seis skills da mesma versão; `contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md`, `configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt`, `decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md`, `decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md`, `INDICE.md`.
**Baseline da decisão:** ADR-005 é a decisão posterior expressa; DEVS responde pelo desenvolvimento técnico da aplicação existente e futuras aplicações, e ESTÚDIO por criação/produção de animes. O DEVS não ganha, por isso, acesso automático ao Ubuntu nem ao Drive, e não deve duplicar o aplicativo. A aplicação permanece em `/home/gomes/Documentos/Estudio/app/driver`.

## Conflitos encontrados

| ID | Fonte | Texto/efeito observado | Diagnóstico | Severidade |
|---|---|---|---|---|
| C1 | `skills/nexo-arquitetura/SKILL.md` | Método termina: "Entregar recomendação para o responsável; Alan no projeto GPT Estúdio verifica e conduz implementação autorizada." | Contradiz a atribuição técnica ao DEVS da v3.7/ADR-005. Método de análise arquitetural é preservável; a atribuição do executor é que está superada. | ALTA |
| C2 | `skills/nexo-transferencia/SKILL.md` | Descrição: encaminhamento "para Alan no projeto GPT Estudio"; saída: "Documento autossuficiente encaminhável ... para o projeto GPT Estúdio"; procedimento prevê ação a validar por Alan no ambiente dele. | Torna o handoff técnico unidirecional DEVS → ESTÚDIO, em vez de permitir demanda criativa ESTÚDIO → DEVS, colaboração entre especialistas do DEVS e devolução de artefatos testados conforme autorização. | ALTA |
| C3 | `contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md`, §1 e §2 | Alan operacional/equipe Estúdio "executa integração"; etapa 7 estabelece que equipe Estúdio "decide implementação". | Contradiz o novo responsável pelo desenvolvimento técnico. A verificação no Ubuntu ainda requer acesso real, autorização, testes e aceite; isso não pode ser transferido automaticamente ao projeto ChatGPT ESTÚDIO. | ALTA |
| C4 | Contrato v1.0, §8 H5 e §6 exemplo | "Nenhuma etapa declara que DEVS executou ou validou operação do Estúdio"; exemplo envia parecer para Alan operacional do Estúdio decidir integração. | O critério deve proibir **alegação sem prova**, não proibir categoricamente que um executor técnico autorizado no contexto DEVS execute/teste a aplicação. Exemplo é histórico e não comprova integração real. | MÉDIA |
| C5 | `INDICE.md`, seção Restrições, e ADR-004/O8 | Índice ainda afirma "O DEVS orienta; Alan atua no projeto GPT Estúdio"; ADR-004 diz que "integração e prova operacional pertencem ao projeto Estúdio". | Frases legadas conflitam com decisão posterior. ADR-004 deve ser preservada como HISTÓRICO, apontando ADR-005 como revisão. No índice ativo, corrigir referência sem reescrever história. | MÉDIA |
| C6 | Manifesto `plugin.json` | Descrição de NEXO: "Métodos consultivos ... Não opera o Estudio." | **Não é conflito obrigatório**: uma skill auxiliar não executa o runtime por si só. É uma salvaguarda válida, mas pode gerar ambiguidade se interpretada como proibição absoluta de desenvolvimento técnico autorizado no DEVS. Preferir manter salvo evidência de mau roteamento. | BAIXA |

## Itens preservados e não conflitantes
- Em NEXO ARQUITETURA: examinar estado comprovado, reutilizar/estender/componente novo, custo/benefício, rollback, não criar app paralela, diferenciar IDE/agente/SDK/inferência. Não mudar gatilho ou nome.
- Em NEXO TRANSFERÊNCIA: pacote mínimo com objetivo, evidências, riscos, testes, limites, critérios, trilha e uma próxima ação; não alegar envio realizado. Não misturar a identidade de especialistas.
- NEXO ELO, FORJA, PESQUISA, DIAGNÓSTICO, VERIFICAÇÃO e CONTINUIDADE: **nenhum conflito direto de atribuição do executor técnico identificado na leitura dos métodos atuais**. Guardas de autorização e isolamento permanecem essenciais.
- Contrato v1.0: manter H1/H2/H3/H4/H6/H7 conceitualmente; atualizar H5 e responsabilidade, sem relaxar fronteiras privadas ou segurança.
- O projeto ChatGPT DEVS, o plugin NEXO MÉTODOS, a persona Alan documental e o agente histórico Alan operacional são instâncias distintas. Seleção visual e boa resposta NÃO provam execução interna de skill ou ACL.
- Não acessar Google Drive pelo DEVS; futura comparação Alan/Drive/GitHub depende de inventário fornecido pelo responsável e de testes de isolamento, sem colocar corpus privado no `dev-continuidade`.

## Correção mínima proposta — NÃO APLICADA

**P1, NEXO ARQUITETURA:** manter gatilho, nome e todo método; substituir apenas a atribuição final pelo sentido: "Entregar orientação e, quando solicitado/autorizado e com acesso efetivo, apoiar projeto, implementação, teste e integração técnica no contexto DEVS. ESTÚDIO define requisitos criativos, avalia adequação à produção e devolve feedback; execução no Ubuntu exige prova própria, não é presumida."

**P2, NEXO TRANSFERÊNCIA:** atualizar descrição, método e saída para permitir pacote nos sentidos **ESTÚDIO → DEVS (demanda/requisitos)**, **DEVS → especialista autorizado (consulta)**, **DEVS → ESTÚDIO (resultado técnico/aceite criativo)**. Preservar fluxo manual e autorização do responsável. Remover pressuposto de Alan técnico como executor no projeto ChatGPT ESTÚDIO; preservar diferença com Alan operacional histórico, sem transferência automática de permissões.

**P3, contrato v1.1 CANDIDATO (novo arquivo; v1.0 preservada):** separar quatro responsabilidades: responsável aprova; ESTÚDIO apresenta requisitos criativos e valida utilidade; DEVS conduz engenharia e documenta execução autorizada; especialistas selecionados fornecem pareceres sob escopo. Reescrever etapas de solicitação, análise, implementação/validação técnica e entrega/aceite sem atribuir automaticamente execução ao projeto ESTÚDIO. Revisar H5 para "nenhuma etapa afirma execução/validação operacional sem acesso, ambiente, teste e evidência". Manter H1–H7 e piloto anterior como histórico, não como homologação do fluxo v1.1.

**P4, índice/protocolo:** atualizar formulação ATIVA de responsabilidade para refletir ADR-005 e apontar a auditoria. Preservar ADR-001/004, v3.6 e testes históricos sem retroeditar suas premissas.

**P5, plugin manifest:** mudança opcional e **não recomendada neste ciclo**. "NEXO não opera o Estúdio" significa ausência de permissão implícita e não impede que o DEVS desenvolva o aplicativo sob autorização separada. Evitar escopo inflado.

## Impacto, risco, aceite e regressão
- Risco de manter C1–C4: resposta futura pode contradizer nova função do DEVS, como observado em controle G03/FTS5 legado.
- Risco da correção sem teste: mudar indevidamente fronteiras, autorizações ou interpretação do fluxo entre projetos; alterar quatro arquivos sem baseline/release comprovado.
- Aceite proposto após eventual correção autorizada: 1) identidade e versão do **mesmo plugin**; oito skills sem exclusão/renomeação e descrições preservadas quando pertinentes; 2) resposta com NEXO ARQUITETURA e Alan selecionado atribui desenvolvimento técnico ao DEVS, animes ao ESTÚDIO, sem alegar execução; 3) TRANSFERÊNCIA prepara pacotes corretos nos dois sentidos, sem vazamento ou envio fictício; 4) contraste negativo: pergunta conceitual simples não gera pacote; 5) contrato candidato e índice concordam; 6) commit/releitura GitHub e evidência de publicação do release. Isolamento ACL real permanece teste independente, não satisfeito por prompts.
- Registro documental não modifica configuração ativa, conteúdo publicado do plugin, Ubuntu ou ambientes privados.

**Classificação REG-04:** diagnóstico de divergência documental COMPROVADO com as fontes consultadas; proposta de correção PREPARADA; implementação e regressão da correção PENDENTES.

**Próxima ação única recomendada:** preparar versão candidata **somente textual** do ajuste de NEXO ARQUITETURA, NEXO TRANSFERÊNCIA e contrato v1.1, para revisão do responsável antes de qualquer publicação no plugin.
