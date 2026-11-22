# Arquitetura-base v1.0 — Espaço do especialista, COR-MAIL e Corvo Guardião

**Data:** 22/11/2026  
**Estado:** DESENHO REGISTRADO / IMPLEMENTAÇÃO PENDENTE / NÃO HOMOLOGADO  
**Destino:** engenharia do DEVS NEXO; não contém corpus, mensagens ou segredos.  
**Origem:** requisitos narrados pelo responsável nesta conversa, conciliados com os checkpoints `atividades/COR-MAIL-01/ESTADO.md` e `testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md`.

## 1. Objetivo e regra de permanência

Construir um ambiente lógico individual para cada especialista, comparável a uma sala de trabalho: conhecimento próprio (corpus, RAG e eventual fine-tune), caderno, rascunhos, agenda, materiais e ferramentas ("computador"), com acesso ao COR-MAIL e aos recursos de GitHub estritamente autorizados. O NEXO DEVS é o espaço de colaboração; não pode anular o isolamento individual. Não criar aplicação paralela do Estúdio.

Esta v1.0 é a referência de requisitos para as próximas etapas; **mudanças de arquitetura exigem decisão explícita do responsável**, nova revisão/ADR e registro de diferenças. Nenhum texto de arquitetura equivale à ativação técnica ou à prova de segurança.

## 2. Diagrama lógico

```mermaid
flowchart TB
    A["Ambiente Alan: RAG, caderno, agenda, ferramentas"]
    L["Ambiente Lamport: RAG, caderno, agenda, ferramentas"]
    CM["COR-MAIL único: autenticação, mensagens, threads, caixas e ACL"]
    PRIV["Caixas privadas por identidade"]
    COL["Caixas compartilhadas por assunto/equipe — NEXO DEVS"]
    CG["Corvo Guardião: política e executor GitHub"]
    GHN["GitHub: dev-continuidade — documentos compartilháveis"]
    GHA["GitHub: repositório isolado Alan"]
    GHL["GitHub: repositório isolado Lamport (futuro)"]
    A <--> CM
    L <--> CM
    CM --> PRIV
    CM --> COL
    A --> CG
    L --> CG
    CG --> GHN
    CG --> GHA
    CG --> GHL
```

**Interpretação obrigatória:** COR-MAIL é **um serviço central**, acessível a partir do espaço privado e do NEXO DEVS. Não duplicar o serviço ou o banco por pasta. Dentro do NEXO DEVS há **uma caixa lógica compartilhada** do COR-MAIL, por atividade, com seus participantes autorizados; dentro do ambiente individual há uma caixa lógica privada. O GitHub `dev-continuidade` pode guardar registros compartilháveis e referências a atividades, **não é o banco autoritativo das mensagens privadas**.

## 3. Estrutura conceitual do repositório individual

Para um repositório privado de Alan, quando disponibilizado/autorizado e após inventário de conteúdo existente:

```text
/
  identidade/           # documentação/versão da persona e proveniência, sem segredos
  conhecimento/
    corpus/             # fontes autorizadas e metadados de proveniência
    rag/                # manifestos e versões do índice; dados sensíveis não presumidos
    modelos/            # especificações de fine-tune e checkpoints permitidos
  materiais/
    caderno/            # notas persistentes autorizadas
    agenda/             # planos e compromissos autorizados
    rascunhos/          # artefatos ainda não publicados
  trabalho/
    projetos/           # planos técnicos, código e artefatos sujeitos a controle de versão
    tarefas/            # etapas, pendências e entregas
  integracoes/
    cor-mail/           # contrato e configuração NÃO secreta do cliente COR-MAIL
    corvo/              # contrato e permissões declarativas NÃO secretas
  continuidade/         # checkpoint único do especialista
```

Pastas acima **não foram criadas neste registro**. O "computador" é um ambiente de ferramentas/execução autenticado vinculado ao especialista; **não é um diretório que por si só executa programas**. Agenda, tarefas automáticas e computador remoto só existirão após integração e autorização específicas. Dados locais sensíveis ou bancos volumosos podem exigir armazenamento fora do GitHub, mantendo no repositório apenas manifestos e referências.

## 4. Modelo de caixas do COR-MAIL

- `private/<principal_id>`: mensagens individuais recebidas, enviadas e threads privadas; só sujeitos autorizados conseguem ler. Um destinatário de outro projeto (por exemplo, Frank no Estúdio) depende de ponte e política entre projetos ainda não implementadas.
- `shared/nexo-devs/<activity_id>`: caixa compartilhada de uma atividade do NEXO DEVS; **pertencer ao NEXO não basta**: leitores, remetentes e participantes são concedidos por atividade. Respostas ficam na mesma thread; trabalho pode passar de etapa entre participantes com eventos de atribuição, sem liberar automaticamente mensagens privadas anteriores.
- Mensagem registrada uma vez no serviço durável (SQLite autoritativo), com ID, assunto, thread, remetente autenticado, participantes, ACL, status e eventos. Interfaces privadas/compartilhadas são **visões controladas dos mesmos dados**, não cópias soltas em repositórios.
- Publicar decisão ou resumo no GitHub compartilhado requer classificação, autorização de divulgação e operação específica pelo Corvo. **Não colocar mensagens privadas, credenciais, tokens, chaves, sessões, banco COR-MAIL ou logs sensíveis no GitHub.**
- Assinaturas Ed25519 protegem autoria/integridade; **não substituem criptografia de confidencialidade**, custódia de chaves, transporte seguro e ACL. Medidas específicas exigem decisão e validação.

## 5. Política do Corvo para repositórios

1. Identidade do solicitante deve ser autenticada por fonte tecnicamente verificável e vinculada a uma autorização; exibir/selecionar persona no ChatGPT não é prova de identidade.
2. Leitura da área privada **da própria identidade autorizada**: permitida sem nova confirmação humana a cada consulta, enquanto válida, revogável e auditada; o Corvo continua verificando toda requisição.
3. Acesso ao repositório privado de outro especialista: negar por padrão, inclusive em falhas e indisponibilidade. Acesso excepcional requer regra explícita, limitada e rastreável.
4. Criar/alterar/apagar arquivos, criar pastas, mudar ACL, publicar dados em área compartilhada ou ampliar escopo: inicialmente pedir autorização humana no Discord para o efeito específico; futuras concessões de gravação rotineira exigem política separada.
5. Tokens GitHub ficam somente no executor protegido, sob escopo mínimo por repositório. Nenhum especialista, COR-MAIL ou cliente recebe token compartilhado de amplo escopo. Bloquear caminhos diretos ao conector GitHub que contornem o Corvo.
6. Repo privado separado por especialista é a proteção GitHub recomendada. Pastas dentro de um mesmo repositório não fornecem ACL nativa de leitura independente.

## 6. Responsabilidades sem sobreposição

| Elemento | Responsabilidade |
| --- | --- |
| COR-MAIL | Serviço único de mensagens; caixas privadas e compartilhadas; identidade de comunicação; participantes, threads, ACL, auditoria e persistência |
| NEXO DEVS | Espaço compartilhado de desenvolvimento e uma caixa lógica compartilhada no COR-MAIL; GitHub `gomesblack/dev-continuidade` somente para continuidade e conteúdos aprovados |
| Ambiente de Alan | Conhecimento e materiais privados; cliente COR-MAIL; ferramentas e agenda, conforme habilitação |
| Corvo Guardião | Autorização e auditoria de acesso GitHub; leitura pré-autorizada e escrita sob controle; executor de credenciais restritas |
| Responsável | Aprova novos escopos, escritas, publicações, exceções e revisões de arquitetura |

## 7. Estado observado e limites

- `gomesblack/dev-continuidade`: repositório privado de continuidade, com índice e registro do COR-MAIL; não é caixa de mensagens operacionais.
- Alan isolado: existência relatada no histórico (`gomesblack/alan-estudio-isolado`), mas não acessível pela instalação GitHub compartilhada atual; **não pressupor que precisa ser recriado**, inventariar primeiro.
- COR-MAIL-01: código local e testes parciais documentados, autoridade de produção bloqueada; comunicação bilateral autenticada entre plugins reais e persistência integral ainda NÃO HOMOLOGADAS.
- Corvo: fluxo DM/Discord e SQLite do piloto parcialmente validados; OAuth/MCP, autenticação vinculada ao executor e operação GitHub fim a fim pendentes. O Gateway atual pede aprovação por operação; leitura pré-autorizada ainda é regra **a implementar**, não comportamento existente.
- Nada neste documento ativa servidor, COR-MAIL, ferramentas do especialista, computador virtual ou permissões de repositório.

## 8. Critérios de aceite e sequência de implementação

**Provas exigidas:** identidade A lê apenas seu próprio repositório sem prompts repetidos; identidade B não lê A; revogação de A corta o acesso; escrita exige aprovação exata e audita resultado; mensagem privada A→B e resposta na mesma thread passam pelo COR-MAIL com persistência após reinício; terceiro não lê; caixa compartilhada só é legível aos membros autorizados; publicação no NEXO nunca revela mensagem privada; conectores diretos não burlam o Corvo.

**Ordem lógica:** (a) reconciliar identidade e permissão do Corvo; (b) confirmar o COR-MAIL existente e fechar pendências B1–B5; (c) conectar clientes dos ambientes privados e caixa compartilhada NEXO; (d) só então criar/conectar recursos adicionais e validar fluxo real. Toda alteração produtiva exige autorização e recuperação.

**Próxima ação única:** inventário somente de leitura do ambiente/repositório individual de Alan e dos vínculos de identidade disponíveis; preservar arquivos existentes. No Ubuntu, um comando por rodada após explicar finalidade e riscos. Sem alterações nesta etapa.

## 9. Controle de mudança

- Versão-base: `v1.0`, desenho de requisitos. Futuras alterações: revisão `v1.1` ou ADR vinculado, detalhando motivo, efeito sobre ACL/dados, reversão e aprovação do responsável.
- Esta revisão preserva a prioridade registrada de PILOTO-03C e não declara ativação do COR-MAIL.
