# PROPOSTA CANDIDATA v0.2 — ORQUESTRAÇÃO DE TRÊS ESPECIALISTAS, CORVO, COR-MAIL E SESSÕES NUMERADAS

**Data:** 22/11/2026  
**Destinatário:** avaliação técnica de Alan no projeto DEVS NEXO.  
**Especialistas de referência:** **Alan Nicolas, Lamport e Yann LeCun** (nome corrigido; não utilizar “Yellowkun” ou “Yalan”).  
**Estado:** **PROPOSTA / CHECKPOINT DOCUMENTAL — NÃO IMPLEMENTADA, NÃO INSTALADA, NÃO HOMOLOGADA**.  
**Escopo da autorização de registro:** salvar a organização dos dois pedidos do responsável como versão candidata distinta; não implementar código, mexer no Ubuntu, ativar serviço, gerar credenciais, alterar corpus ou conceder permissão.  
**Rastreabilidade:** a v0.1 original permanece acessível no histórico Git, commit `f22153137c00125823b1a9820f1afd58865968f1` (blob SHA `ca3c735c69f94468eecb37c26ace69fcade35a76`). A revisão v0.1.1 permanece no caminho antigo, com blob SHA conferido antes desta escrita: `465c1baccb28d798755cdbf7ff959313e73c2e9f`. Esta v0.2 não substitui nem corrige silenciosamente aqueles arquivos.

> **PEDIDO CENTRAL DO RESPONSÁVEL:** permitir colaboração real entre chats de especialistas sem juntar suas áreas privadas; usar COR-MAIL como mensageria e coordenação, Corvo como autorização de recursos protegidos, e **sessões numeradas acionadas apenas por `1`, `2`, `3`...**, com planejamento obrigatório na **etapa zero** e retorno fiel por um pacote e instrução que o responsável transporta entre chats. O usuário fiscaliza e aprova, mas não recompõe o material técnico.

## 1. PONTO DE PARTIDA — O FLUXO ORIGINAL DO RESPONSÁVEL

O fluxograma inicial tinha `Responsável / ChatGPT ↔ GPT + ambiente de execução → Corvo Guardião → áreas isoladas Alan/Lamport/Yann`; Corvo ↔ GitHub; áreas ↔ COR-MAIL; COR-MAIL ↔ SQLite. Essa é a **hipótese visual de referência**, não comprovação de implementação.

A especificação desejada é:
- O usuário abre o **chat do plugin/especialista** correspondente.
- Uma camada de execução com **identidade verificável** solicita ao Corvo Guardião uma concessão para a **área e os repositórios daquele especialista**, sem o especialista entrar na área alheia.
- O usuário autoriza **uma vez** uma concessão de leitura de longo prazo para a própria área, evitando prompts constantes; a concessão deve ser **revogável, restrita por recurso/operação, avaliada a cada uso, auditada e nunca equivalente a fornecer token amplo ao chat**. Escrita, publicação e acesso excepcional exigem política/autorizações próprias.
- O especialista trabalha com sua identidade documental, instruções, conhecimento/RAG/corpus, notas, ferramentas, workspace e cliente COR-MAIL.
- O COR-MAIL permite **(a) comunicação privada** e **(b) comunicação compartilhada por atividade**, com materiais e instruções de encaminhamento entre chats.
- O responsável **chama** o especialista destinatário no respectivo chat, cola a instrução pronta e apenas envia **comandos de números** para acompanhar o trabalho planejado. Não precisa reescrever o conteúdo.
- Material pode ter referência versionada em GitHub, porém **COR-MAIL não é o executor da autorização GitHub**; a recuperação/publicação protegida precisa obedecer ao Corvo.
- Quando três especialistas participam, todos pertencem à **mesma atividade compartilhada**, mas cada um conserva **área privada e contador de sessões próprios**.

**Nota crítica de segurança:** “plugin ativo” é intenção visual/documental; não prova por si só que o Gateway reconheça a identidade de Alan, Lamport ou Yann. A autorização repetível exige um vínculo técnico confiável entre sessão, executor, identidade e política. Não se pode presumir que a API do ChatGPT ofereça essa garantia sem implementação e prova específica.

## 2. CONTRATO DE RESPONSABILIDADE DOS COMPONENTES

| Componente | Responsabilidade proposta | Não deve fazer |
| --- | --- | --- |
| Responsável | Seleciona chat, encaminha instruções, autoriza, avança `n`, aprova/rejeita | Reescrever ou reconstruir a entrega técnica |
| Chat do especialista / GPT | Interface de conversa e processamento do conteúdo autorizado, conforme runtime e ferramentas efetivas | Assumir privilégio porque seu nome aparece na UI |
| Runtime/sessão autenticada | Vincula agente/cliente/usuário à identidade técnica e à tarefa ativa; carrega instruções e estado permitido | Equiparar texto “sou Alan” a autenticação |
| Corvo Guardião | Autoriza e audita operações GitHub/repositórios protegidos e concessões; nega por padrão | Dar acesso cruzado ou liberar token GitHub ao COR-MAIL |
| Área isolada de cada especialista | Identidade documental, corpus/RAG, trabalho, workspace, terminal e cliente de mensagens próprios | Ler/escrever o privado de outro especialista |
| COR-MAIL único | Serviço de comunicação, pacotes, threads, tarefas, histórico, ACL e estados; atende clientes individuais | Ser ponte GitHub com credenciais globais ou abrir SQL bruto a clientes |
| SQLite autoritativo COR-MAIL | Dados de conversas, participantes, mensagens, tarefas, etapas, referências, status e auditoria | Ser depósito geral de corpus ou banco SQL livre por plugin |
| GitHub autorizado | Repositórios separados e registros/versionamento publicados mediante política | Ser banco produtivo de mensagens privadas; compartilhar ACL entre pastas |

**Workspace** na proposta significa **área de trabalho individual** para rascunhos, arquivos temporários/versões, artefatos de tarefa e ferramentas permitidas. Não é um produto/serviço já instalado, nem automaticamente uma máquina virtual. Terminal é interface de execução sujeita a sandbox e credenciais restritas; não deve representar acesso irrestrito ao Ubuntu.

**RAG e corpus:** cada especialista usa conhecimento específico e fontes com proveniência. RAG busca contexto para o trabalho; não constitui identidade nem garante comportamento da persona. Biblioteca privada não é publicada na conversa compartilhada; somente materiais classificados e intencionalmente compartilhados.

## 3. DESENHO LÓGICO — TRÊS CHATS E TRÊS ÁREAS PRIVADAS

```mermaid
flowchart TB
    U["Responsável: fiscaliza, encaminha e aprova"]
    CA["Chat / plugin Alan"]
    CL["Chat / plugin Lamport"]
    CY["Chat / plugin Yann LeCun"]
    ID["Runtime: sessão e identidade técnica autenticada"]
    CG["Corvo Guardião: política, concessões, auditoria e executor GitHub"]

    subgraph A["ÁREA PRIVADA — ALAN"]
      AR["Persona, RAG/corpus e memória"]
      AT["Workspace, terminal, tarefas"]
      AC["Cliente COR-MAIL"]
    end
    subgraph L["ÁREA PRIVADA — LAMPORT"]
      LR["Persona, RAG/corpus e memória"]
      LT["Workspace, terminal, tarefas"]
      LC["Cliente COR-MAIL"]
    end
    subgraph Y["ÁREA PRIVADA — YANN LECUN"]
      YR["Persona, RAG/corpus e memória"]
      YT["Workspace, terminal, tarefas"]
      YC["Cliente COR-MAIL"]
    end

    subgraph CM["COR-MAIL CENTRAL — SERVIÇO ÚNICO"]
      PRIV["Mensagens privadas: ACL por participantes"]
      SH["Atividades compartilhadas: ACL por projeto"]
      TASK["Tarefas, sessões, pacotes e entregas"]
      DB[("SQLite autoritativo: threads, estados e auditoria")]
      PRIV <--> DB
      SH <--> DB
      TASK <--> DB
    end

    subgraph GH["GITHUB — RECURSOS CONTROLADOS PELO CORVO"]
      G1[("Repositório isolado Alan")]
      G2[("Repositório isolado Lamport, se autorizado")]
      G3[("Repositório isolado Yann, se autorizado")]
      GN[("dev-continuidade: documentos aprovados")]
    end

    U <--> CA
    U <--> CL
    U <--> CY
    CA --> ID
    CL --> ID
    CY --> ID
    ID --> A
    ID --> L
    ID --> Y
    ID --> CG
    CG <--> G1
    CG <--> G2
    CG <--> G3
    CG <--> GN
    AC <--> PRIV
    LC <--> PRIV
    YC <--> PRIV
    AC <--> SH
    LC <--> SH
    YC <--> SH
    AC <--> TASK
    LC <--> TASK
    YC <--> TASK
```

**Interpretação obrigatória:** setas representam **fluxo proposto sujeito à autenticação e ACL**, nunca acesso automático entre todos os blocos. Cada especialista tem sua própria área isolada e seu cliente; **não há ligação direta de escrita entre as áreas privadas**. Uma atividade compartilhada concede acesso só aos pacotes e mensagens publicados para seus membros, não aos repositórios privados. O Corvo governa operações GitHub e não precisa interceptar cada mensagem normal do COR-MAIL; o COR-MAIL tem sua própria autenticação/autorização de mensageria.

## 4. COMUNICAÇÃO — PRIVADA VERSUS COMPARTILHADA

**Tipo A — mensagem privada:** Alan envia a Lamport um código, PDF ou análise permitidos por mensagem `private`. Somente remetente/destinatário e outros participantes explicitamente autorizados leem. Yann não vê a thread privada. Para enviar a especialista de outro projeto (por exemplo, Estúdio), uma ponte e política interprojetos ainda precisarão ser desenhadas.

**Tipo B — atividade compartilhada:** Alan, Lamport e Yann são inscritos em uma **atividade específica** `activity_id`, com políticas de mensagens, materiais, atribuição, publicação e revisões. Eles podem consultar **o que foi compartilhado com a atividade**, sem herdar acesso a corpus, workspace e caixa privados de outro. Resposta de Lamport e parecer de Yann são entregas separadas, rastreadas à atividade original.

A comunicação pode ser apresentada como chat quase instantâneo (entrada/saída e threads), não necessariamente UI de e-mail. Requer clientes conectados, notificação e persistência. O serviço pode manter mensagens enquanto um chat/especialista estiver offline. **Não há promessa de ativação espontânea dos plugins de chat**: o responsável realiza o chamado.

**Fluxo de encaminhamento:** especialista remetente publica pacote autorizado no COR-MAIL (quando operacional) e entrega ao responsável uma **instrução independente de handoff**; o usuário cola no outro chat; destinatário consulta pacote autorizado e devolve novo pacote e instrução de retorno. Até a integração existir, tratar todos os pacotes como **PREPARADOS/ENVIO PENDENTE**, com transporte manual apenas dos conteúdos permitidos.

## 5. SESSÕES NUMERADAS — REGRA CENTRAL

### 5.1. ETAPA ZERO — planejamento sem consumir a sessão 1

Ao receber uma tarefa de outro especialista, o agente destinatário:
1. Identifica `activity_id`, `task_id`, remetente, destinatário, **objetivo imutável até revisão aprovada**, contexto, materiais que efetivamente conseguiu ler, restrições e critérios de conclusão.
2. Avalia complexidade e escolhe **N sessões proporcionais** à tarefa, **não dez por padrão**.
3. Mostra ao responsável **a linha do tempo completa de 1 até N**: para cada sessão, objetivo, trabalho, resultado verificável previsto, dependências e limites.
4. Declara recursos, fontes, ferramentas, permissões e acessos ainda necessários; separa acesso confirmado de hipótese.
5. Registra o plano inicial versão `plan_v1` e a próxima sessão esperada `1`, se a persistência existir, ou fornece checkpoint textual PREPARADO caso contrário.
6. **Aguarda** o comando `1`. A resposta de planejamento é **etapa 0, não sessão 1**.

**Exemplo da resposta de etapa 0:** “Atividade DEV-001, tarefa LAM-001: proponho **10 sessões**, com uma entrega definida para cada. Etapas 1 a 10: [roteiro]. Para começar, envie apenas **1**.”

### 5.2. UM NÚMERO = UMA SESSÃO = UMA POSIÇÃO NA LINHA DO TEMPO

| Entrada do responsável | Ação autorizada do especialista |
| --- | --- |
| `1` | Executa apenas a sessão 1, mostra resultado e checkpoint; solicita `2` |
| `2` | Recupera o estado das sessões concluídas; executa apenas a sessão 2; solicita `3` |
| `3` até `N-1` | Avança **uma sessão** do plano e preserva o histórico anterior |
| `N` | Revisa, consolida, prepara pacote final e instrução para destinatário; registra estado real da entrega |

O usuário só precisa enviar `1`, `2`, `3`... Não precisa reconstruir contexto, colar novamente o pedido ou produzir prompts técnicos. Cada chamada é uma **posição da linha do tempo do mesmo trabalho**, e não um novo trabalho independente.

**Pré-condições:** número isolado só vale se um **único `task_id` estiver ativo naquele chat/estado** e `numero = proxima_sessao`. Número fora da ordem não avança. Repetir número concluído devolve estado/checkpoint e não reexecuta efeitos. Sem checkpoint confiável, avisar a indisponibilidade e **não inventar continuidade**.

**Saída obrigatória por sessão:** `SESSÃO n/N`; objetivo daquela etapa; trabalho realizado e material realmente examinado; decisões e resultados concretos; evidências e lacunas; versão e status do checkpoint; próximo número esperado. O especialista não entrega só “reflexões” genéricas, nem promete execução que não aconteceu.

**Limite científico/técnico:** esses comandos organizam a duração **conversacional e documental** do processo; **não forçam mais tokens internos de raciocínio**, não aumentam comprovadamente a inteligência, não executam em segundo plano e não impõem períodos temporais mínimos de análise.

### 5.3. REGISTRO, INTEGRIDADE E REPLANEJAMENTO

Cada checkpoint deve conter:
- `activity_id`, `task_id`, especialista e, se disponível, `session_id` autenticado;
- número `n`, total `N`, `next_expected`, versão do plano e status;
- objetivo original, critério de conclusão e etapa específica;
- resultado, decisões, evidências, materiais/referências autorizadas e pendências;
- versão e identificador do checkpoint anterior; IDs/versões/hashes de pacotes quando aplicável;
- eventual aprovação/rejeição do responsável marcada como **evento humano distinto** da autoria do especialista.

**Preservação do material original:** não alterar em silêncio os arquivos e pareceres transferidos; nova versão e histórico de diferenças sempre que houver mudança. Quando aplicável, comparar hash/revisão para detectar alteração. Não transcrever PDFs ou código de um especialista para outro sem permissão.

**Replanejamento:** se N não for suficiente, o especialista deve justificar `N → N'`, mostrar quais etapas mudaram e pedir aprovação. Conservar as etapas concluídas e registrar nova `plan_version`; não renumerar retrospectivamente. O responsável pode pausar, cancelar, aprovar ou rejeitar. Mudança substancial de objetivo pede nova tarefa ou revisão explícita; observações laterais não desviam o plano silenciosamente.

**Persistência real:** COR-MAIL/SQLite/workspace somente depois de implementados/autorizados. Sem integração, o resultado é **checkpoint PREPARADO para transporte**, não memória persistida automaticamente nem avanço verificado por banco.

### 5.4. EXEMPLO DE DEZ SESSÕES (APENAS ILUSTRATIVO)

| Sessão | Marco previsto |
| --- | --- |
| 0 | Identificar tarefa, materiais e definir N=10, com roteiros e critérios |
| 1 | Verificar objetivo, escopo e requisitos |
| 2 | Examinar materiais autorizados e registrar fontes/lacunas |
| 3 | Levantar premissas, invariantes e dependências |
| 4 | Propor soluções/alternativas documentadas |
| 5 | Comparar soluções e riscos |
| 6 | Desenvolver análise/artefato principal |
| 7 | Verificar casos adversos, segurança e contradições |
| 8 | Confrontar resultado com critérios de aceite |
| 9 | Corrigir, consolidar e preparar material final |
| 10 | Revisar, emitir pacote final e instrução pronta ao próximo chat |

**A sessão 10 não garante conclusão por ter sido chamada**: conclusão depende dos critérios verificados. Se faltar material, autorização ou validação, registrar PENDENTE; não marcar entregue.

## 6. ENTREGA FINAL E INSTRUÇÃO DE RETORNO INDEPENDENTE

A sessão `N` produz `delivery` com `activity_id`, `task_id`, `package_id`, versão, origem, destino, tipo privado/compartilhado, arquivos compartilháveis, hash/manifesto quando aplicável, evidências, limitações, critérios de aceite, status de transporte e referência autorizada.

**Quando COR-MAIL estiver homologado:** o emissor envia pela conversa privada ou compartilhada autorizada e obtém confirmação verificável de persistência/entrega. **Enquanto não estiver:** pacote `PREPARADO`, `ENVIO PENDENTE`; não declarar transmissão nem recebimento.

### Bloco obrigatório pronto para o responsável copiar

```text
INSTRUÇÃO PARA O ESPECIALISTA DESTINATÁRIO
Origem: [especialista remetente]
Destino: [especialista destinatário / chat correto]
Atividade: [activity_id] | Tarefa de origem: [task_id]
Pacote: [package_id] | Versão: [versão] | Estado de envio: [estado verificado]
Recuperar o material: [caixa/conversa/referência autorizada; se indisponível, mencionar]
Objetivo: [problema exato a analisar, sem reescrever o pedido original]
Resultados já produzidos: [síntese fiel + IDs das evidências]
Materiais: [referências/versionamento, não presumir acesso]
Pendências e limites: [o que falta e o que é proibido]
Critérios de conclusão: [definição de pronto]
Próxima ação: leia material realmente autorizado, confirme acesso e realize
sua ETAPA 0, informando quantas sessões N precisa e o roteiro completo.
```

O usuário **apenas transporta** esse bloco e verifica se a recepção foi confirmada. O destinatário não considera material “lido” porque a instrução o menciona; precisa de acesso real e autorização. Nenhum envio automático entre chats foi demonstrado.

## 7. TRABALHO COM TRÊS ESPECIALISTAS: UMA ATIVIDADE, TRÊS LINHAS DO TEMPO

A organização central é **uma atividade compartilhada** e **tarefas/linhas do tempo individuais**, além de conversas privadas independentes.

```mermaid
flowchart TD
  A["Alan: etapa 0 e pacote inicial"]
  CM["COR-MAIL: atividade DEV-001 e materiais compartilhados autorizados"]
  H1["Responsável: instrução de chamada Lamport"]
  L0["Lamport: ETAPA 0 → plano N-L"]
  LN["Lamport: 1,2,...,N-L → análise e entrega"]
  H2["Responsável: instrução de chamada Yann"]
  Y0["Yann LeCun: ETAPA 0 → plano N-Y"]
  YN["Yann LeCun: 1,2,...,N-Y → revisão e entrega"]
  CM2["COR-MAIL: entrega(s) identificadas; ACL por destinatário/atividade"]
  HA["Responsável: instrução pronta ao chat Alan"]
  AR["Alan: nova etapa 0 de consolidação"]
  A --> CM
  CM --> H1
  H1 --> L0
  L0 --> LN
  LN --> CM2
  CM2 --> H2
  H2 --> Y0
  Y0 --> YN
  YN --> CM2
  CM2 --> HA
  HA --> AR
```

- **Alan:** `activity=DEV-001`, `task=ALAN-001`; identifica objetivo, publica somente material compartilhável e organiza pedidos. Se receber novas entregas, inicia nova **etapa 0** de análise sem apagar histórico.
- **Lamport:** `task=LAM-001`, `plan_v1`, `N_L` sessões; trabalha e retorna uma entrega sob seu próprio controle.
- **Yann LeCun:** `task=YANN-001`, `plan_v1`, `N_Y` sessões; realiza avaliação independente ou revisão, sem entrar na área privada de Lamport ou Alan.
- **Responsável:** encaminha instruções e números **dentro de cada chat correto**, acompanha checkpoints e aprova alterações.
- **COR-MAIL:** vincula todos por `activity_id`, mas preserva `task_id`, ACL e ordem de mensagens/entregas. Threads privadas ficam fora da conversa compartilhada até publicação explícita e autorizada.

**Variação paralela:** Alan pode preparar duas tarefas independentes para Lamport e Yann; o responsável conduz cada linha numérica no seu próprio chat. Eles entregam pareceres separados. Nenhuma “sessão 3” de Lamport avança a sessão 3 de Yann; o responsável decide a ordem de chamadas e Alan consolida as respostas.

**Importante:** os nomes dos especialistas no desenho são papel de projeto; não há prova aqui de plugin de Yann ou Lamport com acesso instalado, nem autorização por identidade. Repositórios privados de Lamport/Yann dependem de existência e autorização reais.

## 8. ESBOÇO DE DADOS E CONTRATOS (NÃO É MIGRAÇÃO)

Entidades propostas, somente como contrato lógico: `principal` (identidade); `grant` (concessão Corvo); `activity` (grupo/ACL e propósito); `conversation` (`private/shared`); `message/thread` (autoria/participantes); `package` (material, classificação, hash, versão, recuperação); `task` (objetivo/participação/status); `plan` (N, versão, roteiro); `session_step` (n, anterior, próximo, resultado, evidência, status); `delivery` (remetente/destino/manifesto/instrução); `audit_event` (acessos, aprovações, rejeições, falhas, revisões). Os detalhes devem ser confrontados com o SQLite existente antes de implementar; não criar banco paralelo sem análise.

**Fronteiras físicas:** o SQLite do COR-MAIL é serviço central com ACL, não repositório compartilhado de corpora. GitHub guarda código e registros autorizados, não contém automaticamente o banco COR-MAIL ou as mensagens privadas. Para anexos volumosos ou sensíveis, usar armazenamento permitido com referência, ACL, integridade e política de retenção, a definir.

## 9. RISCOS, DEPENDÊNCIAS E PROVAS DE ACEITE

**Riscos centrais:** seleção de plugin confundida com identidade de executor; token GitHub contornando Corvo; concessão “permanente” sem revogação; cópia de conteúdo privado para área compartilhada; SQLite sem ACL em endpoint; ID/sessão perdido entre chats; progresso numérico fingido sem persistência; entrega marcada ENVIADA sem confirmação; materiais anexos sem versão; múltiplas tarefas num mesmo chat tornando o número ambíguo.

**Critérios de aceite futuros**:
1. Alan lê somente sua área autorizada e a concessão continua entre sessões autenticadas até ser revogada; Lamport/Yann não conseguem acesso cruzado.
2. Mensagem privada Alan→Lamport é invisível a Yann; membros da atividade veem apenas materiais classificados/publicados para ela; revogação corta novos acessos.
3. Na etapa 0 o especialista publica **N e roteiro completo**; números `1..N` executam **uma única etapa** do `task_id` correto; saltos e duplicações são recusados sem perder progresso.
4. Um chat novo recupera checkpoints por ID e versões autorizadas, não inventa memória; mudança material gera nova versão, preservando original/hashes.
5. Responsável transporta apenas instrução pronta, e destinatário consegue recuperar pacote autorizado sem reescrita técnica; status distingue PREPARADO, ENVIADO, RECEBIDO, VALIDADO.
6. Operações GitHub só ocorrem com executor mediado pelo Corvo, autorização verificável e auditoria; caminho direto não pode contornar a política.
7. A falha de COR-MAIL/Corvo interrompe operações dependentes sem autorizar por conveniência; nenhum segredo vai ao GitHub de continuidade.
8. Revisão/entrega final cumpre critérios efetivos; contagem `N` não equivale a qualidade comprovada ou tempo garantido de raciocínio.

## 10. ESTADO ATUAL E FRONTEIRA COM O HISTÓRICO AUDITADO

**COMPROVADO EM REGISTROS ANTERIORES, NÃO NOVAMENTE AUDITADO NESTA PROPOSTA:** piloto Corvo Discord/SQLite com operações fictícias e parte da interface MCP local; Core instalado/autoteste offline, não fluxo GitHub real homologado. O COR-MAIL possui código analisado com Stage 05 sintético, guarda de autoridade produtiva e bloqueios B1–B5 ainda pendentes. Ler as evidências originais sem repetir auditorias por rotina.

**REGISTRADO AGORA COMO PROPOSTA:** três áreas individuais, autorização duradoura e revogável, COR-MAIL de chat privado/compartilhado, etapa zero, N sessões por `task_id`, linha do tempo e checkpoint, material versionado, pacote e instrução manual entre chats.

**NÃO REALIZADO:** ativação da persona por runtime autenticado, RAG isolado operacional, trabalho entre três plugins, banco/migração real, troca bilateral autenticada COR-MAIL, integração MCP GitHub protegida ponta a ponta, execução automática, envio efetivo de pacotes e homologação de sessão numérica.

**PRÓXIMA AÇÃO ÚNICA PARA ALAN NO DEVS:** **avaliar criticamente esta v0.2 candidata** como arquitetura de coordenação de três especialistas, confrontando com os registros de segurança existentes e especificando o menor contrato executável para **etapa zero → comando 1 → checkpoint → comando 2**, sem iniciar implementação até decisão expressa.

## 11. FONTES CANÔNICAS — NÃO FUNDIR PROPOSTA COM CHECKPOINT

- [v0.1/v0.1.1 no caminho histórico](PROPOSTA-ORQUESTRACAO-ALAN-LAMPORT-YANN-CORMAIL-CORVO-v0.1-2026-11-22.md)
- [Checkpoint auditado Corvo/COR-MAIL](../atividades/NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md)
- [COR-MAIL-01 — evidências e bloqueios](../atividades/COR-MAIL-01/ESTADO.md)
- [PILOTO-03C — Corvo, Discord, MCP e SQLite](../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md)
- [Arquitetura-base v1.0, não homologada](../arquitetura/ARQUITETURA-ESPACO-ESPECIALISTA-COR-MAIL-v1.0.md)

**Este documento é a proposta candidata de arquitetura e protocolo solicitada pelo responsável. Nenhuma gravação de proposta executa ou notifica qualquer plugin e nenhum checkpoint documental significa integração de sistemas.**
