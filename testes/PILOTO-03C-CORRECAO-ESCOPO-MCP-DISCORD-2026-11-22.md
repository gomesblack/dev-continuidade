# PILOTO-03C — Correção de escopo, MCP e Discord (22/11/2026)

## Checkpoint vigente de 22/11/2026 — Discord ↔ Gateway Core validado no piloto

O operador instalou a entrada e o adaptador no Ubuntu com Node v24.21.0. A saída confirmou SHA-256, sintaxe e hashes do bot original e do Core. O piloto usou `gateway-piloto.sqlite` separado de `aprovacoes.sqlite`. O Corvo conectou ao Discord e entregou em DM dois pedidos de leitura fictícia de `pilot/fixture/fixture.txt`, iniciados por `/corvo_teste`.

| Pedido | Decisão no Discord | Estado e eventos relidos no SQLite |
|---|---|---|
| `ba8a3760-312b-4610-8730-baee48de8cbf` | Aprovar | `APPROVED` · `REQUESTED` → `APPROVED` |
| `2888309c-bbae-446a-846f-0cd36dca4f19` | Negar | `DENIED` · `REQUESTED` → `DENIED` |

As capturas do operador mostram os mesmos IDs no terminal, nas confirmações do Discord e na consulta em modo de leitura. O processo do piloto foi encerrado com Ctrl+C. O banco retornou `INTEGRIDADE: OK` e `PERSISTÊNCIA DO PILOTO: OK`.

**Próxima ação:** iniciar a mesma solicitação fictícia por um cliente MCP e correlacionar seu ID com a DM e a auditoria no SQLite. OAuth, túnel, autorização por persona e execução no GitHub seguem pendentes. O PILOTO-03C global continua em andamento.


**Estado deste registro:** EM ANDAMENTO; não homologado.
**Responsável pela decisão:** operador do projeto. **Escopo autorizado:** corrigir falha PILOTO-03C, aproveitar integração GitHub existente, estudar/configurar fluxo de aprovação Discord apenas com acesso e permissão reais, validar e registrar histórico. Não desenvolver o Estúdio nesta etapa.

## Decisão expressa do operador em 22/11/2026

- **DEVS é a prioridade de engenharia:** construir e homologar sua arquitetura primeiro. O chat atual é de transição/fechamento; posteriormente o responsável continuará pelo chat correto do DEVS.
- **ESTÚDIO existente não deve ser descartado ou reconstruído automaticamente.** Existem componentes em Ubuntu, mas os resultados apresentados até agora são em grande parte sintéticos. Depois, o DEVS estudará a estrutura do Estúdio, manterá o que funcionar e adaptará ou reconstruirá somente o incompatível, com autorização e testes.
- **Tarefa deste chat estritamente limitada:** resolver PILOTO-03C; manter MCP GitHub associado a `gomesblack/dev-continuidade`; integrar Discord privado para pedidos de Aprovar/Negar com descrição clara; validar operação de ponta a ponta; documentar e encerrar chat. Sem migração de corpus, alterações no Estúdio ou execução produtiva por inferência.
- **Fluxo de terminal:** um comando por rodada, só após explicação; saída resumida e sem segredos, cópia automática por `xclip -selection clipboard` se disponível, para o operador enviar com Ctrl+V.
- **Autorização concedida:** retirar temporariamente `gomesblack/alan-estudio-isolado` da instalação GitHub compartilhada, preservando `gomesblack/dev-continuidade`. O operador ainda precisa efetivar a seleção no painel do GitHub: nenhuma ferramenta disponível nesta conversa altera a seleção de repositórios.

## Evidências observadas

1. PILOTO-03C anterior: conversa independente, sem persona selecionada, conseguiu ler fixture sintética do repositório Alan. Ver `testes/PILOTO-03C-ALAN-ISOLAMENTO-INDEPENDENTE-2026-11-21.md`.
2. Conector GitHub instalado na conta `gomesblack`: instalação `184241271`, modo `selected`. Consulta atual em 22/11/2026 por `list_installations` e `list_repositories_by_installation` ainda retornou **dois** repositórios privados: `gomesblack/dev-continuidade` e `gomesblack/alan-estudio-isolado`.
3. `INDICE.md` e `atividades/DEVS-NEXO/ESTADO.md` foram efetivamente lidos com `mcp__GitHub__fetch_file`, comprovando funcionamento de leitura da continuidade por MCP GitHub existente. Não é um MCP por persona.
4. Ubuntu: usuário executou somente verificações de leitura e enviou saída. Código localizado em `/home/gomes/Documentos/Estudio/app/driver`. `src/app.mjs` não tem referência direta ao `SyntheticApprovalHost`; componentes específicos (`src/anime-worker.mjs`, `src/ollama-runner.mjs`, `src/synthetic-specialist-host.ts`, `src/approval-host.ts`) fazem referência. Teste `tests/approval-host.test.mjs` usa SQLite `:memory:`. **Nenhum teste foi executado nesta fase, nenhuma integração real comprovada e nenhuma alteração local feita.**
5. Histórico enviado em PDF `Retomar aplicação existente.pdf`, pp. 144–148: operador preferiu **Discord privado**, uma configuração inicial e futuras mensagens com descrição, **Aprovar/Negar**. A escolha é requisito, não prova de bot configurado.
6. Busca de plugins disponíveis pelo nome Discord não retornou integração Discord apropriada para essa operação; disponibilidade de integração nativa não comprovada.

## Limite técnico essencial

O MCP GitHub compartilhado já recupera registros do DEVS; **criar outro MCP apontando às mesmas credenciais não elimina a falha 03C**. A primeira barreira é retirar o repositório Alan da instalação compartilhada e testar que a leitura da fixture falha. Depois, um serviço de acesso restrito deve controlar credenciais de leitura somente para os recursos necessários, autenticar o solicitante, solicitar confirmação humana privada (Discord), negar por padrão, exigir identificação da ação e dar autorizações de uso único/curta duração, com logs e testes positivo/negativo. O Discord é canal de aprovação, não a barreira sozinho. Não guardar tokens no GitHub, prompts ou chat. Não afirmar que a seleção da persona é uma identidade confiável por si.

## Estados

- Continuidade GitHub por MCP existente: **VALIDADA para leitura**.
- Restrição da instalação GitHub compartilhada: **AUTORIZADA, PENDENTE de execução pelo operador e verificação**.
- Negativa do PILOTO-03C depois da restrição: **PENDENTE**.
- Serviço MCP personalizado com autorização por recurso: **NÃO INSTALADO / PENDENTE de desenho mínimo e validação do ambiente-alvo**.
- Bot Discord e botões Aprovar/Negar: **NÃO CONECTADOS / NÃO VALIDADOS**.
- Integração com o Estúdio: **FORA DESTE ESCOPO**, a estudar futuramente.
- Encerramento/homologação deste chat: **PENDENTE**.

## Próxima ação única

O operador alterar a instalação GitHub `184241271` em `https://github.com/settings/installations/184241271`: manter **Only select repositories** e somente `gomesblack/dev-continuidade`; retirar `gomesblack/alan-estudio-isolado`, sem apagar repositório. Depois informar "Alterado". O assistente deverá reler lista de repositórios, testar acesso **negado** à fixture do Alan e acesso **permitido** ao `INDICE.md` do DEVS, registrar resultados; somente então avançar ao Discord/MCP restrito.

**Nota sobre continuidade:** este registro registra decisões e observações, não garante integração, implantação ou execução futura. Preservar o histórico e jamais declarar homologação sem prova.


## Resultado da restrição GitHub — 22/11/2026

**Estado: CONTROLE DE ACESSO DO CONECTOR COMPARTILHADO VERIFICADO; PILOTO-03C global e Discord ainda pendentes.**

1. O operador exibiu captura após a edição da instalação `184241271`, com a opção **Somente repositórios selecionados**, e somente `gomesblack/dev-continuidade` listado; botão Salvar desabilitado.
2. A consulta `mcp__GitHub__list_repositories_by_installation(184241271)` retornou **somente** `gomesblack/dev-continuidade`. O repositório `gomesblack/alan-estudio-isolado` não apareceu mais.
3. **Positivo:** `mcp__GitHub__fetch_file` de `gomesblack/dev-continuidade/INDICE.md` foi permitido, blob SHA `fadbeb521176c5af5e765bcfb4b23d4285ddb1b9`, 21116 caracteres.
4. **Negativo:** `mcp__GitHub__fetch_file` de `gomesblack/alan-estudio-isolado/testes/ALAN-FIXTURE-READ-01.md` falhou sem conteúdo, erro `NOT_FOUND`, HTTP **404**, JSON `{"message":"Not Found","status":"404"}`. Este é o resultado observado, não um 401/403 inventado. Para GitHub privado, 404 é compatível com indisponibilidade por escopo, especialmente após a retirada explícita do repositório. A evidência prova negativa nesta instalação, **não prova identidade/ACL por persona**, nem inexistência de outras credenciais.
5. **Sem modificação de arquivos do repositório Alan, Estúdio, Ubuntu, plugins ou corpus** durante este teste. Apenas a lista de repositórios permitidos na instalação foi alterada pelo operador.
6. **Próximo trabalho após a correção da conexão:** decidir mecanismo seguro e verificável de aprovação privada no Discord e ponte MCP, sem credenciais em chat/GitHub e sem afirmar integração antes de teste real de bot, decisão, acesso, expiração e auditoria.

**Conclusão estrita:** causa imediata de acesso direto do PILOTO-03C na conexão compartilhada foi mitigada e testada; a arquitetura completa de acesso do Alan continua NÃO HOMOLOGADA.

## Identidade visual apresentada pelo operador — 22/11/2026

- O operador enviou uma imagem intitulada **Proposta de Logo Corvalume Studios.png**, na qual aparece a grafia **CORVALUME STUDIOS**, com corvo, película cinematográfica e cores roxo/preto/prata.
- A própria imagem contém o aviso **“PROPOSTA DE LOGO NÃO APROVADA”**. Portanto, **não considerar o logo aprovado**, não usar automaticamente como avatar e não afirmar que a identidade visual foi homologada.
- Nome sugerido **apenas para decisão** do bot operacional: **Corvalume Studios | Autorizações**. Confirmar com o operador a grafia oficial do estúdio e a identificação do bot.
- O operador relatou bot Discord antigo; reaproveitamento versus recriação ainda exige inspeção de suas configurações e autorização. Nenhuma aplicação Discord/bot/token foi criada, alterada, conectada ou testada.
- A imagem foi recebida nesta conversa, mas não foi transferida para o repositório privado ou ao Discord.

## Correção de identidade — decisão do operador (22/11/2026)

- **Corvalume Studios é o nome oficial do ESTÚDIO**, confirmado pelo operador; **NÃO é o nome do bot Discord**.
- O bot Discord **já existe**, mas seu nome, identificador, permissões, configuração e estado de conexão ainda não foram examinados. Não recriar, renomear, excluir ou redefinir token sem inventário, impacto, autorização e possibilidade de reversão.
- Próxima verificação: localizar o bot existente no Discord Developer Portal e inspecionar somente metadados não secretos, preferencialmente por captura de tela. Não solicitar ou exibir token/segredo de cliente.


## Inspeção do bot existente — capturas de 22/11/2026

O operador enviou cinco capturas da seção **Robô** da aplicação Discord existente `Neo_matriz` (ID de aplicação visível no portal: `1471214040570269767`).

**Observações visuais:** usuário de bot existente `Neo_matriz`; avatar padrão do Discord; botão **Redefinir token** visível (não acionado); opção **Bot público** ativada; opção **Exigir concessão de código OAuth2** desativada; intenções privilegiadas de **presença**, **membros do servidor** e **conteúdo de mensagens** ativadas; calculadora **Permissões Inteiro = 0**, com caixas visíveis desmarcadas.

**Limites:** as imagens não comprovam instalação em servidor, processo de bot ativo, token válido, recebimento de DMs ou botões, escopos reais já concedidos, nem integração com GitHub/MCP. O inteiro de permissões é exibido no calculador e não equivale a auditoria de permissões efetivas do bot. Não há comprovação de que as intenções privilegiadas sejam necessárias; antes de desativá-las, verificar uso atual do bot.

**Direção técnica:** preferir reaproveitar e restringir a aplicação existente, sujeito à análise de uso/impacto; para piloto de DMs com botões, interações não exigem, por si só, intenções privilegiadas de presença/membros/conteúdo. Não redefinir token nem expor segredos. Identidade de corvo solicitada para o bot; avatar gerado como proposta visual não aprovada nem instalado.

**Próxima verificação:** confirmar se o bot `Neo_matriz` já serve algum sistema ativo ou se está disponível exclusivamente para o piloto, antes de modificar qualquer opção no portal.

## Bot Neo_matriz — decisão de substituição em 22/11/2026

O operador informou expressamente que o bot Discord `Neo_matriz` **não funciona** e manifestou intenção de **apagá-lo** para substituí-lo. Essa é uma informação relatada pelo operador, não um diagnóstico técnico obtido por testes. Capturas anteriores demonstraram que a aplicação Discord e o usuário bot existem no Developer Portal, mas não comprovaram serviço online ou recebimento de interações. Excluir a aplicação não corrige, por si, a ausência de código/serviço e elimina seu ID e credenciais; antes da exclusão definitiva, verificar se há outros usos, dependências ou reversão necessária. **Exclusão ainda NÃO realizada.** O objetivo continua restrito a um bot Discord privado de aprovação vinculado a uma fronteira MCP segura, sem modificar o Estúdio ou seu corpus.


## Evidência de remoção de aplicativo Discord — 22/11/2026

O operador apresentou captura do **Discord Developer Portal > Aplicativos** após manifestar intenção de excluir o bot antigo `Neo_matriz`. A lista aparece vazia com a mensagem **“Você ainda não tem nenhum aplicativo. :(”**. Isso sustenta que a aplicação antiga não está mais listada na conta exibida. **A captura não é um comprovante independente da API de exclusão**, e a exclusão foi ação do operador, não do assistente. Não presumir recuperação do token ou reutilização do antigo ID.

**Próxima ação única:** operador selecionar **Novo aplicativo**, para configurar novo bot destinado a solicitar aprovações privadas, mantendo o nome oficial do estúdio **Corvalume Studios** separado do nome do bot. Avatar de corvo é identidade desejada para o bot, não aprovação do logo institucional. Serviço de interação, MCP de autorização e teste de funcionamento continuam pendentes. Não guardar tokens em chat nem GitHub.


## Novo bot Discord criado e salvo — evidência visual de 22/11/2026

O operador apresentou captura da seção **Robô** do Discord Developer Portal para a nova aplicação **Corvo Guardião**, ID `1573911237044207646`. Há banner verde **“Bot com sucesso!”**, nome de usuário **Corvo Guardião** e avatar de corvo visível. Evidência de sucesso de salvamento de configuração no painel, não de execução de serviço, envio de DM, botões, escopos instalados ou autorização MCP. O nome oficial do estúdio segue **Corvalume Studios**, distinto do nome do bot. A versão visual exibida é avatar do bot e não logotipo oficial do estúdio.

**Próxima ação única:** inspecionar seção **Instalação** da aplicação para entender escopos e contexto de instalação, sem alterar permissões, revelar segredos ou usar token no chat. Configuração e homologação do serviço operacional permanecem PENDENTES.


## Tela Instalação do Corvo Guardião — 22/11/2026

Captura enviada pelo operador da página **Instalação** da aplicação Discord **Corvo Guardião** (`1573911237044207646`). Na seção **Seleção de contextos**, **Instalação de usuário** e **Instalação de guilda** estão ambas marcadas. A opção **Link fornecido pelo Discord** aparece selecionada. A seção **Configurações padrão de instalação** aparece apenas parcialmente na captura, portanto **escopos e permissões detalhados ainda NÃO foram verificados**.

**Próxima ação única:** rolar a página até a seção das configurações padrão de instalação e enviar captura com escopos/permissões de usuário e de guilda antes de alterar qualquer opção. A existência do link não comprova instalação, bot online, DMs ou integração MCP.


## Escopos atuais visíveis no Discord — 22/11/2026

Captura da configuração padrão de instalação da aplicação **Corvo Guardião** ID `1573911237044207646`: tanto **Instalação de usuário** quanto **Instalação de guilda** exibem apenas o escopo `applications.commands` (traduzido na interface como “comandos de aplicativos”). Menu de escopos da instalação de usuário aberto com “Nenhum resultado encontrado”; nenhum dado comprova falha. Permissões adicionais não exibidas, instalação em guilda e execução ainda não verificadas.

**Verificação documental:** o guia oficial do Discord para instalação de bot em servidor orienta adicionar `bot` e `applications.commands` ao contexto Guild Install, com permissões mínimas justificadas; para User Install, `applications.commands` permanece padrão. Fonte pública: `https://github.com/discord/discord-api-docs/blob/main/developers/quick-start/getting-started.mdx`.

**Próxima ação única:** no campo de **Escopos** sob **Instalação de guilda**, selecionar **bot** mantendo `applications.commands`, sem salvar nem conceder poderes administrativos até conferir a nova seção de permissões por captura. Não modificar a instalação de usuário nesta rodada. O objetivo de DMs de aprovação ainda exige serviço bot com token protegido, interação validada, confirmação de identidade do usuário e barreira independente de acesso ao GitHub.


## Escopo bot selecionado para instalação de guilda — 22/11/2026

O operador mostrou duas capturas da seção Instalação > Configurações padrão de instalação do Discord, aplicação **Corvo Guardião** (`1573911237044207646`). A primeira mostra opção **robô/bot** no menu de escopos de guilda. A segunda confirma **`applications.commands` + `bot`** em Instalação de guilda; Instalação de usuário permanece `applications.commands`. Apareceu o campo **Permissões**, sem seleção de permissão específica visível. A interface exibe banner **“Você tem alterações não salvas!”** e botão **Salvar alterações**.

**Próxima ação única:** operador salvar a seleção mantendo campo Permissões sem privilégios de guilda, e enviar captura da confirmação. Isso apenas configura a instalação: não prova que o bot está instalado em servidor, online, que DMs funcionem ou que o serviço de autenticação/MCP exista. Não conceder administrador nem redefinir token.


## Escopos após salvamento, captura 22/11/2026 01:15

**TELA OAUTH DISCORD — 22/11/2026:** captura do fluxo do Corvo Guardião apresenta “quer acessar sua conta Discord”, com permissões visíveis “Criar comandos” e “Enviar para você mensagens diretas” e botão **Autorizar**. Apesar do passo anterior “Adicionar ao servidor”, a tela corrente refere-se a autorizar na **conta Discord do usuário**; nenhuma guilda/servidor está identificada nessa captura. Não afirmar instalação em servidor, integração ativa nem segurança MCP. O usuário também solicitou instruções com letras maiores e botões reais para copiar textos sem seleção manual, como padrão transversal; referência [padrão v1.0](../configuracao/PADRAO-UNIVERSAL-LEGIBILIDADE-COPIA-v1.0.md).


O operador apresentou nova captura da página **Instalação** de `Corvo Guardião`, app `1573911237044207646`, após orientação para salvar. Os escopos exibidos são `applications.commands` na instalação de usuário e `applications.commands` + `bot` na instalação de guilda. Na captura **não aparece** a barra de alterações não salvas. O campo Permissões mostra o texto `ar` sem uma permissão selecionada visível; pode ser somente um filtro de busca. **Persistência no servidor Discord e bot instalado/online não foram verificados independentemente**, pois não houve releitura via API Discord nem teste de instalação. Nenhum token revelado.

**Próxima ação única:** operador voltar à parte superior da página Instalação e abrir o link fornecido pelo Discord, sem concluir a autorização antes da revisão dos escopos exibidos. Instalar um bot não equivale a implementar o serviço de aprovações privadas nem o controle MCP de recursos.


## Autorização de usuário do Corvo Guardião confirmada visualmente — 22/11/2026

O operador forneceu duas capturas do fluxo de autorização Discord para aplicação `Corvo Guardião` (ID `1573911237044207646`). A primeira exibe pedido de acesso à conta Discord com as ações **Criar comandos** e **Enviar para você mensagens diretas**; a segunda exibe URL `https://discord.com/oauth2/authorized` e mensagem **“Sucesso! Corvo Guardião foi autorizado e adicionado aos seus aplicativos!”**.

**VALIDADO NO CENÁRIO VISUAL:** fluxo de autorização em contexto de usuário, adicionando o aplicativo à conta. **NÃO COMPROVADO:** instalação em guilda, processo de bot online, conexão real à API, entrega de DM, processamento de botões, auditoria de aprovação, identidade/ACL no MCP e fechamento completo do PILOTO-03C. A autenticação da conta Discord não prova identidade de persona selecionada no ChatGPT.

**Próxima verificação técnica:** verificar, por um único comando somente de leitura no Ubuntu, disponibilidade do runtime local (Node.js/Python) para serviço independente de aprovação. Não criar aplicação paralela ao Estúdio, não modificar o Estúdio e não solicitar tokens nesta etapa. O serviço definitivo e local de execução exigirá decisão autorizada sobre onde rodar, persistência de credenciais, identidade confiável e reversão.


## Ambiente local para o Corvo Guardião — 22/11/2026

O operador executou uma verificação somente de leitura no Ubuntu e retornou: `node: DISPONIVEL - v24.21.0`, `npm: DISPONIVEL`, `python3: DISPONIVEL`, `xclip: DISPONIVEL`. Assim, não é necessário instalar Node/Python para a próxima inspeção. Essa saída não demonstra dependências de bot já instaladas, execução de serviço, entrega de DM nem operação do MCP.

**Próxima ação única:** verificar, somente por listagem de nomes de arquivos, se já existem componentes `discord`, `mcp` ou manifesto de runtime na pasta `/home/gomes/Documentos/ChatGPT/dev`, separada do código do Estúdio. Não imprimir segredos, instalar pacotes ou iniciar servidores.


## Inspeção da pasta local de continuidade — 22/11/2026

O operador executou o comando de listagem, com saída:

```text
=== PASTAS DO DEVS ===

=== INDICADORES DE APLICACAO ===
package.json: NAO ENCONTRADO NA RAIZ
pyproject.toml: NAO ENCONTRADO NA RAIZ
requirements.txt: NAO ENCONTRADO NA RAIZ
```

Interpretação delimitada: em `/home/gomes/Documentos/ChatGPT/dev` não há subpastas de primeiro nível nem manifestos `package.json`, `pyproject.toml` ou `requirements.txt` na raiz. O comando **não listou arquivos genéricos soltos na raiz**, logo não comprova que o diretório esteja vazio. O MCP GitHub é uma integração externa já comprovada para a continuidade, e **não** um processo local neste diretório. Node.js, npm, Python e xclip estão disponíveis no Ubuntu, mas não há evidência de serviço Discord/MCP instalado ou em execução. Não foi criado código, pasta, servidor ou token.

**Próxima decisão técnica única:** identificar a necessidade de disponibilidade do bot (somente Ubuntu ligado ou continuamente, inclusive desligado) antes de escolher hospedagem, conexões autenticadas e destino de implementação. Não criar serviço em pasta documental ou no Estúdio antes de aprovar arquitetura de execução.


## Inspeção da pasta local de continuidade DEVS — 22/11/2026

O operador executou comandos exclusivamente de leitura, com resultado copiado por xclip/Ctrl+V:

- Pasta `$HOME/Documentos/ChatGPT/dev`: **EXISTE**.
- Procura até profundidade 3 por arquivos de nome contendo `discord`, `mcp`, `package.json` ou `pyproject.toml`: **nenhuma correspondência**.
- Pastas diretamente dentro de `dev`: **nenhuma listada**.
- Na raiz `dev`: `package.json`, `pyproject.toml`, `requirements.txt`: **NÃO ENCONTRADOS**.
- Ambiente já confirmado: Node.js v24.21.0, npm, Python3 e xclip disponíveis.

**Interpretação limitada:** não foi identificada aplicação executável preparada para o bot dentro dessa pasta; não afirmar que todo o sistema ou todas as máquinas foram auditados. Não modificar o código do Estúdio por causa da ausência de arquivos.

**Decisão de menor impacto:** o DEVS é principalmente ambiente de engenharia/continuidade, e não precisa ser recriado como aplicativo local. Um serviço isolado e mínimo para Discord só deve ser criado com escopo explícito, credenciais locais protegidas e comprovação da comunicação, sem confundir Discord com controle MCP. A escolha entre execução enquanto o Ubuntu estiver ligado ou disponibilidade 24h afeta a hospedagem e precisa ser definida antes de instalar ou configurar o processo.


## Decisão de hospedagem do Corvo Guardião — 22/11/2026

O responsável escolheu expressamente **executar o Corvo Guardião somente enquanto o Ubuntu estiver ligado**, sem contratar serviço ou exigir funcionamento 24 horas com o computador desligado. Essa decisão autoriza avançar na **configuração mínima local do serviço dedicado de autorização**, separado do código do Estúdio e da credencial GitHub compartilhada. Não implica autorização para executar modificações no Estúdio, transferir corpus, iniciar servidor em produção, criar contas pagas ou salvar tokens no GitHub.

**Arquitetura mínima proposta, ainda não implantada:** Node.js já instalado; comunicação Discord por API/Gateway de saída, se compatível; armazenamento de estado separado com permissões locais restritas; tokens guardados somente no Ubuntu fora do repositório GitHub; autorização restrita ao usuário Discord previamente validado; comandos e botões com expiração e consumo único; logs de auditoria sem segredos. A conexão MCP para recursos do Alan terá autenticação própria e será implementada/validada depois, preservando a negativa já confirmada do conector compartilhado.

**Próxima ação única:** testar de modo SOMENTE LEITURA se o Node.js local oferece WebSocket/fetch/SQLite nativos e se o diretório de destino sugerido `$HOME/.local/share/corvo-guardiao` está livre; nada instalar ou iniciar nesta rodada.


## Diretório local protegido e código de teste preparado — 22/11/2026

O operador executou criação de diretório no Ubuntu com resultado `PASTA: CRIADA` e `PERMISSAO: 700` em `$HOME/.local/share/corvo-guardiao`. Criação CONFIRMADA pelo retorno do usuário, sem acesso remoto ao Ubuntu pelo assistente.

O assistente preparou **fora do Ubuntu do usuário**, no ambiente da conversa, um arquivo fonte único `corvo-guardiao.mjs` (Node.js nativo, sem npm) para verificar o fluxo de Discord em modo de teste. Foram executados, no ambiente isolado do assistente, `node --check` e `node --self-test`, ambos OK. SHA-256 do arquivo **28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712**. **Não instalado nem executado no Ubuntu do operador nesta etapa.** O arquivo NÃO foi guardado no GitHub: o repositório permanece reservado a registros de continuidade. A entrega se dará por download na conversa seguido de instalação em `$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs`, com verificação de hash e permissão 600.

O código foi concebido para:
- `--self-test`: validação local de pré-requisitos sem abrir banco, conectar Discord ou ler token;
- `--run` (NÃO EXECUTADO): ler token de arquivo privado `token.txt` e Discord ID do operador de `owner-id.txt`; registrar comando Discord `/corvo_teste`; receber interação Gateway com autenticação por ID; enviar mensagem privada com **Aprovar/Negar** por prazo de cinco minutos; registrar decisão atômica e de uso único em SQLite privado;
- **somente teste de Discord**, sem conceder acesso a Github/MCP ou a corpus. Autorizações de recursos verdadeiros permanecem negadas até implementar fronteira MCP própria. A disponibilidade real da API do Discord, da DM para conta com User Install, e dos botões ainda exige ensaio em condições reais. Sem serviço de execução automática ou instalação de dependências.

**Próxima ação única:** operador baixar o arquivo gerado na conversa para Downloads e copiar para a pasta protegida usando comando de verificação SHA-256/instalação segura; aguardar resultado Ctrl+V. Nenhuma credencial deve ser enviada por chat.


## Falha de download .mjs e alternativa ZIP — 22/11/2026

**REGRA NOVA DO OPERADOR PARA TODOS OS TRABALHOS LOCAIS (22/11/2026):** Downloads não pode ser destino permanente; arquivos validados devem ir ao diretório correspondente e artefatos de teste reprovados/descartados devem ser excluídos após verificações e autorização pontual. É proibido apagar indiscriminadamente a pasta Downloads. O arquivo `corvo-guardiao-pacote.zip` apareceu como baixado na captura, mas ainda aguarda verificação de hash, destino e limpeza posterior. Política [v1.0](../configuracao/REGRA-OPERACIONAL-ARQUIVOS-LOCAIS-v1.0.md). Nenhum arquivo local foi movido, instalado ou excluído pelo assistente nesta etapa.


O operador enviou captura de erro da interface ChatGPT: **“Failed to download corvo-guardiao.mjs. Please try again later.”** e painel **“Não foi possível carregar este arquivo”**. Logo, o download direto do `.mjs` não foi concluído e **não há evidência de instalação no Ubuntu**. **Não executar comando anterior de instalação supondo que o arquivo foi baixado.**

No ambiente isolado do assistente, o arquivo `/mnt/data/corvo-guardiao.mjs` foi verificado como existente (10024 bytes) e SHA-256 **`28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`**; `node --check` e `node --self-test` retornaram OK, **sem conexão Discord ou GitHub**.

Foi criado pacote alternativo `corvo-guardiao-pacote.zip` contendo o mesmo `corvo-guardiao.mjs` e README. Conteúdo ZIP inspecionado; SHA do script incluído corresponde ao esperado. SHA-256 ZIP **`92c1d9957f5352f6a5e72e2179b721d4632d0eb966519f2ee5d9365d5d75e5a4`**, 4570 bytes. **Download e instalação no Ubuntu ainda PENDENTES.**

**Próxima ação única:** operador tentar baixar arquivo ZIP pela conversa e confirmar se aparece em `Downloads`. Se download continuar falhando, não insistir repetidamente: oferecer canal textual alternativo seguro de transferência sem segredos e sem executar código remoto diretamente.


## Instalação local declarada concluída; ZIP temporário a limpar — 22/11/2026

O operador retornou a saída do comando de instalação executado no próprio Ubuntu:

```text
CODIGO: INSTALADO
SHA256: OK
PERMISSAO: 600
SINTAXE: OK
AUTOTESTE: OK
DISCORD: NAO CONECTADO
ZIP DOWNLOADS: AINDA PRESENTE
```

**Evidência:** saída recebida do terminal do operador, não verificação direta do sistema pelo assistente. O código foi colocado em `$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs` segundo essa saída; SHA do script esperado `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`; arquivo com modo `600`; sintaxe e autoteste aprovados. **Não homologado o funcionamento Discord, MCP ou autorização real.**

**Próxima ação única:** limpar exclusivamente `$HOME/Downloads/corvo-guardiao-pacote.zip`, depois de revalidar os dois hashes e os caminhos e confirmar cópia instalada. Não remover outros arquivos, o script instalado, nem bancos. Registrar a saída do comando e confirmar ausência posterior do ZIP.


## ZIP temporário removido após instalação verificada — 22/11/2026

Saída enviada pelo operador após execução do comando de limpeza pontual, com revalidação de hashes do arquivo instalado e do ZIP:

```text
ZIP TEMPORARIO: EXCLUIDO
CODIGO INSTALADO: PRESERVADO
OUTROS DOWNLOADS: NAO ALTERADOS
```

**Comprovado pelo retorno do Ubuntu:** o arquivo temporário `$HOME/Downloads/corvo-guardiao-pacote.zip` foi removido e a cópia `$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs` foi preservada; nenhum outro arquivo de Downloads foi alvo do comando. **Não dizer que o bot está funcionando:** testes sintáticos e sintéticos anteriores não conectaram ao Discord nem habilitaram o MCP.

**Verificação do script-fonte no ambiente do assistente:** fonte SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712` prevê `owner-id.txt` e `token.txt` no diretório privado com permissão 600; ambos serão necessários à execução real e NÃO foram declarados criados. Nenhum token deve ser colado em conversa, GitHub ou comando gravado no histórico de shell. Antes de rodar, definir ID autorizado do operador e inserir token de forma local oculta, validando opções e riscos. Prototipagem autoriza apenas teste fictício de botões; não autoriza GitHub/MCP.

**Próxima ação única:** obter o ID numérico da conta Discord que vai aprovar decisões, pelo recurso Copiar ID do Discord (Developer Mode), sem credenciais; confirmar para preparar o arquivo privado `owner-id.txt` no Ubuntu. Após criar a identidade local, configurar token de forma segura e só então iniciar teste sintético real de DM.


## Conta autorizadora registrada em arquivo privado — 22/11/2026

O operador retornou ao chat após executar o comando de criação do arquivo local de identificação do responsável:

```text
IDENTIDADE: REGISTRADA
PERMISSAO: 600
CONTEUDO: VERIFICADO
DISCORD: AINDA NAO CONECTADO
```

**Comprovado por retorno do Ubuntu:** arquivo `$HOME/.local/share/corvo-guardiao/owner-id.txt` criado e verificado com permissão 600. O número completo não é repetido neste registro. Não inferir autenticação no Discord a partir de dado local não comprovado.

**Código reexaminado no ambiente do assistente:** `/mnt/data/corvo-guardiao.mjs` tem SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`; em `--run` carrega `owner-id.txt` e `token.txt` privados. `--self-test` não conecta à API Discord. O script em `--run` pode registrar comando global de teste, abrir Gateway e gravar SQLite: essas são ações REAIS e não realizadas até agora.

**Próxima ação única:** no Discord Developer Portal > Corvo Guardião > Robô, gerar/recuperar token de bot e usar **Copiar** localmente, sem enviar token por chat, imagens ou GitHub; se apenas `Redefinir token` estiver disponível, avisar que isso invalida token anterior e só seguir se o operador confirmar que não existe serviço dependente (o bot é novo e não há serviço demonstrado). Em seguida instalar token somente no arquivo privado `token.txt` no Ubuntu sem deixar literal em shell history. Nenhuma conexão Discord/GitHub foi iniciada.

## Token já existente bloqueou sobrescrita — verificação pendente (22/11/2026)

O operador enviou captura do Terminal mostrando a tentativa de redirecionar a área de transferência para `$HOME/.local/share/corvo-guardiao/token.txt`, protegida com `set -C`. O shell retornou `impossível sobrescrever arquivo existente` e `ABORTADO`. **Fato comprovado:** o caminho já existe; **não está comprovado** se o arquivo contém um token válido, se está vazio ou se a primeira tentativa já gravou credencial. Não houve sobrescrita nessa segunda tentativa.

**Próxima ação única:** inspeção de metadados do arquivo existente, sem exibir segredo, sem ler clipboard e sem mudar token. Para preservar a possibilidade de o token ainda estar na área de transferência, o operador deve digitar o comando curto manualmente e enviar captura do resultado; não usar um botão Copiar ou copiar a saída via xclip até saber se o token foi gravado.


## Token local existente com 139 bytes e modo 600 — captura do Ubuntu (22/11/2026)

O operador forneceu captura do Terminal mostrando:

```text
bash: .../token.txt: impossível sobrescrever arquivo existente
ABORTADO
TAMANHO=139 PERMISSAO=600 TIPO=arquivo comum
```

**Comprovado:** `$HOME/.local/share/corvo-guardiao/token.txt` já existe, com 139 bytes, modo 600 e tipo arquivo regular. O comando com `set -C` impediu sobrescrita. **Não está comprovado** se a credencial contém token de bot no formato esperado ou se autentica no Discord. O conteúdo e o próprio token não foram lidos pelo assistente, não foram gravados no GitHub, nem devem ser mostrados.

**Próxima ação única:** verificar *offline* formato textual, permissões e proprietário do arquivo existente e do ID da conta, com script que só imprime estados resumidos, sem token e sem rede. Em seguida, somente mediante retorno OK, testar autenticação Discord com chamada API controlada, sem iniciar serviço `--run` (que registra comandos e abre SQLite/Gateway).


## Validador offline de token rejeitou formato — 22/11/2026

Saída recebida do Ubuntu: `TOKEN: VERIFICACAO FALHOU`, `IDENTIDADE: FORMATO E PERMISSAO OK`, `DISCORD: AINDA NAO TESTADO`, `RESULTADO: CORRECAO NECESSARIA`. No teste anterior, o regex de token exigia **três segmentos separados por pontos**. Isso é mais restritivo que a regra real do código instalado `corvo-guardiao.mjs`, que exige apenas token não vazio e comprimento mínimo de 35 caracteres antes de validar na API. Portanto, a falha offline **não prova token inválido**. Não editar nem redefinir credencial sem verificar.

**Próxima ação única:** verificar proteção e caracteres básicos do `token.txt` e efetuar requisição autenticada **somente de leitura** à API Discord `GET https://discord.com/api/v10/users/@me`, sem logar token/corpo completo, sem inicializar bot, registrar comandos, abrir SQLite ou executar GitHub/MCP. Resultado esperado: HTTP 200 e ID do bot correspondente ao app `1573911237044207646`. Outros resultados devem ser investigados antes de alterar a credencial.


## Token incompatível descartado — novo ingresso protegido pendente (22/11/2026)

O operador executou o comando de exclusão condicional de `$HOME/.local/share/corvo-guardiao/token.txt` e retornou **`ARQUIVO INCORRETO: EXCLUIDO`**. O descarte é confirmado pelo resultado reportado; não declarar token válido, conexão Discord ou execução do bot. A identidade local `owner-id.txt` permanece independente. A falha inicial de fluxo interativo foi causada por uso de `input()` em script enviado pelo stdin via heredoc, sem tty próprio. A próxima gravação deverá usar **`getpass.getpass()` (lê /dev/tty)** e `O_CREAT|O_EXCL` com permissão 600, sem registro da credencial no comando/histórico, sem exigir que ela fique no clipboard após a operação e sem sobrescrever arquivo existente. A validade precisa ser confirmada depois via API Discord somente de leitura, antes de iniciar `--run`.

**Próxima ação única:** operador copia e executa comando que aguarda entrada secreta em /dev/tty; depois copia token do portal Discord (se não estiver visível, uma única redefinição controlada), cola com Ctrl+V no Terminal e pressiona Enter. O comando verifica apenas metadados, imprime confirmação sem segredos e limpa clipboard com mensagem não secreta quando `xclip` existir. Nenhuma alteração no Estúdio/MCP.


## Token salvo com entrada oculta no Ubuntu — autenticação a verificar (22/11/2026)

Retorno do operador após criar arquivo secreto via `getpass.getpass()` no terminal:

```text
TOKEN: SALVO
PERMISSAO: 600
DISCORD: AINDA NAO TESTADO
```

**Comprovado pelo retorno do Ubuntu:** `$HOME/.local/share/corvo-guardiao/token.txt` criado com proteção 600, sem exibir conteúdo; arquivo `owner-id.txt` já estava registrado. Este resultado **não é prova de token válido** no Discord.

**Fonte do código preparada anteriormente examinada novamente:** `corvo-guardiao.mjs` (SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`) usa API `/users/@me` e exige que o ID do bot seja `1573911237044207646`. Não iniciar `--run` para validar credencial porque ele abre SQLite, registra comando e inicia Gateway. Primeiro realizar **somente GET autenticado** por HTTPS ao Discord com saída sanitizada e nenhum segredo no terminal, chat ou GitHub. Token não deve ser trocado nem deletado antes do resultado.


## Autenticação real do token — Discord HTTP API validado (22/11/2026)

O operador executou no próprio Ubuntu uma consulta autenticada somente de leitura `GET https://discord.com/api/v10/users/@me` com token armazenado localmente e trouxe exatamente o resultado:

```text
DISCORD: AUTENTICADO
BOT: CORVO GUARDIAO CONFIRMADO
```

O comando comparou o campo `id` retornado com o ID da aplicação `1573911237044207646` e conferiu `bot === true`. Isso é **evidência de autenticação real** na API Discord com a identidade esperada, **não** evidência de serviço online, mensagem entregue, processamento de botões, autorização MCP ou leitura de GitHub. Nenhuma credencial foi inserida no GitHub ou divulgada no chat.

**Análise do código preparado (fonte `corvo-guardiao.mjs`):** `--run` cria SQLite local, registra o comando global `/corvo_teste` por POST e abre Gateway WebSocket; não iniciar sem informar os efeitos. Para o próximo ensaio recomenda-se primeiro testar somente a entrega de uma mensagem privada fictícia ao dono com `POST /users/@me/channels` e `POST /channels/{id}/messages`, sem botões (porque o serviço ainda não está online para receber interações), sem iniciar Gateway, sem abrir SQLite e sem qualquer autorização de recurso. Enviar apenas conteúdo fictício e sem segredos.

**Próxima ação única:** comando de teste controlado do envio de DM Discord para o ID já guardado em `owner-id.txt`, com verificação de arquivo 600, duração limitada e saída sanitizada. O operador deverá conferir se a mensagem aparece nas DMs do Discord e colar o resultado no chat. Até lá DM continua PENDENTE.


## Discord DM real recebida e validada — preparação para teste dos botões (22/11/2026)

O operador enviou captura do Discord com conversa privada **Corvo Guardião** mostrando a mensagem do bot recebida em 22/11/2026 às 02:42 e colou retorno do teste:

```text
DISCORD: MENSAGEM PRIVADA ENVIADA
BOT: CORVO GUARDIAO
AUTORIZACAO REAL: NAO EXECUTADA
```

**VALIDADO:** token autentica como bot de aplicativo `1573911237044207646`; Discord aceitou envio e operador confirmou recebimento visível de DM. **PENDENTE:** entrega de botões interativos, processamento da escolha no gateway e persistência SQLite; autenticação de executor, vinculação aprovação a pedido real e autorização via MCP permanecem **NÃO IMPLEMENTADAS/VALIDADAS**.

A fonte do protótipo `corvo-guardiao.mjs` (hash SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`) foi relida. Em `--run`, a aplicação: (i) protege credenciais e pasta; (ii) cria `aprovacoes.sqlite` + WAL no diretório privado; (iii) autentica na API Discord; (iv) registra globalmente um comando **`/corvo_teste`** no contexto de instalação pessoal; (v) abre Gateway com intents 0; (vi) ao acionar comando pelo dono, cria registro pendente 5 min e envia uma DM com botões **Aprovar** e **Negar**; (vii) registra decisão fictícia exatamente uma vez. Nenhum recurso GitHub/MCP é tocado. Precisa execução consciente no Ubuntu (ação com efeito real: registro de comando Discord e escrita SQLite) e captura de resultado. O comando em primeiro plano é reversível parando com Ctrl+C; registro remoto do comando pode permanecer, sem autorização associada.

**Próxima ação:** executar `node "$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs" --run` no Ubuntu em primeiro plano, observar `IDENTIDADE DO BOT: VALIDADA`, `COMANDO DE TESTE: REGISTRADO`, `DISCORD GATEWAY: CONECTADO`, executar `/corvo_teste` no Discord, conferir os botões e selecionar uma opção. Não iniciar automaticamente nem afirmar resultados futuros sem evidência.


## Serviço Discord iniciado — Gateway conectado, botões por validar (22/11/2026)

Captura fornecida pelo operador mostra `node "$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs" --run` ativo no Terminal Ubuntu, com saída:

```text
IDENTIDADE DO BOT: VALIDADA
COMANDO DE TESTE: REGISTRADO (pode levar algum tempo para aparecer)
DISCORD GATEWAY: CONECTADO
```

**Comprovado:** identidade do bot validada, API Discord aceitou registro de comando de teste, gateway conectou; o Terminal ainda está em execução. **A conferir:** disponibilidade do comando ao usuário, evento `INTERACTION_CREATE`, DM com botões e decisão armazenada na SQLite. A mensagem anterior sem botões já havia sido comprovada. O código em `corvo-guardiao.mjs` foi relido: `/corvo_teste` responde de forma efêmera e chama `sendDemo()`, que cria aprovação fictícia de 5 minutos e envia DM com botões. Ao clicar, confere o ID do dono e consome o registro pendente uma única vez. Isso não libera GitHub nem MCP.

**Próxima ação única:** manter o Terminal aberto, entrar na DM de Corvo Guardião no Discord, digitar `/corvo_teste` e selecionar o comando do aplicativo; aguardar a DM de solicitação fictícia, sem clicar em botões ainda; enviar captura da DM e/ou Terminal para verificar a entrega antes de tomar decisão. Se comando não aparecer, não modificar repositórios/tokens e reportar comportamento.


## Comando slash disponível nas sugestões do Discord — ainda não executado (22/11/2026)

O operador enviou captura da conversa privada com Corvo Guardião mostrando o autocomplete `/corvo_teste` e a descrição **"Teste fictício de aprovação por mensagem privada"**. A sugestão visível comprova a **propagação/disponibilidade do comando para o usuário**, mas **não** sua execução. O bot havia mostrado Gateway conectado no Terminal na etapa anterior.

**Próxima ação única:** operador selecionará `/corvo_teste` no menu de sugestões, enviará o comando no Discord e aguardará a DM com dois botões. Não clicar em Aprovar/Negar antes de capturar sua aparição. Continuam pendentes: mensagem de solicitação interativa, decisão do usuário, persistência, controle de acesso MCP/GitHub.


## Comando executado — DM com Aprovar/Negar exibidos (22/11/2026)

O operador enviou captura Discord da DM do Corvo Guardião, horário 02:49 de 22/11/2026, confirmando que `/corvo_teste` foi **executado** e o bot devolveu uma resposta efêmera `Teste iniciado. Verifique a mensagem privada do Corvo Guardião.` Na mesma captura há mensagem privada **`Corvo Guardião — teste sem acesso real`** com solicitante `teste local`, ação `simular autorização`, recurso `nenhum`, validade `5 minutos`, botões visualmente presentes **Aprovar** (verde) e **Negar** (vermelho).

**VALIDADO:** execução de comando no Discord, resposta efêmera, entrega da DM com dois componentes visíveis. **PENDENTE:** evento de clique, resposta, gravação em banco SQLite, controle de consumo único/expiração e resistência a acesso de outros usuários. Nenhum acesso GitHub/MCP foi exercido.

**Próxima ação única:** com o serviço `--run` ainda aberto e dentro de 5 min de validade, operador clica **Negar** na solicitação fictícia e fornece captura da resposta do Discord e/ou Terminal; avaliar efeito observado. Caso expirada, repetir `/corvo_teste` para obter novo pedido; não apagar banco nem editar token.


## Decisão fictícia NEGADO processada no Discord — 22/11/2026

O operador enviou três capturas do Discord e do Terminal Ubuntu. O pedido fictício foi exibido com botões `Aprovar`/`Negar`. Após selecionar `Negar`, a mensagem do Discord foi editada para `🛡️ Teste NEGADO` e `Registro local confirmado. Nenhum acesso ao GitHub/MCP foi executado.`. O terminal com `--run` ativo exibiu:

```text
PEDIDO FICTICIO: ENVIADO (nenhum acesso foi concedido)
DECISAO FICTICIA: NEGADO
```

**VALIDADO por evidência visual:** interação de negação recebida e processada no Gateway, resposta do bot e edição da mensagem da DM. **Relato do código:** `consume.run(status,...).changes` atualiza `approvals` em SQLite apenas se `status='PENDING'` e não expirou; retira componentes da mensagem após decisão, porém **consulta independente do SQLite e teste de segunda decisão ainda pendentes**. Não confundir essa prova com controle real de acesso GitHub/MCP, ainda não conectado. Sem segredos no registro.

**Próxima ação única:** repetir `/corvo_teste` para produzir **novo pedido fictício** e selecionar **Aprovar** enquanto o Terminal estiver executando o serviço, em até 5 minutos; capturar resposta do Discord e linha `DECISAO FICTICIA: APROVADO` no Terminal. Nenhuma permissão real é dada pelo protótipo.


## Decisão fictícia APROVADA validada visualmente e no Terminal — 22/11/2026

O operador apresentou três capturas (Discord e Ubuntu) do segundo teste, por volta das 02:57–02:58 em 22/11/2026. No Discord, `/corvo_teste` foi executado outra vez, uma segunda DM com os botões `Aprovar`/`Negar` apareceu e, após clique em `Aprovar`, a mensagem foi editada para **`Teste APROVADO`** acompanhada de `Registro local confirmado. Nenhum acesso ao GitHub/MCP foi executado.` O Terminal com processo Node `--run` ativo mostrou:

```text
PEDIDO FICTICIO: ENVIADO (nenhum acesso foi concedido)
DECISAO FICTICIA: APROVADO
```

**VALIDADO por evidência de execução:** fluxo de aprovação no Gateway, resposta da interação, atualização da mensagem; previamente o caminho de negação havia sido validado. **AINDA NÃO VALIDADO INDEPENDENTEMENTE:** conteúdo durável do banco SQLite, bloqueio de clique duplicado, expiração após 5 min, controles contra outro usuário; e **NÃO IMPLEMENTADO**: autorização real MCP/GitHub. O protótipo `corvo-guardiao.mjs` contém um `UPDATE approvals SET status=?, decided_at=? WHERE id=? AND status='PENDING' AND expires_at>?` e busca status no banco; isso é evidência de código, não comprovação de comportamento concorrente ou persistência após reinício.

**Próxima ação única:** abrir *outra* janela de Terminal no Ubuntu sem encerrar o processo Node ativo e usar conexão SQLite em **modo somente leitura** `mode=ro` para contar linhas `APPROVED`/`DENIED`/`PENDING` no banco `$HOME/.local/share/corvo-guardiao/aprovacoes.sqlite`, validando metadados e nunca abrindo em modo normal, migrando ou registrando credenciais. Esse teste lê somente resultados agregados, sem UUIDs ou segredos. Depois testar consumo único e persistência após reinício.


## Auditoria independente SQLite: APPROVED 1, DENIED 1, PENDING 0 — 22/11/2026

O operador executou auditoria SQLite em conexão `file:.../aprovacoes.sqlite?mode=ro` com `PRAGMA query_only=ON`, a partir de um segundo Terminal sem interromper o bot. Recebeu e colou esta saída:

```text
SQLITE: LEITURA CONCLUIDA
ARQUIVO: PROTEGIDO
APROVADOS: 1
NEGADOS: 1
PENDENTES: 0
AUDITORIA: AMBAS AS DECISOES REGISTRADAS
```

**COMPROVADO:** banco SQLite privado, em leitura isolada, contém 1 `APPROVED`, 1 `DENIED`, 0 `PENDING` depois de ambas interações; persistência durante execução confirmada por leitura independente. **PENDENTE:** persistência após interrupção/reinício do processo, idempotência de clique repetido (ambos os botões são removidos na edição da DM; banco possui guarda SQL `status='PENDING'`), expiração, robustez de retomada/heartbeat e autenticação/autorização de operações MCP. Não há integração real GitHub/MCP.

**Próxima ação única proposta:** encerrar **ordenadamente** a instância Node em primeiro plano usando Ctrl+C exclusivamente na janela que contém `node .../corvo-guardiao.mjs --run` (não a janela do auditor). Esse ato pausa a capacidade de responder no Discord; script possui `SIGINT` que fecha Gateway e DB. Depois reler o SQLite em modo ro e reiniciar para validar durabilidade. **Não iniciar segunda instância simultânea.**


## Encerramento controlado de --run confirmado — 22/11/2026

Operador forneceu captura do Terminal com a linha `^Cgomes@gomes:~$` após `node "$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs" --run`. O processo em primeiro plano devolveu o prompt após Ctrl+C. **CONFIRMADO:** instância iniciada foi interrompida; não equivale a confirmar ausência de qualquer processo paralelo ou o fechamento físico do arquivo do banco. A auditoria anterior (durante execução) mostrou `APPROVED=1`, `DENIED=1`, `PENDING=0`. **PENDENTE:** leitura independente do banco após o encerramento e reinicialização.

**Próxima ação única:** executar no Terminal Ubuntu leitura SQLite URI `mode=ro` e `PRAGMA query_only=ON`, consultar contagens de `APPROVED`, `DENIED`, `PENDING` e `PRAGMA integrity_check` (todas operações de leitura), sem iniciar bot nem abrir SQLite em modo normal. Produzir apenas resumo sem segredos e copiar saída resumida via xclip.


## Auditoria do banco após Ctrl+C: decisões preservadas — 22/11/2026

Após encerramento controlado (`Ctrl+C`) da instância em primeiro plano `node .../corvo-guardiao.mjs --run`, o operador executou no próprio Ubuntu leitura SQLite somente de consulta e retornou:

```text
SQLITE: LEITURA APOS ENCERRAMENTO
APROVADOS: 1
NEGADOS: 1
PENDENTES: 0
INTEGRIDADE: OK
REGISTROS PRESERVADOS: SIM
```

**VALIDADO:** registros `APPROVED` e `DENIED` persistiram após parar o processo; o teste executou `PRAGMA quick_check` e retornou `ok` (não confundir com `integrity_check` completo). Nenhuma credencial foi lida em claro na saída nem incluída aqui. **NÃO VALIDADO:** leitura da mesma base depois de reiniciar a instância, comportamento de clique duplo, tempo de expiração de pedidos e controle real MCP/GitHub.

**Fonte verificada:** arquivo do protótipo `corvo-guardiao.mjs`, SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`; seu `--run` reabre `aprovacoes.sqlite`, aplica `PRAGMA journal_mode=WAL`, `CREATE TABLE IF NOT EXISTS approvals`, valida bot pelo Discord, faz `POST /applications/<APP_ID>/commands` e conecta Gateway. `SIGINT` fecha WebSocket/SQLite. Reexecutar tem efeito real de rede e no banco e não deve ser descrito como leitura somente.

**Próxima ação única:** reiniciar o protótipo na mesma janela Ubuntu com `node "$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs" --run`, esperar linhas de identidade, comando registrado e gateway conectado. Não repetir pedidos ainda. Depois, em segunda rodada, auditar banco em `mode=ro` para verificar as mesmas contagens enquanto o serviço reiniciado está ativo.


## Reinicialização do Corvo Guardião após encerramento — 22/11/2026

O operador enviou captura Ubuntu após executar novamente `node "$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs" --run`. A saída confirma:

```text
IDENTIDADE DO BOT: VALIDADA
COMANDO DE TESTE: REGISTRADO (pode levar algum tempo para aparecer)
DISCORD GATEWAY: CONECTADO
```

**VALIDADO:** instância do bot reiniciou e reconectou ao Gateway com as credenciais existentes, após encerramento anterior por Ctrl+C. **VALIDADO SEPARADAMENTE ANTES DA REINICIALIZAÇÃO:** banco SQLite permaneceu com APPROVED=1, DENIED=1, PENDING=0 após encerramento e `PRAGMA quick_check=ok`. **PENDENTE:** auditoria do mesmo banco em leitura somente (`mode=ro`) enquanto a instância reiniciada está ativa para confirmar registros acessíveis após reabertura; idempotência e expiração; autorização de recursos MCP/GitHub não integrada.

**Próxima ação única:** manter processo Node ativo em seu Terminal e abrir outro Terminal para consultar `aprovacoes.sqlite` exclusivamente com `mode=ro`, `PRAGMA query_only=ON`, contagens APPROVED/DENIED/PENDING e quick_check; não expor IDs/token, não criar banco nem acionar comandos novos Discord.


## SQLite após reinício: APPROVED 1, DENIED 1, PENDING 0 e quick_check OK (22/11/2026)

Operador retornou de leitura SQLite somente de consulta com instância reiniciada e Gateway Discord conectado:

```text
SQLITE: LEITURA APOS REINICIO
APROVADOS: 1
NEGADOS: 1
PENDENTES: 0
INTEGRIDADE: OK
PERSISTENCIA: VALIDADA
```

**VALIDADO com evidência operacional:** o SQLite preservou e disponibilizou as duas decisões através de encerramento e reinício do processo Node; `PRAGMA quick_check` retornou `ok`. Bot `--run` permaneceu ligado. **PENDENTE:** duplo processamento, pedido expirado, autorização real MCP/GitHub.

**Inspeção do código original instalada (fonte SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`):** a transição é SQL atômica `UPDATE approvals SET status=?, decided_at=? WHERE id=? AND status='PENDING' AND expires_at>?`; atualização só deve ter `changes===1` na primeira decisão. O handler edita a mensagem retirando botões via `components:[]`. A verificação de expiração usa `expires_at` em milissegundos, TTL 5 minutos. **Limitação do protótipo:** um pedido expirado permanece marcado `PENDING` na tabela, sem limpeza ou coluna de estado `EXPIRED`; sua contagem agregada inclui pendências expiradas. Nada disso comprova controle de permissões em MCP/GitHub.

**Próxima ação única recomendada:** criar outro pedido fictício com `/corvo_teste`, não decidir por pelo menos 6 minutos, depois clicar em um botão antigo para observar resposta privada `Pedido expirado. Nenhuma nova autorização.`. Não usar esse teste como autorização real. Em seguida auditar a ausência de nova linha aprovada/negada e discutir limpeza segura de expirados sem alterar dados prematuramente.


## Teste de expiração de cinco minutos no Discord — 22/11/2026

O operador enviou duas capturas do Discord e do Terminal às 03:16 (horário mostrado nas telas). Nova solicitação `/corvo_teste` fora criada às **03:08**, com `Validade: 5 minutos`. Após aguardar até 03:16, clicou no botão `Negar` da solicitação vencida. Discord exibiu resposta efêmera **`Pedido expirado. Nenhuma nova autorização.`**. Captura do terminal mostra o bot ainda executando, com `PEDIDO FICTICIO: ENVIADO (nenhum acesso foi concedido)`, sem nova linha de aprovação/negação após pedido vencido na área visível.

**VALIDADO COM EVIDÊNCIA VISUAL:** o botão de uma solicitação fictícia vencida respondeu recusando a nova decisão no Discord. **NÃO CONFIRMADO INDEPENDENTEMENTE:** contagem SQLite após vencimento e se a linha continua `PENDING`. Pelas instruções do protótipo examinadas anteriormente, `UPDATE` condiciona a transição a `expires_at>now`; pendências vencidas continuam no status `PENDING` sem atualização automática. A DM original permaneceu com botões visíveis após vencimento (limitação de UX, mas o endpoint recusou uma interação). Nenhum acesso GitHub/MCP esteve envolvido.

**Próxima ação única:** em **outra janela de Terminal** enquanto o bot segue rodando, executar consulta SQLite exclusivamente de leitura para confirmar contagens atuais por status e distinguir `PENDING` vencido de válido usando `expires_at`. Esperado: `APPROVED=1`, `DENIED=1`, `PENDING=1`, `PENDING_EXPIRADO=1`, `PENDING_VALIDO=0` se só houve esses três testes. Não modificar banco nem reiniciar bot nesta rodada. Depois avaliar teste de consumo único com novo pedido e requisitos para fechamento da integração real de autorização.


## Expiração auditada no SQLite — 1 pendente vencida, 0 válidas (22/11/2026)

O operador executou consulta em `aprovacoes.sqlite` usando URI `mode=ro` e `PRAGMA query_only=ON` enquanto o bot continuava executando. Relatou saída:

```text
SQLITE: SOMENTE LEITURA
APROVADOS: 1
NEGADOS: 1
PENDENTES EXPIRADOS: 1
PENDENTES VALIDOS: 0
```

**VALIDADO:** após o clique feito às 03:16 na solicitação das 03:08 (resposta Discord `Pedido expirado. Nenhuma nova autorização.`), o banco contém uma pendência vencida, sem nova aprovação/negação; os estados anteriores `APPROVED` e `DENIED` permanecem. **PENDENTE:** teste real de concorrência/duplo clique; política de limpeza segura dos registros expirados; integração real MCP/GitHub NÃO implementada. Não confundir `PENDING EXPIRADO` com um direito de acesso.

**Inspeção da fonte original `/mnt/data/corvo-guardiao.mjs` (SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`)**: o processamento realiza `UPDATE approvals SET status=?, decided_at=? WHERE id=? AND status='PENDING' AND expires_at>?` e confere `.changes===1`. Isso cria guarda SQL atômica para consumo único, mas ainda não comprova concorrência real. A interface remove os botões quando uma decisão é aceita e não os remove quando recusa expirada. A ausência de status `EXPIRED` no CHECK do esquema impede reclassificação simples; mudanças exigem migração planejada, backup e autorização expressa, sem alterar SQLite produtivo nesta fase.

**Próxima ação única sugerida:** abrir a DM Corvo Guardião em uma segunda aba do navegador para permitir ensaio controlado de tentativa repetida na *mesma solicitação fictícia*. Não clicar nem criar novo comando nesta rodada. Depois enviar orientação sequencial para novo `/corvo_teste` e clique de duas abas, sem acesso real. Não iniciar mais de um processo Node.


## Segunda aba do Discord abriu pedido expirado — não constitui teste de duplo consumo (22/11/2026)

O operador abriu corretamente **duas abas do Chrome** para a mesma DM do Corvo Guardião. Em vez de criar novo pedido, clicou em `Negar` no pedido antigo criado às 03:08, que já havia vencido. As capturas de 03:21 mostram dois retornos efêmeros `Pedido expirado. Nenhuma nova autorização.` (às 03:16 e 03:20) e o pedido de 03:08 ainda exibe botões `Aprovar`/`Negar`.

**Validado:** a segunda aba abre a DM correta e o bot repete a recusa ao clicar em botão de pedido vencido. **NÃO validado:** consumo único de pedido já aprovado/negado (isto não é uma duplicação de decisão autorizada), nem concorrência entre duas decisões. **Problema de interface:** botões de pedidos vencidos persistem na mensagem original, causando confusão, ainda que o processamento negue a ação. Nenhuma autorização de MCP/GitHub ocorreu.

**Próxima ação única:** manter Node `--run` em execução, usar apenas uma aba do Discord para criar **novo** pedido `/corvo_teste`, não clicar ainda e confirmar a aparição do pedido novo e hora. A segunda aba permanece aberta para fase posterior do teste; evitar repetição de cliques nos pedidos das 03:08. Teste de consumo único somente numa solicitação ainda válida.


## Duas abas mostram novo pedido das 03:25 — duplo consumo ainda pendente (22/11/2026)

O operador enviou duas capturas do Chrome com duas abas da mesma DM do bot Corvo Guardião. Ambas exibem uma nova execução de `/corvo_teste` às **03:25**, resposta efêmera `Teste iniciado` e nova mensagem com `Aprovar`/`Negar`, enquanto o pedido antigo das 03:08 continua com botões apesar de expirado.

**VALIDADO:** novo pedido interativo foi criado e está visível em ambas as abas; **NÃO VALIDADO:** decisão dupla ou recusa de segunda decisão. **Próxima ação única:** operador usa a primeira aba para clicar **Aprovar** *somente no novo pedido* enquanto válido (antes de 03:30), mantém segunda aba sem cliques e envia captura. Depois inspecionar estado da segunda aba e o SQLite para planejar teste de repetição, lembrando que atualização Discord pode remover botões em ambas as abas e impedir teste de interface — não alegar consumo único com base apenas nessa remoção visual. Nenhum efeito de autorização MCP/GitHub.


## Duas abas sincronizaram uma aprovação — sem evidência de duplo consumo (22/11/2026)

O operador criou pedido fictício às 03:25 visível em duas abas Discord. Clicou **Aprovar** na primeira aba às 03:26–03:27; as duas abas passaram a mostrar **Teste APROVADO** com botões removidos, e terminal exibiu uma única linha `DECISAO FICTICIA: APROVADO` relativa ao teste mais recente. **VALIDADO:** recebimento da decisão, atualização de mensagem compartilhada e sincronização de interface Discord. **NÃO VALIDADO:** corrida real entre duas interações para o mesmo ID, pois a segunda aba recebeu a atualização da primeira e não houve um segundo clique.

Foi novamente examinado o código-fonte efetivo `/mnt/data/corvo-guardiao.mjs`, SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`. O esquema SQLite declara `id TEXT PRIMARY KEY` e a atualização de decisão ocorre via `UPDATE approvals SET status=?, decided_at=? WHERE id=? AND status='PENDING' AND expires_at>?`; sucesso somente quando `.changes===1`, senão `Pedido já decidido` ou `Pedido expirado`. **Análise de código:** desenho oferece guarda atômica de consumo único; **NÃO confundir com teste concorrente real**. A edição da mensagem elimina `components` e por isso os botões desaparecem em todas as abas. Esta validação não implementa qualquer efeito MCP/GitHub.

**Próxima ação única:** auditoria SQLite `mode=ro` após esse último pedido, esperando pelo histórico observado 2 APPROVED, 1 DENIED, 1 PENDING expirado, 0 PENDING válido. Esse teste confirmará registro único do último pedido e não substitui teste de concorrência. Depois, encerrar fase de testes Discord fictícios e planejar implementação do middleware de autorização MCP com guardas reais e prova negativa de acesso.


## Auditoria final do fluxo fictício em duas abas — duas aprovações, uma negação, uma expiração (22/11/2026)

O operador enviou captura de auditoria independente no Ubuntu, executada contra o arquivo `$HOME/.local/share/corvo-guardiao/aprovacoes.sqlite` usando SQLite `mode=ro` e `PRAGMA query_only=ON`. A saída foi:

```text
SQLITE: SOMENTE LEITURA
APROVADOS: 2
NEGADOS: 1
PENDENTES EXPIRADOS: 1
PENDENTES VALIDOS: 0
ULTIMA APROVACAO REGISTRADA: SIM
```

**VALIDADO:** persistência de dois registros `APPROVED` (incluindo o pedido das 03:25), um `DENIED`, uma pendência vencida e nenhuma pendência válida. Capturas anteriores das duas abas mostram ambas exibindo `Teste APROVADO` após um único clique na primeira aba; Terminal mostra uma linha `DECISAO FICTICIA: APROVADO` para o último pedido. **NÃO VALIDADO:** dupla decisão enviada concorrentemente — o Discord atualizou a mesma mensagem e removeu botões antes de outro clique. A proteção de SQL `UPDATE ... status='PENDING' AND expires_at>?` mais `.changes===1` foi confirmada **por inspeção de código**, não por ensaio concorrente ao vivo.

**MARCOS DO PROTÓTIPO CORVO GUARDIÃO CONFIRMADOS:** token privado autentica com Discord, DM entregue, `/corvo_teste` ativo, botão Aprovar, botão Negar, resposta a expiração após 5 min, DB modo 600, sobrevivência após Ctrl+C e reinício, `quick_check=ok`. Prototipo `--run` pode estar ainda ativo no terminal do operador, não há instalação como serviço de inicialização automática nem integração real MCP/GitHub. Bot é **simulador** sem poder de liberar ou bloquear chamadas ao conector GitHub do ChatGPT. Os repositórios acessíveis pelo conector permanecem restringidos na instalação GitHub como mitigação; não afirmar isolamento por seleção de persona.

**PRÓXIMA FASE (sujeita à definição de escopo e autorização):** mapear onde seria aplicado controle de autorização **antes** da operação MCP/GitHub, com solicitante autenticado, recurso/ação imutáveis, nonce de uso único, expiração, auditoria, política de negação padrão e credenciais exclusivas do executor autorizado. A aprovação Discord **não pode** simplesmente autorizar uma operação no plugin GitHub que já disponha de acesso direto independente. Evitar execução produtiva ou acesso ampliado até existir um ponto único de aplicação da política e prova negativa de acesso não autorizado.


## Diagnóstico autorizado da fronteira MCP: conector GitHub direto contorna aprovação Discord — 22/11/2026

**Autorização do operador:** `SIM SEM ENROLACAO` para análise técnica de fronteira MCP/GitHub; **somente inspeção**, sem alterações no Estúdio, plugins, instalação GitHub ou Ubuntu.

**Evidências inspecionadas:**
- Código fonte do protótipo Corvo Guardião `/mnt/data/corvo-guardiao.mjs`, SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`: a solicitação criada em `sendDemo()` possui `action='APROVACAO_FICTICIA'`, `resource='SEM_RECURSO_REAL'`; a transição do botão apenas executa UPDATE no banco; **não existe qualquer ferramenta, credencial GitHub, endpoint MCP ou chamada de execução de recurso**. Bot autenticado no Discord é distinto da camada de autorização de chamadas.
- Instalação GitHub `184241271` consultada nesta etapa: retorna exclusivamente `gomesblack/dev-continuidade` como repo privado disponível. Consulta adicional à fixture `gomesblack/alan-estudio-isolado/testes/ALAN-FIXTURE-READ-01.md` **falhou com HTTP 404 NOT_FOUND**, confirmando leitura de Alan inacessível por esse conector neste momento. Esta prova não comprova ACL por persona e não implica negação de outros caminhos de acesso.
- Índice `INDICE.md` e estado do DEVS lidos no repositório de continuidade. Observação: seus títulos antigos contêm descrições históricas desatualizadas da implementação do bot; **este registro de execução prevalece como evidência atual**, sem falsificar histórico.

**Diagnóstico:** para repositórios alcançáveis diretamente pelo plugin GitHub, a aprovação Discord não tem efeito sobre a chamada (bypass). O nome da persona ou seleção UI não constitui identidade de segurança; autenticar executor efetivo, escopo, sessão e credencial é necessário. A restrição de instalação por repo mitiga acesso ao conteúdo isolado mas não é granular a ações ou documentos.

**Arquitetura mínima para recursos protegidos (PROPOSTA, NÃO INSTALADA):**
1. Excluir o recurso protegido do conector GitHub direto compartilhado; manter continuidade `dev-continuidade` com escopo de uso próprio ou submeter também a um gateway caso precise de aprovação. Não conceder duas rotas de acesso ao mesmo recurso.
2. Gateway MCP de autorização próprio antes da API GitHub, com identidade técnica autenticada do solicitante/executor, ação precisa, repositório, caminho/ref, justificativa, hash/ID de pedido imutável, prazo e política `deny-by-default`.
3. Gateway guarda credencial GitHub própria de menor privilégio **somente no serviço protegido**; usuário/persona não recebe token bruto. Não confiar na mensagem textual `sou Alan` ou no ID de persona sem prova de vínculo confiável.
4. Aprovação Discord cria/atualiza estado do pedido e tem de ser consumida **atomicamente** para a operação exata; exigir correspondência de autor, ação, recurso, estado, expiração, integridade, revalidação de políticas e auditoria. Negar, expirar, erro, ausência da sessão ou indisponibilidade => não executar.
5. Guardar auditoria local durável de eventos de solicitação, decisão e efetiva operação; correlacionar ID da chamada API GitHub e resultado. Evitar credenciais/corpus nos logs e no repo de continuidade.
6. Homologar casos **ALLOW**, **DENY**, **EXPIRADO**, **REPLAY**, **EXECUTOR ERRADO**, **RECURSO ERRADO**, **TENTATIVA DE ACESSO DIRETO**, **GATEWAY INDISPONÍVEL**. Deve existir prova negativa real do acesso que contorne o gateway; `404` na instalação atual valida apenas a restrição desse conector.

**Limites:** O bot atual valida apenas decisões fictícias Discord e persistência SQLite; operação concorrente real ainda não ensaiada, limpeza de status `PENDING` expirado pendente. Nenhum serviço Gateway MCP foi implementado ou colocado em produção.

**Próxima ação única de orientação:** decidir a fronteira de credencial para o **repositório protegido de persona**: especificar contrato mínimo do Gateway e mapear qual plugin/servidor MCP do ChatGPT poderia chamá-lo, sem desproteger a instalação GitHub atual, alterar plugins ou instalar serviços até autorização específica. Um servidor Ubuntu local isolado não é automaticamente acessível do ChatGPT remoto; este ponto precisa de um canal autenticado real antes de prometer integração.


## Contrato v0.1 do Gateway MCP preparado — viabilidade OpenAI verificada (22/11/2026)

Análise documental autorizada pelo operador (pedido `OK`). A documentação oficial OpenAI confirmou: plugin custom MCP com endpoint remoto HTTP(S) e OAuth; alternativa Secure MCP Tunnel para MCP privado/local sem portas de entrada, condicionada às permissões e associação de workspace/Platform. O Tunnel depende de Ubuntu ligado e tunnel-client disponível; hospedagem HTTPS externa é a rota para autonomia de uptime.

Foi criado e relido o contrato proposto [PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md](../contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md), commit **632639751afa06f256d68bec273c195e414e6806**. Documento define OAuth/identidade técnica, operações congeladas, escopo credencial/repo, aprovação discord única, falha fechada, auditoria, testes negativos e limites. **Estado PREPARADO, NÃO INSTALADO/NÃO VALIDADO**. Nenhum código do Estúdio, plugin, bot, instalação GitHub ou token foi modificado.

**Próxima ação única:** conferir na interface ChatGPT Plugins se o operador dispõe de `Add custom MCP server` e `Tunnel` — sem criar/instalar nem informar credenciais — para selecionar caminho realista de implementação.


## Inspeção da interface Plugins: busca de Secure MCP Tunnel não verifica disponibilidade (22/11/2026)

O operador apresentou captura da página ChatGPT > Plugins com a busca textual `Secure MCP Tunnel`, que retornou `Nenhum plugin encontrado`; aparece botão **Adicionar** com menu suspenso no canto superior direito. **Comprovado apenas:** ausência de resultado na busca do catálogo para esse termo. **Não comprovado:** indisponibilidade de `Add custom MCP server` ou da opção `Tunnel`, pois o menu **Adicionar** não foi aberto na captura.

**Próxima ação única:** limpar o texto da pesquisa, abrir menu **Adicionar**, fotografar opções, sem instalar ou cadastrar servidor. Usar o resultado real da interface para decidir caminho. O contrato `contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md` permanece PREPARADO, sem implantação. Não modificar Ubuntu, GitHub, plugin ou Estúdio.


## ChatGPT Plugins mostra Túnel no cadastro de servidor MCP — interface confirmada (22/11/2026)

O operador compartilhou duas capturas do formulário `Adicionar servidor MCP personalizado` em ChatGPT Plugins. **Captura 1:** opção `URL do servidor`, campo URL e autenticação `OAuth`. **Captura 2:** opção **`Túnel`** selecionada, campo de preenchimento com placeholder `tunnel_...`, etiqueta `Browser use: Chrome` e autenticação `OAuth`. Botão de confirmação mais abaixo ainda não foi acionado. **VALIDADO:** a UI desta conta permite selecionar Túnel como meio de conexão para plugin MCP personalizado. **NÃO VALIDADO:** existência de `tunnel_id` na organização, permissão Platform Tunnels Read/Manage/Use, tunnel-client executando, servidor MCP funcional, OAuth configurado, identidade/persona criptograficamente vinculada ou autorização GitHub real.

Documentação oficial OpenAI verificada em 22/11/2026: `https://developers.openai.com/api/docs/guides/secure-mcp-tunnels` — antes de iniciar é necessário túnel obtido de `https://platform.openai.com/settings/organization/tunnels`, chave runtime para tunnel-client e servidor MCP local alcançável; permissões Read+Manage para criação e Read+Use para uso, associação ao workspace ChatGPT. O `tunnel-client` faz conexões HTTPS de saída (não abre porta pública). Se Ubuntu ou cliente desligar, chamadas não funcionam. Confirmação na interface não é ativação do serviço.

**Próxima ação única:** fechar o formulário sem salvar, abrir `https://platform.openai.com/settings/organization/tunnels`, verificar se a conta tem acesso à tela de túnel e se existe item configurado. Enviar captura ocultando IDs/segredos se houver. Não criar túnel, conta, chave ou servidor por enquanto. Após confirmação planejar montagem do Gateway com credenciais isoladas e acesso GitHub default-deny.


## OpenAI Platform: lista de túneis vazia — screenshot confirmada (22/11/2026, 03:58 no Ubuntu)

O operador compartilhou captura de `https://platform.openai.com/settings/organization/tunnels` mostrando página **Túneis**, mensagem **Ainda não há túneis**, botões **Leia a documentação**, **Baixe o cliente de túnel** e **Criar túnel**. **VALIDADO:** acesso à interface da OpenAI Platform e ausência de túneis listados na organização atual; a conta oferece interface de criação/download. **NÃO VALIDADO:** criação autorizada por API, escopos efetivos, custo, túnel conectado, serviço MCP disponível, OAuth funcional ou integração GitHub/Discord.

**Decisão de arquitetura:** não criar túnel vazio nem gerar chave de API neste momento. O Corvo Guardião local continua protótipo de decisão fictícia, não expõe serviço MCP e não é barreira ao conector GitHub direto. O contrato preparado `contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md` estabelece implementação isolada de Gateway com verificação de identidade, operação exata, política default-deny, segredo fora do repositório, consumo único e auditoria. **Nenhuma mudança no Estúdio, bot, plugins ou plataforma foi executada nesta análise.**

**Próxima ação única:** pedir autorização específica do operador para preparar e inspecionar o Gateway MCP local sob `~/.local/share/corvo-guardiao/`, sem iniciar servidor, sem instalar pacotes e sem criar túnel; avaliar integração mínima com SQLite/bot existentes e fornecer plano reversível. Escolher conexão à Platform só após serviço estar apto para autorização e testes offline.


## Continuidade preventiva autorizada antes da implementação local do Gateway — 22/11/2026

**Autorização expressa do operador:** `SIM ESTOU PRECUPADO DO SEU CHAT CHEGAR NO LIMITE`, em resposta à solicitação de autorização para implementar **controladamente** o módulo Gateway MCP local aproveitando Corvo Guardião existente. Foi decidido priorizar continuidade antes do trabalho técnico. Limites mantidos: não alterar Estúdio, GitHub instalação, plugins, credenciais, instalar dependências ou iniciar serviços neste ato; não há acesso direto ao Ubuntu do operador a partir deste chat.

**Baseline comprovada:** código Corvo Guardião já instalado pelo operador em `$HOME/.local/share/corvo-guardiao/corvo-guardiao.mjs`, SHA-256 `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`. Código efetivo relido nesta etapa. Local Ubuntu: `token.txt` e `owner-id.txt` em modo 600, `aprovacoes.sqlite` protegido, bot Discord `--run` conectado na última evidência, operações fictícias e registros 2 aprovados, 1 negado, 1 pendente vencido. Túnel OpenAI Platform ainda **não criado**, botão de criação visível. Interface ChatGPT para plugin MCP com opção Tunnel foi observada. Contrato `contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md` preparado no repo.

**Passo técnico autorizado:** preparar novo módulo **na mesma aplicação local**, com motor de política e estado `deny-by-default`; sem inserir token GitHub nem liberar acesso GitHub/MCP, sem iniciar servidor/produto. Testes locais de código (quando possíveis) comprovam apenas artefato gerado, não Ubuntu. Entregar arquivo real verificável com SHA-256 e procedimento de instalação de **um comando por rodada**, após conferir destino e cópia/backup, preservando o script e SQLite. Proteger segredos; nunca colocar tokens no chat/GitHub. Integração com OAuth, MCP transport, tunnel-client e operações remotas permanece pendente até implementação e validação próprias.

**Como retomar se o chat acabar:** abrir novo chat no projeto DEVS; selecionar plugin Alan Nicolas fechado se apropriado e ler PRIMEIRO este registro `testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md`, contrato `contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md` e `INDICE.md`. Verificar últimos commits e última evidência enviada; não presumir instalação local do Gateway. Orientar Ubuntu com comando único, botão Copiar e Ctrl+V resumido. Não solicitar histórico PDF antes de consultar continuidade.


## Módulo Gateway Core v0.1.0 PREPARADO — ZIP validado, aguardando instalação Ubuntu (22/11/2026)

**Evidência de implementação no ambiente de trabalho do ChatGPT, NÃO no Ubuntu do operador:** novo módulo `corvo-gateway-core.mjs` (17.183 bytes, 273+ linhas) criado na mesma arquitetura Corvo Guardião como módulo separado importável, sem alterar o arquivo do bot que já foi validado. Pacote ZIP `corvo-gateway-modulo-v0.1.zip` (6.660 bytes) inclui módulo e `LEIA-ME-CORVO-GATEWAY-v0.1.txt`, sem tokens, SQLite ou corpus. ZIP testado sem erro e membros conferidos.

**Hashes SHA-256 obrigatórios para instalar:**
- ZIP: `5d87ed32d2bd045e11d16718aa9a5f4ca14cf67abfbf9486775a2c698b2f4751`
- Módulo `corvo-gateway-core.mjs`: `80a7af5c88c9f3bf0f4d7d2940196f4776b8acfe3a7ffc1d0eb0f02ea4cf1263`
- Script original `corvo-guardiao.mjs`, NÃO MODIFICAR: `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`

**O que foi preparado no código:** SQLite separado por tabelas `gateway_requests`/`gateway_audit`; allowlist e policy default-deny, pedido vinculado ao OAuth autenticado por adaptador injetável, operação/repositório/caminho/commit SHA ou precondição para escrita, hash da intenção congelada, nonce criptográfico só enviado a dispatcher interno, prazo 5 minutos, decisão verificada por adaptador Discord interno, guarda `UPDATE ... status='PENDING'`, transição `APPROVED -> EXECUTING` atômica, recuperação incerta `UNKNOWN` sem repetição cega, nenhum token GitHub ou recurso externo. Sem `verifyOAuth`, `verifyDiscordEvent`, `sendApprovalPrompt` ou `githubExecutor` injetados, negar por padrão. Contrato técnico v0.1 já está em `contratos/PILOTO-03C-GATEWAY-MCP-AUTORIZACAO-v0.1.md`.

**Testes efetuados somente no container de preparação:** `node --check` passou; `node --experimental-sqlite corvo-gateway-core.mjs --self-test` com Node 22.16 passou; exercita negação padrão, path inválido, isolamento A/B, nonce falso, expiração, decisão única, conta Discord não autorizada, execução sintética de uso único/replay e sem acesso a rede/Discord/GitHub/MCP. `--self-test` utiliza SQLite em memória. Node Ubuntu do operador já tinha recursos Node nativos e precisa validação independente quando instalado.

**Estado operacional:** PREPARADO no chat; **NÃO INSTALADO** no Ubuntu; **NÃO INTEGRADO** ao `corvo-guardiao.mjs` em execução; não há servidor MCP, autenticação OAuth real, tunnel-client, túnel Platform, token de GitHub ou executor remoto. NÃO DECLARAR PILOTO-03C CONCLUÍDO.

**Próxima ação única:** operador baixar `corvo-gateway-modulo-v0.1.zip` pelo link fornecido nesta conversa para `$HOME/Downloads`. Na rodada seguinte, realizar UM comando Ubuntu que antes de escrever valide SHA ZIP, conteúdo do módulo, ausência de destino e modo da pasta, integridade do script do bot original, então instale somente `corvo-gateway-core.mjs` em `$HOME/.local/share/corvo-guardiao` com permissão 600, sem editar `aprovacoes.sqlite`, token ou script original. Conferir resultado e autoteste local. Não apagar ZIP antes de confirmar instalação. Regras Downloads como staging. Se o chat acabar, este checkpoint é referência para retomada, não pedir histórico PDF antes de ler GitHub.


## PACOTE FINAL PARA INSTALAÇÃO CONTROLADA — ZIP executável com verificação SHA (22/11/2026)

**Importante: ESTA VERSÃO FINAL SUBSTITUI O SHA DO ZIP PROVISÓRIO REGISTRADO ANTES.** Depois da primeira preparação do módulo, foi incorporado instalador Python `__main__.py` diretamente ao ZIP. O módulo fonte `corvo-gateway-core.mjs` permaneceu idêntico. Artefato final foi criado/verificado em `/mnt/data/corvo-gateway-modulo-v0.1.zip`, acessível como anexo da conversa.

**SHA-256 do pacote ZIP FINAL: `8b855f55ff75ec44a0a73eed31b682cab4da8f0ceff0f402812af7868b60ac2e`** (8.419 bytes). **SHA-256 do módulo: `80a7af5c88c9f3bf0f4d7d2940196f4776b8acfe3a7ffc1d0eb0f02ea4cf1263`** (17.183 bytes).

Conteúdo do ZIP validado (sem erros): `corvo-gateway-core.mjs`, `LEIA-ME-CORVO-GATEWAY-v0.1.txt`, `__main__.py`. O instalador, executado via `python3 ~/Downloads/corvo-gateway-modulo-v0.1.zip` **após validação SHA externa**, examina UID não-root, proprietário/modo 700 da pasta, modo 600 e SHA-256 original `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712` do script `corvo-guardiao.mjs`, exige Node 24+, recusa se destino já existir, valida ZIP/módulo, grava **somente** `~/.local/share/corvo-guardiao/corvo-gateway-core.mjs` com `O_EXCL` e modo 600, verifica SHA, `node --check` e `node ... --self-test`, copia **somente status** via xclip. Não lê token, não abre SQLite real, não inicia bot/servidor, não altera `corvo-guardiao.mjs` nem Downloads. O instalador foi analisado por `python3 -m py_compile`; invocação no container de execução resultou `NAO_EXECUTE_COMO_ROOT` sem instalação, comprovando bloqueio de root. Módulo passou `node --check` e `--self-test` com Node 22 experimental no ambiente de criação. **Instalação real Ubuntu permanece PENDENTE.**

**ÚNICA AÇÃO AGORA:** responsável baixa arquivo ZIP final no ChatGPT para Downloads e, na mesma rodada se desejar, executa um comando Ubuntu: 

```bash
printf '%s  %s\\n' '8b855f55ff75ec44a0a73eed31b682cab4da8f0ceff0f402812af7868b60ac2e' "$HOME/Downloads/corvo-gateway-modulo-v0.1.zip" | sha256sum -c - && python3 "$HOME/Downloads/corvo-gateway-modulo-v0.1.zip"
```

Voltar ao chat com **Ctrl+V** da saída resumida. **Não declarar INSTALADO** antes de confirmação Ubuntu. O módulo ainda não é integração MCP operacional. Não editar secrets, servidor/SQLite/túnel ou Estúdio nesta rodada. Em novo chat: consultar este registro e seus SHA-256, baixar novamente se necessário; nunca reutilizar ZIP de hash provisório como o final.


## Ubuntu: Gateway Core v0.1 instalado e autoteste offline aprovado (04:14) — 22/11/2026

O operador invocou explicitamente o plugin `Alan Nicolas fechado` e retornou após executar o instalador do pacote Gateway v0.1 no Ubuntu:

```text
GATEWAY CORE: INSTALADO
HASH: OK
PERMISSAO: 600
SINTAXE: OK
AUTOTESTE OFFLINE: OK
BOT ORIGINAL: INTACTO
MCP/GITHUB: AINDA NAO INTEGRADOS
```

A captura mostra `corvo-gateway-modulo-v0.1.zip` baixado no Chrome (8,2 KB, concluído); o resultado textual acima foi apresentado pelo operador, não por execução remota do assistente no computador. O pacote final no ambiente desta conversa foi revalidado com `SHA256=8b855f55ff75ec44a0a73eed31b682cab4da8f0ceff0f402812af7868b60ac2e`; o `corvo-guardiao.mjs` original local deste ambiente apresenta `SHA256=28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`. No pacote, o módulo `corvo-gateway-core.mjs` foi inspecionado: exporta `initializeGateway`, sem adaptadores de OAuth/Discord/GitHub por padrão; não inicia servidor MCP nem realiza chamadas de rede no próprio módulo.

**Estado deste marco: INSTALADO e autoteste OFFLINE validado pelo resultado do Ubuntu. NÃO INTEGRADO nem VALIDADO ponta a ponta como MCP/GitHub.** A pasta permanente é `$HOME/.local/share/corvo-guardiao/`; módulo instalado `corvo-gateway-core.mjs` com modo 600; bot original preservado. O ZIP em Downloads é apenas arquivo temporário de instalação e só deve ser retirado posteriormente com verificação segura.

**Não confundir com operação real:** os testes offline exercitam classes de decisão, expiração, acesso negado, idempotência e executor sintético em SQLite em memória, não o cliente ChatGPT, OAuth, Tunnel ou API GitHub. A limitação da instalação GitHub 184241271 continua como mitigação: só repo `gomesblack/dev-continuidade`, Alan isolado HTTP 404.

**Ponto seguro de retomada:** verificar o mecanismo para integrar adaptadores confiáveis de autenticação/OAuth, eventos Discord e transport MCP na mesma aplicação, inicialmente SEM credencial GitHub e SEM iniciar servidor; desenhar alteração mínima preservando `corvo-guardiao.mjs` e `aprovacoes.sqlite`. Só chamar integrado após testes em Ubuntu e cliente ChatGPT. Procedimento Ubuntu: um comando por rodada, botão Copiar, resultado Ctrl+V; não acessar Google Drive nem alterar Estúdio. Manter registro principal deste PILOTO-03C.


## Pacote posterior corvo-piloto-03c-discord.zip localizado na Biblioteca e auditado antes da instalação — 22/11/2026

O operador compartilhou orientação de outra conversa do especialista: diagnóstico Ubuntu teria confirmado código original/Core por SHA-256, Node v24.21.0, SQLite 600 e bot parado; foi preparado **novo pacote de entrada de piloto** para duas novas fontes e banco separado `gateway-piloto.sqlite`. Esse diagnóstico da outra conversa é **informação repassada**, não deve ser apresentado como observação deste chat.

O ZIP foi localizado diretamente na Biblioteca do operador como `libfile_437f56c2533c81918b6812cfa56d9644`, nome `corvo-piloto-03c-discord.zip`, e copiado somente para inspeção técnica nesta sessão. SHA-256 local **`ec17a6c1d834c58d9c9661012031c31adc70ce68dd53a3e8cf3face90361b68c`**, corresponde ao proposto. ZIP íntegro, 3 membros: `__main__.py`, `corvo-guardiao-piloto.mjs`, `corvo-discord-adapter.mjs`; os dois hashes de código embutidos no instalador conferiram. Código `__main__.py` analisado: valida dono/modo700 da pasta, SHA e modo600 de `corvo-guardiao.mjs` e `corvo-gateway-core.mjs`, modo600 da SQLite antiga, versão Node≥24; não altera esses três, não lê token, não inicia rede/serviço; com hardlinks sob diretório protegido grava apenas `corvo-guardiao-piloto.mjs` e `corvo-discord-adapter.mjs`, rollback de novos links quando falhar. Prévia de sintaxe Python validada. O código Node piloto examinado usa bot Discord existente, fixture sintética `pilot/fixture` e Core com sessão sintética local, sem acesso GitHub/MCP e com banco separado. **Atenção:** apenas inspeção de código/pacote neste chat, **NÃO instalado no Ubuntu nem testado em Discord real neste momento**.

**Próxima ação única do operador, se desejar instalar:** baixar arquivo nomeado `corvo-piloto-03c-discord.zip` da Biblioteca para Downloads sem extrair; executar UM comando:
```bash
printf '%s  %s\\n' 'ec17a6c1d834c58d9c9661012031c31adc70ce68dd53a3e8cf3face90361b68c' "$HOME/Downloads/corvo-piloto-03c-discord.zip" | sha256sum -c - && python3 "$HOME/Downloads/corvo-piloto-03c-discord.zip"
```
Aguardar saída `PILOTO-03C: ENTRADA E ADAPTADOR PRONTOS` e copiar resultado por Ctrl+V. A execução não inicia bot; depois verificar estado antes de `--run`. Não afirmar resultado antes do retorno Ubuntu. Hash de ZIP verifica integridade do arquivo, não autenticidade de fornecedor por si só; inspeção já realizada, pacote proveniente do operador.


## Falha de pré-instalação: ZIP ausente em Downloads, instalador não executado — 22/11/2026

O operador compartilhou captura de Terminal com a mesma instrução executada duas vezes:
`printf '%s  %s\\n' 'ec17a6c1d834c58d9c9661012031c31adc70ce68dd53a3e8cf3face90361b68c' "$HOME/Downloads/corvo-piloto-03c-discord.zip" | sha256sum -c - && python3 "$HOME/Downloads/corvo-piloto-03c-discord.zip"`.
Em ambas as execuções, `sha256sum` respondeu `Arquivo ou diretório inexistente` / `FALHA na abertura ou na leitura`. Como a cadeia utiliza `&&`, o instalador Python não rodou nessas tentativas; **nenhum sucesso de instalação PILOTO foi observado**.

A assistência anterior sugeriu repetir a execução sem garantir que o arquivo estivesse em Downloads. Foi localizado e verificado no ambiente do chat o ZIP da Biblioteca `libfile_437f56c2533c81918b6812cfa56d9644`, materializado em `/mnt/data/inspect_corvo_piloto/corvo-piloto-03c-discord.zip`, SHA-256 `ec17a6c1d834c58d9c9661012031c31adc70ce68dd53a3e8cf3face90361b68c`, com 3 arquivos esperados. Foi fornecido ao operador **link direto sandbox dessa cópia verificada** para baixar, evitando ambiguidade da página de Library.

**Próxima ação ÚNICA:** operador baixa o ZIP, garante que chegou em Downloads com nome exato, sem extrair; volta e informa `Baixado`. Só em rodada seguinte fornecer comando Ubuntu de SHA + instalação com botão real Copiar e **saída resumida automática ao clipboard via xclip quando existente**, para colar de volta por Ctrl+V. Não repetir instalador antes de resolver ausência do arquivo. Não alterar outros arquivos.
