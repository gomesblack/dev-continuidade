# PROPOSTA v0.1 — Colaboração entre Alan, Lamport e Yann LeCun com COR-MAIL e Corvo Guardião (revisão complementar v0.1.1)

**Data:** 22/11/2026  
**Revisão:** v0.1.1 — explicitação do protocolo numerado com linha do tempo, sem alteração do estado de implementação.  
**Destino:** estudo técnico de Alan no projeto **DEVS NEXO**.  
**Estado:** **PROPOSTA PARA AVALIAÇÃO — NÃO APROVADA COMO ARQUITETURA FINAL; NÃO INSTALADA; NÃO HOMOLOGADA**.  
**Autoria dos requisitos:** responsável do projeto, no diálogo de 22/11; organização e verificações conceituais pelo assistente.  
**Isolamento:** documento **separado** do checkpoint auditado, da arquitetura-base v1.0 e dos repositórios privados dos especialistas. Não inclui corpus, credenciais, mensagens privadas ou código do Estúdio.

## 1. Nomes corrigidos e escopo

Os três especialistas considerados no cenário são **Alan Nicolas**, **Lamport** e **Yann LeCun** (grafia correta do nome citado anteriormente como “Yellowkun” ou “Yan Lecun”). Não utilizar “Yellowkun” ou “Yalan” como identificação do terceiro especialista.

Eles são **papéis especializados planejados para o DEVS**. Citá-los na arquitetura não comprova que os três plugins, seus corpora, sessões, identidades ou executores estejam ativos/conectados. Nenhuma credencial ou privilégio é transferido entre eles.

O objetivo é permitir trabalho conjunto em **uma atividade** sem misturar os ambientes privados: cada especialista interage pelo seu próprio chat e ambiente autorizado, recebe instrução de encaminhamento do responsável, consulta materiais compartilhados pela interface COR-MAIL e devolve resultado para o autor da solicitação.

## 2. Quatro fronteiras que não podem ser confundidas

1. **ChatGPT / sessão do especialista:** interface pela qual o responsável conversa. A seleção visível do plugin indica a intenção de persona, **não é uma identidade autenticada perante o GitHub ou Gateway**. Um runtime/cliente integrado precisa vincular identidade técnica, sessão, permissões e instruções realmente carregadas.
2. **Área isolada individual:** identidade documental, orientações de atuação, corpus/RAG e memória, notas/agenda, tarefas e computador lógico contendo interface de terminal, workspace e cliente COR-MAIL. Alan, Lamport e Yann têm **áreas distintas**, não três pessoas consultando uma pasta comum. RAG recupera conhecimento, não impõe persona por si só.
3. **Corvo Guardião externo:** aplicação obrigatória de política para **todos os caminhos de GitHub protegido**, identidade técnica, repositório/caminho/operação, auditoria, concessão revogável, negação padrão e aprovação humana para exceções/escritas não pré-autorizadas. O usuário autoriza uma concessão duradoura de leitura ao próprio repositório **uma vez**, sem pedido humano repetitivo; o Corvo continua checando cada chamada. “Duradoura” nunca significa irrevogável ou compartilhar token bruto.
4. **COR-MAIL único:** **serviço de comunicação e coordenação de trabalho**, que pode parecer um chat instantâneo, mantendo mensagens privadas, conversas compartilhadas e tarefas/entregas. Cada área tem apenas o **cliente**. O servidor possui banco SQLite autoritativo próprio, ACL e histórico; especialistas não acessam SQL bruto e COR-MAIL não recebe credencial GitHub irrestrita. O COR-MAIL pode **referenciar** conteúdo versionado no GitHub, porém obter/publicar recurso protegido deve passar pelo executor controlado pelo Corvo.

**GitHub `gomesblack/dev-continuidade`:** área **documental compartilhável** para registros autorizados do DEVS, não banco operacional COR-MAIL, não pasta universal de corpus de personas. Repositórios individuais devem ter isolamento efetivo de credenciais/permissões. Somente pastas dentro de um único repositório não dão ACL independente nativa por especialista.

## 3. Modelo lógico de alto nível (proposta, não diagrama de instalação)

```mermaid
flowchart TB
    U["Responsável: opera os chats e encaminha instruções"]
    CA["Chat Alan"]
    CL["Chat Lamport"]
    CY["Chat Yann LeCun"]
    ID["Identidade técnica / controlador de sessão"]
    CG["Corvo Guardião: ACL GitHub, concessões e auditoria"]
    GA[("GitHub privado Alan")]
    GL[("GitHub privado Lamport — se existir/autorizado")]
    GY[("GitHub privado Yann — se existir/autorizado")]
    GD[("GitHub dev-continuidade")]
    A["Área isolada Alan: RAG, memória, workspace, terminal, cliente COR-MAIL"]
    L["Área isolada Lamport: RAG, memória, workspace, terminal, cliente COR-MAIL"]
    Y["Área isolada Yann: RAG, memória, workspace, terminal, cliente COR-MAIL"]
    CM["COR-MAIL único: privadas + compartilhadas + tarefas"]
    DB[("SQLite COR-MAIL: ACL, threads, sessões e auditoria")]

    U <--> CA
    U <--> CL
    U <--> CY
    CA --> ID
    CL --> ID
    CY --> ID
    ID --> CG
    ID --> A
    ID --> L
    ID --> Y
    A <--> CM
    L <--> CM
    Y <--> CM
    CM <--> DB
    CG <--> GA
    CG <--> GL
    CG <--> GY
    CG <--> GD
```

**Atenção ao desenho:** o fluxo de mensagens privadas e compartilhadas é **COR-MAIL ↔ cliente dos três ambientes**. O fluxo de leitura/escrita em GitHub é **ambiente autenticado ↔ Corvo ↔ repositório autorizado**. Nenhum especialista recebe acesso ao GitHub de outro por pertencer à mesma conversa.

## 4. Dois modos distintos de comunicação

### A. Mensagem PRIVADA

Exemplo: Alan deseja uma análise de Lamport, sem incluir Yann e sem compartilhar com todo o NEXO.

- Criar conversa `private`, com remetente autenticado, destinatário(s) explícitos, objeto, material permitido e histórico de respostas.
- O COR-MAIL registra e só permite leitura dos participantes autorizados. Outros especialistas, inclusive um terceiro participante de outros projetos, não podem ler.
- Mensagem pode atravessar DEVS ↔ Estúdio (por exemplo, Alan → especialista Frank) **somente depois de política e roteamento entre projetos explicitamente aprovados**, ainda não implantados.
- “Privado” não significa necessariamente 1:1 sem participantes adicionais para sempre: a mudança de participantes exige decisão explícita e controle de histórico.

### B. Conversa COMPARTILHADA POR ATIVIDADE

Exemplo: uma atividade tem Alan, Lamport e Yann LeCun como membros.

- Criar `activity_id`, `thread_id`, **lista de participantes/ACL** e papéis; acesso apenas às mensagens daquela atividade que cada identidade esteja autorizada a ler.
- Materiais de trabalho são **publicados intencionalmente** na área compartilhada, com escopo/autoria/licença e referências identificáveis; isso **não abre o corpus ou o repositório individual inteiro**.
- Trabalho pode ser distribuído por etapa: Alan prepara → Lamport analisa → Yann revisa → Alan consolida; ou Lamport/Yann podem trabalhar paralelamente e entregar pareceres separados.
- Um novo membro não recebe retroativamente todo conteúdo privado. Revogação ou remoção do participante bloqueia novos acessos no servidor COR-MAIL.

## 5. Fluxo MANUAL assistido entre chats, como solicitado

A coordenação inicial é **pelo responsável**. O COR-MAIL mantém mensagens e entregas, mas isso **não ativa espontaneamente outro chat nem executa um plugin em segundo plano**.

**Exemplo: Alan → Lamport → Alan**

1. No chat de Alan, o responsável define o objetivo. Alan estrutura material compartilhável (código, PDF autorizado, texto, requisitos), uma descrição e um **pedido de tarefa identificável**; material privado que não pode ser redistribuído fica fora da entrega.
2. O cliente COR-MAIL de Alan entrega o pacote à caixa privada de Lamport **ou** à conversa de projeto compartilhada, conforme a classificação escolhida, e registra `activity_id`, `message_id`, `package_id`, remetente e destinatário.
3. O sistema prepara uma **instrução de encaminhamento** que o responsável copia para o chat do Lamport: identificação da atividade, qual pacote buscar, objetivo, limites, critérios de entrega, destino de resposta. Não incluir segredo nem presumir que o chat tenha lido material sem consulta real.
4. No chat Lamport, depois de confirmar identidade/cliente habilitado, o especialista consulta **somente a mensagem e os materiais aos quais tem acesso** pelo COR-MAIL. Se a integração não existir, o responsável transfere o conteúdo permitido explicitamente.
5. Lamport informa **antes do primeiro número** o total previsto **N**, uma lista completa de etapas, um objetivo fixo e critérios de entrega. O responsável só envia `1`, `2`, …, `N` sequencialmente; **cada número aciona exatamente uma etapa**, associada ao mesmo `task_id`, com checkpoint e indicação do próximo número. O contrato vinculante desta proposta está na seção **5.1**.
6. Na última sessão, Lamport revisa e devolve um pacote: resultado técnico, arquivos/anexos permitidos, lacunas, decisões, evidências, referências e **instrução para retornar ao chat Alan**.
7. O COR-MAIL registra a entrega e disponibiliza a resposta na caixa autorizada de Alan. O responsável abre o chat de Alan e cola a instrução de retorno; Alan consulta o pacote autorizado e decide como integrar a solução.

**Sessões não são um recurso de “forçar mais inteligência”**: mandar `1..10` sem objetivos, estado e revisão não aumenta necessariamente a qualidade. `N` deve ser justificado, pode ser replanejado e **não equivale a tempo de computação garantido**, nem a execução automática fora do chat. Se o chat perder contexto, o `activity_id`, resumo de estado e referências persistentes permitem retomar sem inventar memória.

### 5.1. PROTOCOLO DE SESSÕES NUMERADAS — LINHA DO TEMPO DA TAREFA (revisão v0.1.1)

**Requisito central do responsável que estava insuficientemente explícito:** após receber o material e o objetivo, **o especialista escolhe e informa ANTES de começar o total N de sessões que estima precisar para refletir, pesquisar o material permitido, desenvolver, verificar e revisar uma entrega concreta.** Esse N não é sempre 10: 10 é um **exemplo**; o especialista deve justificá-lo conforme a complexidade e definir claramente o que produzirá em cada sessão. O usuário não precisa criar novos prompts nem descrever novamente o problema; ele avança **somente com o numeral**, por exemplo: `1`, `2`, `3`, …, `10`.

**Resposta de planejamento, ANTES do comando `1` (marco inicial / etapa 0):**
- Identificar a atividade (`activity_id`), a tarefa (`task_id`), o especialista e o destinatário final, o objetivo que **não deve ser alterado silenciosamente**, material recebido e restrições/ACL.
- Expor um **roteiro fechado inicialmente**: “Esta tarefa exige **10 sessões previstas**: sessão 1 fará X; sessão 2 fará Y; …; sessão 10 fará revisão e entrega para Alan”.
- Explicar o resultado verificável esperado em cada etapa e registrar `total_previsto=10`, `proximo_numero=1`, `status=PLANEJADA`, `versao_do_plano`. Este primeiro planejamento não consome sessão numerada. Não declarar que pesquisa, leitura de fonte ou execução não realizada já aconteceu.
- O usuário pode aprovar a sequência e disparar a sessão 1 **digitando apenas `1`**. O controle numérico só vale enquanto essa tarefa for a **tarefa ativa identificada** no chat/contexto; número isolado fora dela exige esclarecimento, não execução arbitrária.

**Contrato de cada chamada `n` (n = 1…N):**
1. Confirmar `task_id` ativo, versão do plano e que `n == proximo_numero`; verificar identidade/ACL das fontes consultadas. Se usuário digitar `4` enquanto a etapa esperada for `3`, **não pular etapas**: informar “próxima etapa: 3”.
2. Executar **apenas a etapa n** do roteiro, de modo substantivo: consultar materiais efetivamente disponíveis, trabalhar o problema, testar/verificar quando permitido e identificar dúvidas e limites. **Não entregar automaticamente as etapas posteriores nem trocar de objetivo** por sugestão lateral.
3. Responder com identificação “**SESSÃO n/N — [nome da etapa]**”, resultado produzido, referência/evidência, decisão ou pendência e **o próximo número que o responsável deve digitar**, sem exigir que ele redija contexto novamente.
4. Registrar, quando o mecanismo estiver disponível e autorizado, um evento durável **append-only** `task_id + n + plan_version + resultado + status + referências + next_expected`, vinculado à mesma linha do tempo da tarefa. Persistir no COR-MAIL/workspace autorizado, **não no repositório de outro especialista**.
5. **Somente depois de registro/verificação bem-sucedidos** avançar `proximo_numero=n+1`. Sem persistência operacional disponível, apresentar ao usuário um checkpoint textual de transição e **não fingir gravação ou retomada automática**.
6. Se a chamada n for repetida depois de concluída, recuperar/apresentar o checkpoint da etapa n e **não duplicar operações ou entregar trabalho novamente como novo**. Se a sessão falhar, manter o número pendente e explicar o bloqueio.

**O que significa “linha do tempo”:** uma única tarefa com início, **sequência crescente de sessões**, decisões registradas, checkpoints de cada etapa, revisões e desfecho. A sessão `n` recupera o progresso de `1..n-1` e avança o trabalho sobre o **mesmo objetivo original**; o usuário não precisa recontar contexto. Isso é um protocolo de organização e qualidade — **não prova tempo de reflexão oculto, execução contínua em segundo plano ou aumento garantido de inteligência**.

**Exemplo demonstrativo: tarefa de Lamport planejada em exatamente dez sessões** (somente exemplo, não número fixo para todas as tarefas):

| Comando do usuário | O que Lamport deve produzir na sessão correspondente |
|---|---|
| `1` | Delimitar a questão e validar requisitos e critérios da análise |
| `2` | Examinar os materiais autorizados, registrar fontes e lacunas |
| `3` | Identificar premissas, invariantes, dependências e restrições |
| `4` | Elaborar primeira modelagem/alternativas técnicas |
| `5` | Confrontar alternativas com requisitos, riscos e possíveis falhas |
| `6` | Desenvolver a solução principal e suas justificativas |
| `7` | Examinar casos adversos, inconsistências e pontos de segurança |
| `8` | Revisar o resultado com critérios de aceite e evidências disponíveis |
| `9` | Corrigir, consolidar e preparar o pacote para Alan |
| `10` | Revisão final, entrega COR-MAIL autorizada e **instrução pronta para o responsável levar ao chat Alan** |

**A sessão 10 só conclui o fluxo se houver entrega verificável.** O pacote final inclui `activity_id/task_id`, versão do plano, resumo de 1..10, resultado, evidências e riscos, anexos autorizados, destinatário, classificação privada/compartilhada e uma instrução de retorno **copiável** para o chat do Alan. O COR-MAIL guarda a entrega e, se houver GitHub protegido envolvido, publica ou recupera referências **somente via Corvo** e segundo as ACL. Se COR-MAIL ainda não estiver operacional, a etapa final fica como material **PREPARADO**, entregue manualmente, sem alegar envio.

**Replanejamento e desvio:** o usuário pode pausar, cancelar ou mudar o objetivo expressamente; o sistema não deve impedir isso. Mas uma observação lateral, um material adicional ou um comando numérico não devem **trocar silenciosamente** a tarefa: registrar o item como pendência ou propor uma nova tarefa. Se N se mostrar insuficiente, o especialista explica por quê e solicita aprovação para `N→N'` antes de continuar; preserva o histórico das etapas já concluídas e cria nova versão do plano, sem renumerar retroativamente.

**Com três especialistas:** Lamport tem sua **própria linha do tempo** `task_lamport: 1..N_L`; Yann LeCun tem outra `task_yann: 1..N_Y`; Alan coordena entregas em `activity_id` comum. O número `3` digitado no chat de Lamport **nunca** dispara a etapa 3 de Yann, nem concede acesso cruzado ao material privado. O responsável escolhe o chat correto e encaminha a instrução de retorno do COR-MAIL conforme a permissão da conversa.

**Estado deste protocolo:** proposta documental revisada; **nenhum controlador de etapas, banco persistente, entrega automática entre chats ou mecanismo de confirmação foi implementado/homologado por esta revisão**.

## 6. Quando TRÊS especialistas participam da MESMA atividade

**Fluxo proposto:**

```text
RESPONSÁVEL — acompanha as conversas individuais
  |
  +--> CHAT ALAN --> Área isolada Alan --> cliente COR-MAIL
  |                                         |
  +--> CHAT LAMPORT --> Área isolada Lamport |--> COR-MAIL ÚNICO
  |                              cliente ---|    atividade compartilhada #001
  +--> CHAT YANN --> Área isolada Yann       |    membros = Alan, Lamport, Yann
                           cliente ---------|    mensagens, tarefas, entregas
                                             '-- SQLite: ACL, threads, etapas

CORVO EXTERNO --> apenas repositórios/operações individualmente autorizados
```

1. **Alan abre a atividade e publica o pacote inicial** autorizado.
2. **Lamport recebe uma tarefa** e define sessões `1..N-L`, entregando análise independente; **Yann recebe outra tarefa** `1..N-Y`, em paralelo ou após Lamport, para parecer independente ou revisão.
3. **Cada especialista registra seu próprio progresso**, sem editar o workspace privado dos outros e sem presumir acesso ao material privado de outra área.
4. **As entregas são publicadas na conversa compartilhada** ou enviadas privadamente conforme ACL. O responsável recebe a instrução clara para chamar o próximo chat e consultar a entrega com ID.
5. **Alan consolida os pareceres**; decisões, conflitos e aprovações ficam vinculados à atividade; eventual commit em GitHub precisa da autorização de escrita pertinente via Corvo.
6. **Retorno por etapa**: resposta de cada responsável é uma nova mensagem/evento, jamais uma substituição silenciosa do material histórico.

Uma atividade pode ter dois, três ou mais especialistas sem conceder acesso universal às caixas privadas. Participação compartilhada deve ser **por projeto/atividade, não por filiação genérica ao DEVS**.

## 7. Dados propostos, sem construir banco novo agora

**Entidades mínimas (proposta):**
- `principal`: identidade técnica verificada, estado ativo/revogado, identificação documental da persona separada do principal técnico.
- `grant`: quem pode fazer `read/write` sobre qual repositório/recurso e até quando/revogação, avaliado pelo Corvo.
- `activity`: ID, projeto, assunto, status, criador, papéis e participantes autorizados.
- `conversation`: `private` ou `shared`, lista autorizada e vínculo opcional a `activity`.
- `message`: ID, thread, autor técnico, destinatários, timestamps, corpo ou ponteiro protegido, classificação e versão.
- `package`: manifesto de código/PDF/material, hash/revisão, origem, ACL, forma autorizada de recuperação — **não exige pôr anexos enormes nem material privado em GitHub**.
- `task`: tarefa atribuída, dependências, objetivo, definição de pronto e executor designado.
- `session_step`: `task_id`, índice, total previsto, resultado, revisão, status, referência, autoria; não confundir etapa com sessão ChatGPT automaticamente autenticada.
- `delivery`: pacote final, instrução de encaminhamento/retorno, aprovação, status e evidências.
- `audit_event`: eventos de acesso, envio, negação, aprovação, revogação e publicação, sem armazenar segredo.

O SQLite real do COR-MAIL **não foi homologado** para isso; os nomes são um **esboço de esquema**. Não migrar ou abrir SQLite atual sem nova autorização, avaliação de backup e compatibilidade.

## 8. Critérios para decidir se a proposta funciona

- Concessão válida para Alan permite leitura **somente de sua área autorizada**, é revogável, sobrevive a uma nova sessão autenticada no escopo definido; Lamport e Yann não conseguem consultar arquivos privados de Alan.
- Uma mensagem privada Alan→Lamport **não é legível por Yann**; respostas preservam a thread; uma atividade compartilhada entrega apenas materiais deliberadamente autorizados aos membros.
- Um pacote é recuperável de modo autorizado usando `activity_id/package_id`, e a instrução para o responsável aponta para o destinatário correto; envio não afirma que o outro plugin foi executado.
- O especialista informa **N e o roteiro completo antes de iniciar**; apenas o numeral esperado `1..N` avança **uma etapa por chamada**, vinculada à tarefa correta, sem salto, duplicação ou mudança silenciosa de objetivo; cada etapa tem resultado, checkpoint, revisão e próximo número indicado; entrega final é identificável.
- Credenciais de GitHub não podem ser usadas diretamente pelo especialista/COR-MAIL para contornar o Corvo; aprovação de escrita é exata e auditável.
- O serviço bloqueia acesso após revogação, falha fechada, preserva mensagens com reinício e não publica conteúdo privado no `dev-continuidade`.
- Os testes anteriores do Corvo/Discord são **pilotos de fixture**, não validação deste cenário com três especialistas. O COR-MAIL-01 tem bloqueios B1–B5 e guarda de produção; não retirar bloqueios para dar aparência de sucesso.

## 9. Distinção do estado real e próxima decisão

- **REGISTRADO NA CONTINUIDADE:** checkpoint auditado do Corvo e COR-MAIL e arquitetura-base v1.0, ambos separados desta proposta.
- **PROPOSTO AQUI:** fluxo de três especialistas, permissão revogável de leitura, coordenação manual entre chats com instruções, sessões `1..N`, pacotes e divisão privada/compartilhada.
- **PENDENTE:** avaliar desenho com Alan no DEVS, fechar autenticação por executor e autoridade COR-MAIL, escolher interfaces e contratos, testar ponta a ponta apenas após autorização. Nenhuma interface, banco, repositório isolado ou plugin foi alterado por este documento.

**Próxima ação única sugerida:** Alan lê **esta proposta** e produz uma crítica técnica que confirme ou corrija o fluxo de **três especialistas na mesma atividade**, indicando gargalos de autenticação, privacidade, armazenamento, retomada, custo e critério de aceite; **não iniciar implementação** apenas por ter lido esta página.

## Fontes documentais relacionadas (sem misturar proposta com auditoria)

- [Checkpoint técnico auditado Corvo + COR-MAIL](../atividades/NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md)
- [Arquitetura-base v1.0](../arquitetura/ARQUITETURA-ESPACO-ESPECIALISTA-COR-MAIL-v1.0.md)
- [Estado e bloqueios COR-MAIL-01](../atividades/COR-MAIL-01/ESTADO.md)
- [PILOTO-03C / Corvo](../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md)

**Nota de finalidade:** proposta de orientação para o DEVS; o estudo, a seleção de persona e as decisões de um chat não executam nem notificam automaticamente outro especialista ou projeto.
