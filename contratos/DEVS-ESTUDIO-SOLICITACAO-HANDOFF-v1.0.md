# Contrato de solicitação e entrega — DEVS ↔ Estúdio (v1.0)

**Data:** 2026-11-21  
**Estado:** PREPARADO e versionado; PILOTO MANUAL AUTORIZADO pelo responsável em 2026-11-21; fluxo operacional ainda NÃO EXECUTADO nem VALIDADO.  
**Autoridade:** decisão do responsável registrada na ADR-004.  
**Fronteira:** o DEVS trabalha como **projeto ChatGPT de engenharia independente**; o Estúdio é uma aplicação/projeto externo. Este contrato não implanta API, MCP, COR-MAIL, repositório de especialista ou automação.

## 1. Atores e responsabilidade

| Papel | Responsabilidade | Proibição |
|---|---|---|
| Responsável | Define prioridade/escopo; autoriza compartilhamento, alterações e aceite | Não é obrigado a transferir todo o contexto/corpus |
| Frank, porta-voz do Estúdio | Formula a necessidade, critérios e restrições para encaminhamento autorizado | Não concede permissões do Estúdio ao DEVS |
| DEVS (projeto) | Planeja, diagnostica, prepara, testa artefatos autorizados, registra sua própria continuidade | Não se apresenta como persona, não altera runtime do Estúdio |
| Persona selecionada no DEVS (ex.: Alan Nicolas fechado) | Usa identidade/método próprios para executar a análise consultiva; deve indicar proveniência | Não herda conta, chaves ou corpus de outro especialista |
| Persona consultada no DEVS (ex.: Lamport Clone — TLA) | Recebe somente chamado aprovado e devolve parecer, limitações e artefato liberável | Não lê área privada do solicitante |
| Alan operacional / equipe do Estúdio | Avalia compatibilidade e executa integração no Estúdio após autorização | Não assume que artefato DEVS já esteja integrado/validado produtivamente |

**Nota:** nenhuma pessoa/plugin é automaticamente homologada porque consta nesta tabela. O operador encaminha manualmente. Usar um especialista por chat reduz mistura intencional, mas não estabelece ACL ou segregação técnica da memória do Projeto ChatGPT.

## 2. Ciclo MANUAL (fase 1)

1. **Solicitação**: Frank → responsável → chat DEVS, com problema, necessidade, contexto MÍNIMO permitido, objetivo e aceite. Se não houver autorização para compartilhar dado, omitir/redigir.
2. **Triagem DEVS**: verificar se a necessidade é real, se já existe solução reutilizável, escopo, restrições e competências. Preparar `CH-<ID>` e `TA-<ID>`; não abrir novo projeto sem aprovação.
3. **Consulta autorizada**: especialista solicitante fornece pergunta, hipóteses, arquivos LIBERADOS e critérios. Responsável copia/encaminha para o chat do especialista destinatário. **Sem transferir conversas ou corpus integrais**.
4. **Análise e evidência**: destinatário produz parecer com método, resultados, testes efetivamente executados, hipóteses, limitações, decisões, referências e artefatos com localização verificável.
5. **Devolução**: responsável confere e autoriza cópia de pacote resumido à área compartilhada consultiva. Retorna parecer e localização ao solicitante. Área compartilhada NÃO recebe materiais privados nem acesso direto ao repositório exclusivo do destinatário.
6. **Aceite DEVS**: comparar entrega com critérios. Devolver para revisão se insuficiente. Se aprovada para encaminhamento, gerar handoff ao Estúdio via responsável.
7. **Recebimento Estúdio**: equipe operacional verifica baseline real, contratos afetados, segurança, viabilidade e decide implementação com autorização; devolve comprovação ou recusa. DEVS não alega implementação a partir de um handoff escrito.

## 3. Contrato mínimo de um CHAMADO

- `chamado_id`, `atividade_id`, `versao`, `data`.
- `origem` e `destino` (papéis e plugin **se efetivamente selecionado**); responsável que autorizou.
- `problema`, `impacto`, `objetivo`, `escopo_incluso`, `escopo_excluido`.
- `entradas_compartilhaveis`: referências mínimas, versão e proveniência; **sem credenciais, informações operacionais privadas, corpus de persona, dados pessoais desnecessários**.
- `criterios_de_aceite`, `prazo` quando informado, `riscos`, `proxima_acao`.
- `estado`: PREPARADO / ENCAMINHADO / EM_ANALISE / PARECER_RECEBIDO / APROVADO_PARA_TRANSFERENCIA / REJEITADO_COM_JUSTIFICATIVA / ENCERRADO.

O estado de fluxo de chamado não substitui os rótulos de prova PREPARADO/INSTALADO/VALIDADO/CONCLUÍDO/PENDENTE.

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
10. **Aceite:** declaração expressa do responsável, sem confundir `aprovado para envio` com `validado no Estúdio`.

O pacote pode conter texto de especificação, código preparado ou teste sintético com **rótulos adequados**. Não alegar que foi integrado ao Estúdio.

## 5. Layout da ÁREA COMPARTILHADA (apenas proposta)

Proposta de organização **no repositório consultivo DEVS atual**, se autorizado e apenas para conteúdo liberado:

```text
colaboracoes/
  CH-0001/
    SOLICITACAO.md
    ENTREGA-TA-0001.md
    PARECER-DE-ACEITE.md
```

Criar essa estrutura NÃO separa permissões de especialistas: **todos os leitores com acesso ao mesmo repositório podem ler seus arquivos**. Se o material não for compartilhavél com todos os autorizados desse repositório, **não gravar ali**. Áreas privadas futuras precisam de repositórios/contas e autenticação com privilégios independentes, se suportados pela plataforma. Não gravar credenciais ou `serial` em prompt: um identificador público não é segredo de autenticação.

## 6. Exemplos, sem execução

**CH-0001 — Requisito de caixas privadas:** Frank pede ajuda sobre um contrato de acesso entre executores. O DEVS prepara a especificação consultiva; o responsável encaminha ao plugin Lamport um modelo sanitizado de estados e invariantes. Lamport devolve propriedade formal e um parecer indicando se houve exploração de estados ou apenas revisão textual. O responsável encaminha somente o parecer aprovado ao solicitante. Alan operacional do Estúdio decide se e como integrar após verificar a aplicação real.

**Não é prova:** este exemplo não executa teste TLA+, não cria ticket real nem dá permissão a Lamport.

## 7. Evolução futura, fora do escopo atual

COR-MAIL e MCP/interação visual pertencem ao Estúdio hoje; futura eventual integração do DEVS exige nova autorização, interface de serviço isolada, ACL, contrato e testes. Fine-tuning, RAG, base vetorial e automação entre plugins são propostas futuras e não bloqueiam o fluxo manual. Não trazer runtime/servidor Estúdio ao projeto DEVS.

## 8. Critérios de homologação do contrato

- **H1 — Clareza:** o responsável entende quem solicita, por quê, o que será feito e quando termina.
- **H2 — Compartilhamento mínimo:** um pacote legítimo chega ao destinatário sem acesso direto ao corpus privado ou repositório alheio.
- **H3 — Proveniência:** o parecer identifica autor/versão, fonte de informação, testes executados e limitações.
- **H4 — Continuidade:** outro chat retoma com arquivo/pacote e uma próxima ação, sem exigir transcrição integral de mensagens.
- **H5 — Separação:** nenhuma etapa declara que DEVS executou ou validou operação do Estúdio.
- **H6 — Reversibilidade:** falha ou discordância produz revisão controlada, não sobrescrita de arquivo privado.
- **H7 — Auditoria:** salvamento só é confirmado por caminho real, commit e releitura.

**Estado atual dos testes H1–H7:** PILOTO AUTORIZADO pelo responsável em 2026-11-21; execução com especialistas invocados e validação real permanecem PENDENTES. Documento versionado e autorização ≠ colaboração implementada.

**Limite da autorização:** permite realizar o piloto manual definido neste contrato, dentro do escopo já aprovado, com conteúdo mínimo autorizado e registro de evidências. Não autoriza acesso direto ao Estúdio ou ao corpus privado, integração produtiva, importação de dados ou mudança de permissões. Uma simulação ou pacote preparado deve ser rotulado como tal e não homologa H1–H7 sem prova. Nenhum encaminhamento entre plugins foi comprovado nesta decisão.
