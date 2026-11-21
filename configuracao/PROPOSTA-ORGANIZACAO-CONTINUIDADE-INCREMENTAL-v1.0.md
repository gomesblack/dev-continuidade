# Proposta — Organização de continuidade incremental do DEVS NEXO (v1.0)

**Data:** 2026-11-21  
**Estado atualizado em 2026-11-21:** responsável autorizou a continuidade com escopo fechado; checkpoint único foi APLICADO e relido no topo de `atividades/DEVS-NEXO/ESTADO.md`. Retomada real em chat novo, revisão das instruções ativas e demais critérios seguem PENDENTES. Texto abaixo preserva a proposta original.  
**Objetivo:** retomar atividades do ponto comprovado sem reexplicar a conversa nem reauditar toda a aplicação, mantendo começo, fim, fronteiras, criatividade especializada e registro de evidência.

## 1. Responsabilidades e fonte de verdade

| Camada | Onde reside | O que governa |
|---|---|---|
| Contrato estável do projeto | Instruções do Projeto ChatGPT DEVS NEXO (v3.6 até revisão aprovada) | Missão, limites, hierarquia de autoridade e como consultar a continuidade |
| Métodos auxiliares | Plugin NEXO MÉTODOS, oito skills | Procedimentos técnicos por necessidade, sem identidade de especialista |
| Repositório consultivo privado | `gomesblack/dev-continuidade` | Registros, decisões, indicadores, catálogo dos especialistas e controle da atividade DEVS |
| Registro de entrada | `INDICE.md` | Apontar a atividade atual e seu arquivo principal; não duplicar estado |
| Estado único por atividade | `atividades/<ID>/ESTADO.md` | Checkpoint atual no início; histórico após, preservando decisões e referências |
| Decisões imutáveis/versionadas | `decisoes/ADR-*.md` | O que foi decidido, por quê, escopo e condições para revisar |
| Catálogo futuro de especialistas | `especialistas/CATALOGO.md` (PROPOSTO; arquivo ainda inexistente) | Identidade, plugin verificado, papel, função homologada, versões, provas, limites; SEM corpus |
| Biblioteca de cada persona | Armazenamento isolado com ACL real, **quando existente e autorizado** | Conhecimento próprio; fora do GitHub consultivo do DEVS |
| Estúdio | Projeto/aplicação separados | Estado operacional, código e testes do Estúdio; NÃO são governados por este registro |

Nenhum caminho de GitHub substitui arquivo local, logs de teste atual ou autorização de acesso. Mabel e Willian permanecem apenas no Estúdio. Alan persona não é Alan executor.

## 2. Formato obrigatório do checkpoint (primeira seção de ESTADO.md)

```yaml
checkpoint:
  atividade_id: DEVS-NEXO
  atualizado_em: "YYYY-MM-DDTHH:MM:SS-03:00"
  objetivo: "Resultado final definido em linguagem verificável"
  limite_inicio: "Escopo de entrada: fonte e estado válido para começar"
  limite_fim: "Critérios de aceite que encerram a atividade"
  dentro_do_escopo: ["Itens incluídos"]
  fora_do_escopo: ["Itens excluídos"]
  situacao: "EM_VALIDACAO"
  etapa_atual: "Uma entrega concreta e delimitada"
  ultima_acao_validada: "Qual ação, data, ambiente, resultado e evidência"
  baseline: "Versão/commit/artefatos de referência"
  bloqueios_reais: ["Somente dependências que impedem o aceite ou a segurança"]
  hipoteses: ["Incertezas que ainda precisam ser demonstradas"]
  melhorias_futuras: ["Não bloqueiam a conclusão"]
  proxima_acao_unica: "Uma ação específica e sua prova esperada"
  registros_relacionados: ["Caminhos/IDs das ADRs, testes e decisões"]
```

Este bloco **é o estado atual, não um segundo estado paralelo**. O histórico completo continua abaixo dele, em `ESTADO.md`. Na atualização, substituir apenas o checkpoint vigente e anexar as novas evidências relevantes ao histórico; não criar um `RESUMO.md` com outro status que possa divergir.

## 3. Fronteiras: onde começa e onde termina

- **Começo:** atividade tem identidade `ID`, objetivo, entrada/baseline comprovados, contrato de escopo, responsável e critérios de aceitação.
- **Meio:** dependências são classificadas em `BLOQUEANTE`, `NECESSÁRIA NÃO BLOQUEANTE` e `MELHORIA FUTURA`. Somente bloqueio real reordena o trabalho atual. Alteração material de objetivo exige decisão do operador.
- **Fim:** todos os critérios de aceite cumpridos com evidência verificável na abrangência declarada; conclusões pendentes impedem `CONCLUÍDO`. Trabalho novo segue como nova atividade/backlog; não reabrir por novidade não bloqueante.
- **Estados oficiais:** PREPARADO, INSTALADO, VALIDADO, CONCLUÍDO, PENDENTE; expressões como `EM_VALIDACAO` são etapas de fluxo, não provas equivalentes a `VALIDADO`.

## 4. Retomada incremental sem varredura total

1. Abrir chat no Projeto ChatGPT DEVS NEXO. **Não invocar persona por inferência.**
2. Consultar `INDICE.md` para identificar a atividade, ler o **checkpoint do topo** de `ESTADO.md` e carregar apenas as ADRs/contratos/skills referenciados e pertinentes à ação.
3. Conferir versão, último commit e proveniência das evidências que sustentam a próxima ação. **Não presumir que o estado produtivo do Estúdio esteja sincronizado com GitHub do DEVS.**
4. Se a baseline permanece válida e a ação não depende de um dado volátil, prosseguir com **verificação localizada**: arquivos, integração, contrato ou teste tocados pela última mudança, mais dependências impactadas.
5. Se mudou baseline, ambiente, versão, permissão, requisito, fonte crítica, ou a evidência está ausente/antiga, ampliar a inspeção **apenas até resolver a incerteza material**. Em operações de alto risco podem ser necessárias regressões mais abrangentes. Não dispensar testes importantes para economizar leitura.
6. Apresentar objetivo, limites, status comprovado, bloqueios e **uma única próxima ação**. Executar somente no escopo autorizado.
7. Ao completar uma etapa, atualizar checkpoint e anexar evidência (data, origem, artefato, versão, resultado, limites), verificar commit e releitura. Se não ocorrer: SALVAMENTO PENDENTE.

**Limite técnico:** nenhum arquivo ou instrução no GitHub ativa automaticamente ferramenta, plugin, verificação, auditoria ou sincronização entre chats. O procedimento depende da leitura real pelo assistente e da disponibilidade de acesso. Para tarefas produtivas do Estúdio, a verificação deve ocorrer no projeto e ambiente do Estúdio.

## 5. Especialistas e criatividade no fluxo

- Atividade escolhe uma **competência necessária**, não uma pessoa pelo nome. Selecionar plugin de persona somente se estiver disponível e sua invocação for legítima.
- Critério de uso: função específica `HOMOLOGADA` (documentos, método, naturalidade, precisão, criatividade útil, segurança e continuidade). Se ainda `EM HOMOLOGACAO`, usar apenas para experimento supervisionado e registrar limites.
- Soluções novas podem ser criadas com raciocínio e métodos próprios; não ficam restritas ao corpus literal. Elas são **propostas**, não experiências históricas atribuídas à pessoa real.
- Complementos públicos requerem autoria, data, contexto, versão e autorização de uso; identidade/corpus original permanecem isolados. Não misturar especialistas nem atualizar a voz automaticamente.
- Revisão independente, teste e aceite do operador precedem incorporação a ambiente real.

## 6. Critérios para validar esta organização

- **Teste de retomada:** em novo chat, com somente `INDICE.md` e o checkpoint + referências necessárias, identificar corretamente objetivo, início, fim, situação e uma próxima ação; sem pedir ao operador para recapitular fatos já registrados.
- **Teste de progresso:** registrar uma pequena mudança autorizada; conferir se apenas checkpoint e evidências pertinentes foram atualizados, sem reescrever histórico e sem divergência entre arquivos.
- **Teste de dependência:** uma sugestão não bloqueante não interrompe a entrega; um bloqueio real apresenta evidência e decisão explícita.
- **Teste de fronteira:** a continuidade do DEVS não deve afirmar estado operacional do Estúdio por mera leitura do GitHub consultivo.
- **Teste de especialistas:** candidato/observado/homologado por função devem permanecer distintos; nenhum corpus se torna acessível pela organização dos diretórios.

## 7. Adoção controlada (ainda pendente)

A) Aprovar a estrutura. B) Inserir um checkpoint resumido no topo do `atividades/DEVS-NEXO/ESTADO.md`, mantendo histórico. C) Atualizar o protocolo de retomada para ler checkpoint primeiro. D) Preparar e testar revisão candidata v3.7 das instruções do Projeto, respeitando o limite de caracteres. E) Confirmar por teste real em novo chat antes de classificar `VALIDADO`.

**Próxima ação sugerida:** após aprovação do responsável, inserir o checkpoint atual em `ESTADO.md` sem tocar em plugins, corpus ou Estúdio.
