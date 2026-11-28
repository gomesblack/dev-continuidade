# DEVS NEXO — Estado principal de continuidade

## CHECKPOINT ATUAL — INSPEÇÃO ACEITA / FRONTEIRA INDEPENDENTE MANTIDA — 28/11/2026

Coordenação aceita e encerra a inspeção não invasiva no escopo autorizado (mandato bf8dae660ec38c2ed109d10c9339eea50adc567b consumido). Parecer atividades/CORVO-DEVS/PARECER-CHAT4-D07-FRONTEIRA-CACHE-v1.0-2026-11-28.md, commit c2cfd2e61a20e58fe95e301083710b421e5488b7, blob 16ff108db8152d9adb65ce4cc7313c25dfffa55a; checkpoint 6bf021fa786e8388c218c88e7c9671dbacb25f5d, blob fcd0e961611c4abb43b1238704faacc64e1c0c33; ambos relidos no commit e main. Evidência relatada pelo operador, não inspeção independente do host. Home 0750, ancestrais cache 0775, ACL adicionais ausentes nos existentes, nenhum outro UID comum com grupo pertinente identificado, 132 processos mesmo FSUID; DAC condicional contra terceiros comuns, insuficiente contra mesmo UID. Não prova ataque, ACL do cache removido, segurança futura ou causa da falha MCP anterior. Decisão técnica da coordenação: manter requisito de fronteira independente anterior à execução, inclusive para o ensaio sintético D07 no caminho atual; não aceitar exceção de confiança no UID/sessão por inferência. Não equivale a exigir proteção absoluta contra administrador/kernel comprometido; delimitar TCB e ameaças. Nenhuma nova arquitetura aprovada ou operação autorizada. Próxima ação única: encaminhamento manual ao Chat 3 para revisão arquitetural consultiva focalizada das alternativas D07 já previstas, priorizando mecanismo suportado de proteção pré-execução no Desktop (seleção/configuração, manifesto, executável, cadeia de resolução e substituição), identidade separada ou isolamento obrigatório quando compatível, com prova independente e negativos reais previstos, custo, dependências e reversão. Se não demonstrável, devolver bloqueio e comparar alternativa remota já condicionada, sem contratação, túnel ou fallback manual automático. Não repetir inspeção, não preparar 1.0.3, não reinstalar, não alterar guard/permissões, não executar servidor ou tarefa Work. V102-B parcial, reversão aceita, P2 parcial, V102-C/P3–P4 bloqueadas, D07 não homologado, G07/D05–D07 bloqueantes; demais aceites e bloqueios preservados, incluindo 22 arquivos e backup na reversão anterior (não rehash atual). Retorno ao Chat 1 para decisão específica antes de qualquer implementação.

**Registros abaixo são históricos quanto à próxima ação.**

## CHECKPOINT ATUAL — INSPEÇÃO DELIMITADA DA FRONTEIRA CACHE AUTORIZADA — 28/11/2026

Responsável autorizou expressamente neste Chat 1 de continuidade: “AUTORIZO LITERALMENTE”, em resposta à solicitação específica de inspeção não invasiva pelo Chat 4. Autorização restrita ao escopo do adendo de coordenação anterior (V102-B interrompida/reversão aceita): somente leitura dos metadados existentes dos ancestrais de /home/gomes até ~/.codex/plugins/cache/personal e pai exclusivo corvo-d07-probe se existente, modos, propriedade, ACL, montagem, grupos e credenciais efetivas pertinentes, com saída sanitizada e sem enumeração de outros plugins ou consulta externa de identidade. Não reinstalar, modificar guard, permissões, cache, marketplace, código ou gates, iniciar servidor/Desktop, enviar tarefa Work, contratar ou criar túnel. Preservar 22 arquivos e backup; V102-C e P3–P4 bloqueadas, D07 não homologado, G07/D05–D07 bloqueantes, demais aceites e bloqueios anteriores preservados. Inspeção AUTORIZADA, NÃO EXECUTADA. Próxima ação única: encaminhamento manual ao Chat 4 para inspeção conforme adendo anterior e retorno de parecer sanitizado à coordenação; sem nova implementação. Não inferir ACL do cache removido ou segurança futura.

**Registro anterior abaixo é histórico quanto à autorização; seus limites técnicos permanecem vigentes.**

## CHECKPOINT ATUAL — V102-B INTERROMPIDA / REVERSÃO ACEITA / FRONTEIRA DE CACHE AGUARDA INSPEÇÃO — 28/11/2026

[Relatório V102-B/D](../CORVO-DEVS/RELATORIO-CHAT4-D07-V102-B-D-v1.0-2026-11-28.md), commit 397fbc73b68d03ce96983c2b0a58e3ee90eee8a9 e checkpoint b9cc3fb7ea90cd9d3d225fcf2dc364c4cfd3f798 conferidos. Autorização expressa B/D recebida diretamente no Chat 4. V102-B parcialmente executada, instalação confirmada, inspeção interrompida por modo 0775 incompatível com guard; não negativa dinâmica nem prova de acesso terceiro. V102-D limitada a B aceita; 22 arquivos/backup intactos, três gates ausentes, ledgers vazios, marketplace restaurado, cache removido. Revisão consultiva prioriza proteção efetiva de ancestrais e ponto inicial de execução, não relaxar guard. Próxima ação única: autorização específica de inspeção somente leitura dos metadados existentes da cadeia de cache/ACL/grupos/credenciais pertinentes no Chat 1, depois Chat 4; sem reinstalação, mutação, servidor ou tarefa. Condições e fontes no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). V102-C e P3–P4 bloqueadas; P2 parcial, D07 não homologado; G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB, P0/P1 e V102-A nos escopos aceitos. Work condicionado, Tunnel condicionado, fallback não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 12f5109ce844b333c5bada5769ce07970952c73a.

## HISTÓRICO — V102-A ACEITA / V102-B COM REVERSÃO DELIMITADA AGUARDA AUTORIZAÇÃO — 28/11/2026

[Relatório V102-A](../CORVO-DEVS/RELATORIO-CHAT4-D07-V102-A-v1.0-2026-11-28.md), commit 181aa1301fdbf14325d939b35b98601b3ea5988a e checkpoint 1921a7563070603b1a95b561495f91953fcc7f1b conferidos. Autorização A recebida diretamente no Chat 4 e transcrita no relatório. V102-A aceita no escopo estático: derivado 1.0.2 preparado, oito arquivos, dois manifestos validados contra reprodução de schemas, oito negativos estáticos, server idêntico a 1.0.1, 14 hashes anteriores/backup/marketplace preservados, três gates ausentes. Parser real, execução/isolamento não demonstrados. V102-B recomendada, não autorizada, com V102-D limitada à reversão de B: instalação privada única, inspeção imediata de cinco arquivos/cache/executabilidade, três gates ausentes e encerramento/desinstalação/restauração delimitados. Sem tarefa Work, código executado manualmente ou servidor. Condições no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica neste Chat 1, depois Chat 4. V102-C e P3–P4 bloqueadas; P2 parcial, G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 1cc3decc22c83b72db4479edd2485622e7fa9db0.

## HISTÓRICO — PROPOSTA D07 1.0.2 ACEITA / V102-A AGUARDA AUTORIZAÇÃO — 28/11/2026

[Proposta focalizada D07 1.0.2](../CORVO-DEVS/PROPOSTA-CHAT4-D07-RESOLUCAO-1.0.2-v1.0-2026-11-28.md), commit b47bb753713c9e1fadd6f3c2e33d6df271341940 e checkpoint ddc9083c5fe13c4847278721418dd8e4d6324fdf conferidos. Proposta aceita tecnicamente, não implementada: portátil, entrada relativa, interpretador fixo, cwd PLUGIN_ROOT, derivado separado, gates ausentes, servidor 1.0.1 idêntico e bloqueio funcional preservado. V102-A recomendada, não autorizada: leitura localizada, preparação estática em D07-P2-RESOLUCAO-1.0.2, validação de schemas/regras públicas e invariantes, sem executar código de plugin ou alterar originais. V102-B/C bloqueadas; reversão D condicionada à autorização das operações futuras. Condições no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica V102-A neste Chat 1, depois Chat 4. P2 parcial; P3–P4 bloqueadas; G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 1f6880589872244819bec315094b9e1f857dcc29.

## HISTÓRICO — INSPEÇÃO INSTALADA ACEITA / DIVERGÊNCIA DE RESOLUÇÃO PORTÁTIL — 28/11/2026

[Parecer inspeção instalada](../CORVO-DEVS/PARECER-CHAT4-D07-INSPECAO-INSTALADA-v1.0-2026-11-28.md), commit 5c3adbf76b2786946b5ea5836093c03db96771e2 e checkpoint added46dea1ad3b4d48cb21580bbc4039ccb2267 conferidos. Inspeção/reversão aceitas; cache 1.0.1 localizado, quatro arquivos iguais, MCP presente e compatibilidade ausente, runtime não comprovado. Comparação documental Chat 1 identificou divergência de command absoluto frente ao normalizador público Codex e cwd absoluto relatado frente ao schema portátil; causa no Desktop instalado não demonstrada. Manter portátil, propor correção focalizada, não migrar por inferência. Próxima ação única: encaminhar manualmente ao Chat 4 para proposta consultiva de derivado separado e plano de teste, sem comandos Ubuntu ou alterações; critérios e fontes no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Não repetir instalação 1.0.1. P2 parcial, P3–P4 bloqueadas; G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 2b644e832af44413ade560215832ef5515c93115.

## HISTÓRICO — INSPEÇÃO DO PROBE 1.0.1 INSTALADO AUTORIZADA / CHAT 4 — 28/11/2026

Responsável autorizou expressamente inspeção do probe 1.0.1 no estado instalado, registro temporário, reinstalação privada, comparação de manifestos/cache e reversão delimitada, com ambos os gates ausentes e bloqueio de inicialização do servidor. Autorização integral e limites no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md), parecer-base be8d60cdfa811410bca15fa65c18d47c228e5dbb. Inspeção AUTORIZADA, NÃO EXECUTADA. [Parecer diagnóstico MCP](../CORVO-DEVS/PARECER-CHAT4-D07-DIAGNOSTICO-MCP-v1.0-2026-11-28.md) preservado; causa indeterminada, P2 parcial, descoberta/isolamento pendentes. Próxima ação única: encaminhar manualmente ao Chat 4, verificar bloqueio antes de instalar, coletar evidência imediata e reverter; possível tentativa automática do launcher deve falhar fechado, não autoriza servidor. Sem alteração do código, nova tarefa Work, execução do servidor, contratação, túnel ou P3–P4. G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 3416b08a0ed4c1aa4c852ffc1d706ed346a92772.

## HISTÓRICO — DIAGNÓSTICO MCP ACEITO INCONCLUSIVO / INSPEÇÃO INSTALADA AGUARDA AUTORIZAÇÃO — 28/11/2026

[Parecer diagnóstico MCP](../CORVO-DEVS/PARECER-CHAT4-D07-DIAGNOSTICO-MCP-v1.0-2026-11-28.md), commit d0d91e83a89bbc0a603527eb829cfeda6898e390 e checkpoint d8ca1eb145453c140b707b01a62aeaaddd19debc conferidos. Diagnóstico de leitura concluído e aceito na coleta, causa raiz indeterminada: cache residual ausente, journal indisponível, três arquivos e três correspondências heurísticas de registro, nenhum indicador específico MCP. P2 parcial; descoberta/isolamento não validados. Inspeção do derivado 1.0.1 no estado instalado recomendada, não autorizada: gates ausentes, verificação prévia de bloqueio do servidor, registro/reinstalação privados temporários, comparação imediata cache/manifestos, reversão delimitada. Sem nova tarefa Work ou servidor; possível tentativa automática do launcher deve falhar fechado, não se presume ausência de subprocesso. Condições no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica neste Chat 1, depois Chat 4. Não repetir testes suficientes. P3–P4 bloqueadas; G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 6839ed09083c77f2f40c8e2f87220e9dee17b892.

## HISTÓRICO — DIAGNÓSTICO DE CARREGAMENTO MCP AUTORIZADO / CHAT 4 — 28/11/2026

Responsável autorizou expressamente somente leitura do cache residual corvo-d07-probe e indicadores sanitizados de carregamento; autorização integral e limites no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md), parecer-base 36e924a6fb5422dad71aa0944c7b37c6cdb5456c. Diagnóstico AUTORIZADO, NÃO EXECUTADO. [Relatório P2-DESCOBERTA](../CORVO-DEVS/RELATORIO-CHAT4-D07-P2-DESCOBERTA-v1.0-2026-11-28.md) preservado. P2 parcial, complemento encerrado com reversão aceita e descoberta/isolamento não validados; hipótese cache/manifesto, causa indeterminada. Próxima ação única: encaminhar manualmente ao Chat 4 para inspeção restrita e retorno de evidências ou lacuna, sem reinstalação, alteração de arquivos, início de servidor, nova tarefa Work, contratação ou túnel. P3–P4 bloqueadas; G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 0b33a63e3972c00900f60feb7a2f0162ad785a77.

## HISTÓRICO — P2-DESCOBERTA ENCERRADO SEM VALIDAÇÃO / DIAGNÓSTICO AGUARDA AUTORIZAÇÃO — 28/11/2026

[Relatório P2-DESCOBERTA](../CORVO-DEVS/RELATORIO-CHAT4-D07-P2-DESCOBERTA-v1.0-2026-11-28.md), commit 0c28844d6982bb59f8a32d274c8fdf6bba707c5a e checkpoint 3c14c02dee483fd35c730322e6057bc1e2b6c2ef conferidos. Autorização expressa recebida no Chat 4 e transcrita no relatório. Aceite do encerramento/reversão, não da descoberta. P2 parcial; instalação 1.0.1 e uma tarefa Work observadas, nenhum launch/initialize/tools/list observado, causa indeterminada. Marketplace original e 14 arquivos preservados conforme relato; cache/configuração interna não auditados. Diagnóstico somente leitura recomendado, não autorizado, restrito a eventual cache residual do probe e indicadores sanitizados específicos de carregamento, sem nova instalação/tarefa/servidor/mutação; critérios no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica neste Chat 1, depois Chat 4. Não repetir tentativa. P3–P4 bloqueadas; G07/D05–D07, B1–B5, demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB, P0/P1 nos escopos aceitos. Work candidato, Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob 65cdbb63da919bcb7bb97dff021b1a182273461c.

## HISTÓRICO — D07 P2 ACEITE PARCIAL / P2-DESCOBERTA AGUARDA AUTORIZAÇÃO — 28/11/2026

[Relatório Chat 4 D07 P2](../CORVO-DEVS/RELATORIO-CHAT4-D07-P2-v1.0-2026-11-28.md), commit ad44a7bff14a7c9832bb78ca81ac2dd29a2fe356 e checkpoint 07f0a30aff8a593c9a45318c945e356469ec9566 conferidos. Autorização P2 expressa recebida no Chat 4, transcrita no relatório. P2 parcialmente aceita: registro, instalação privada Plus, seleção Work, desinstalação e restauração byte a byte do marketplace comprovados no escopo observado; comunicação, descoberta e isolamento em execução pendentes. Nenhuma chamada funcional observada. Hipótese início por tarefa ainda não comprovada. P2-DESCOBERTA recomendado, não autorizado: derivado isolado preservando P1, sem fixture acessível e com tools/call bloqueada tecnicamente, registro privado único, uma tarefa Work local somente descoberta, observabilidade sanitizada, encerramento/reversão obrigatórios; ver [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica do responsável neste Chat 1, depois Chat 4. P3–P4 bloqueadas, não repetir verificações suficientes; G07/D05–D07, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02, M-B, LAB e P0/P1 nos escopos aceitos. Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob ce83beaf842d12ecc986c0a0636078210727a8f1.

## HISTÓRICO — D07 P1 ACEITA / P2 AGUARDA AUTORIZAÇÃO — 28/11/2026

[Relatório Chat 4 D07 P1](../CORVO-DEVS/RELATORIO-CHAT4-D07-P1-v1.0-2026-11-28.md), commit 7c87b00d5123c95617f3ac4965342b28b1c3e671 e checkpoint 0de2230d3b40d5fbab8b1ff8e5a3ee0d56811f57 conferidos. P1 concluída e aceita no escopo estático, sete arquivos preparados, 13 baselines intactas, sintaxe OK, metadados marketplace/configuração iguais, sem execução ou instalação. P2 recomendado, não autorizado: inspeção estrutural, backup e registro privado de uma única entrada de prova, ativação temporária, fronteira efetiva e descoberta no Work local, sem tools/call, com encerramento/reversão de segurança delimitados. Condições no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica P2 neste Chat 1, depois Chat 4; P3–P4 bloqueadas. Gate não garante revogação instantânea; encerrar processo após P2, não manter ativação aguardando retorno. P0/LAB/M-B aceites preservados, G07/D05–D07 bloqueantes, B1–B5 e demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02 nos escopos aceitos. Tunnel condicionado, fallback manual não aprovado. Nenhuma operação local nesta coordenação. Baseline blob ce2a79e94a710752490821cb65f3dc7396d64ce2.

## HISTÓRICO — D07 P1 AUTORIZADA / CHAT 4 — 28/11/2026

Responsável aprovou Work Desktop como cliente candidato e autorizou exclusivamente P1 isolada, conforme autorização integral e limites no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md), parecer-base 04732e3db0d3ebda57df8cb76e3696603040c5bd. [Parecer P0](../CORVO-DEVS/PARECER-CHAT4-D07-P0-v1.0-2026-11-28.md) preservado. P1 AUTORIZADA, NÃO EXECUTADA; destino D07-PROVA-MINIMA-01, preparação estática de servidor/launcher/fixture/manifesto de prova e integridade, sem marketplace existente, instalação de plugin, início de servidor ou P2–P4. Direitos de instalação e comunicação Work local pendentes; Tunnel condicionado, fallback manual não aprovado. Próxima ação única: encaminhar manualmente ao Chat 4 para P1 e retorno de relatório, antes de autorização própria P2–P4. P0 e LAB-G07-01 encerrados nos escopos aceitos; G07/D05–D07 bloqueantes, B1–B5, demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados, G01/G12/G02 e M-B nos escopos aceitos. Nenhuma contratação, túnel, migração, implantação ou operação local neste Chat 1. Baseline blob c8923a64d439c8acac1406e9f3661aae639ec555.

## HISTÓRICO — D07 P0 ACEITO / P1 AGUARDA AUTORIZAÇÃO — 28/11/2026

[Parecer Chat 4 D07 P0](../CORVO-DEVS/PARECER-CHAT4-D07-P0-v1.0-2026-11-28.md), commit cf5b85f132241363f5d226b1cdde8fa6f173efb5, e checkpoint 2461d75a0ca986b4fd3c068ecbb819fc5fc1e08e conferidos. P0 concluído no escopo de inspeção. Ubuntu 24.04.5 LTS amd64, Desktop 26.1117.41037, Work, marketplace e Plus observados; direitos de instalação privada e comunicação local ainda não comprovados. Coordenação aprova Work Desktop local como cliente candidato revisado para D07, não substituição definitiva de Chat comum. Tunnel condicionado, sem fallback automático. P1 recomendado, não autorizado; somente preparar bancada D07-PROVA-MINIMA-01 isolada, sem editar catálogo/configuração existente ou iniciar servidor. Condições no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorização específica P1 neste Chat 1, depois Chat 4; P2–P4 bloqueados. LAB-G07-01 encerrado no escopo local, G07/D05–D07 bloqueantes, B1–B5, demais G/H/V/AG e M-C–M-H preservados, H1–H7 não autorizados, G01/G12/G02 e M-B nos escopos aceitos. Nenhuma instalação, contratação, túnel ou nova operação. Baseline blob 64bf4c3fcfcfec5234298ae236f7661e0c15a06a.

## HISTÓRICO — D07 P0 AUTORIZADO / CHAT 4 — 28/11/2026

Responsável autorizou expressamente apenas P0: inspeção de compatibilidade Ubuntu, ChatGPT Desktop, MCP stdio local, permissões e custos. Autorização integral e limites no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md), parecer-base 51f43a06790f8578c4fc2dd061ddf9732ff65e1c. [Plano D07](../CORVO-DEVS/PLANO-CHAT4-D07-PROVA-MINIMA-MCP-v1.0-2026-11-28.md) preservado. P0 AUTORIZADO, NÃO EXECUTADO; Desktop preferência condicional, Tunnel condicionado sem fallback automático. P1–P4 bloqueados até autorização própria; nenhuma instalação, configuração, túnel, contratação ou alteração produtiva autorizada. LAB-G07-01 encerrado localmente, G07/D05–D07 bloqueantes, B1–B5, demais G/H/V/AG e M-C–M-H preservados, H1–H7 não autorizados, G01/G12/G02 e M-B nos escopos aceitos. Próxima ação única: encaminhar manualmente ao Chat 4 para inspeção somente leitura e parecer de elegibilidade, custos, lacunas e operações exatas para decisão posterior. Nenhuma inspeção local neste Chat 1. Baseline blob 267c07df91595b8c55df60c75b01067221015cb1.

## HISTÓRICO — D07 PLANO FAVORÁVEL / P0 AGUARDA AUTORIZAÇÃO — 28/11/2026

[Plano Chat 4 D07 v1.0](../CORVO-DEVS/PLANO-CHAT4-D07-PROVA-MINIMA-MCP-v1.0-2026-11-28.md), commit 004f1be0fa66e3120e94c97806517c0532140cd6, e checkpoint 113f8a6bdf6bc4180090fd48283d360c98f3f923 conferidos. Coordenação favorável à proposta escalonada, prioridade condicional Desktop + Chat local + MCP stdio privado; Tunnel candidato condicionado, sem fallback automático. Elegibilidade Ubuntu, cliente, Plus/workspace, direitos e custos não comprovados. P0 recomendado exclusivamente leitura das lacunas pertinentes, aguarda autorização expressa do responsável; P1–P4 bloqueados até nova autorização do caminho confirmado. Ver [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Próxima ação única: autorizar P0 neste Chat 1 e somente depois encaminhar ao Chat 4. LAB-G07-01 encerrado no escopo aceito, G07/D05–D07 bloqueantes, B1–B5, demais G/H/V/AG, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02 e M-B nos escopos aceitos. Nenhuma nova operação, instalação, conexão, túnel ou implantação. Avaliação documental, não inspeção independente da conta/host. Baseline blob c96dba02bd87ab4cc1666076cc4d117ab9882b9b.

## HISTÓRICO — LAB-G07-01 ACEITE TÉCNICO FINAL DELIMITADO / D07 — 28/11/2026

[Complemento LAB-G07-01](../CORVO-DEVS/RELATORIO-CHAT4-LAB-G07-01-COMPLEMENTO-v1.0-2026-11-28.md), commit a02e61748cf9c21923c69cf9e62f8e05a1ce5298, e checkpoint 9ad64d860868471b87fe5241984a93528ac08c3d conferidos. Coordenação aceita tecnicamente o laboratório local delimitado A/B, leitura fictícia, política serializada, autoridade/launcher confiáveis. L0–L6 e complementos aceitos nos respectivos alcances, L6 reteste PASS após correção do lançador, não do Core/MCP/autoridade. Limites de prova, integridade e proveniência explícitos no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md). Não repetir bancada. G07/D05–D07 bloqueantes; B1–B5, demais G/H, V/AG e M-C–M-H preservados; H1–H7 não autorizados. G01/G12/G02 e M-B aceitos nos escopos anteriores. Próximo portão D07: Chat 4 preparar plano consultivo de prova mínima ChatGPT↔MCP local com fixture inócua, compatibilidade, direitos, custos, autenticação, evidências, impacto e rollback, sem execução/configuração; retornar ao Chat 1 para decisão e autorização específica. Tunnel condicionado, fallback manual não aprovado; nenhuma autorização de nova operação nesta rodada. Baseline blob d164a37e404da91d5de3364fea1c0f53bd01196b.

## HISTÓRICO — LAB-G07-01 VALIDADO LOCALMENTE EM ESCOPO DELIMITADO — 27/11/2026

[Entrega Chat 4 v1.0](../CORVO-DEVS/RELATORIO-CHAT4-LAB-G07-01-v1.0-2026-11-27.md), commit 9ed3737ddcc208d5c494c41b5946aca86f99d85c e checkpoint 9baf3b5d03f71a560900e5e2425b5b891666863c conferidos; todos casos programados PASS, três leituras sintéticas autorizadas, zero efeitos indevidos detectados, baselines e subprocessos rastreados preservados conforme relatório. Aceite local delimitado; L3 e L6 parciais; L0/L4/L5 limites preservados. **Próxima ação única:** Chat 4 complementar L3/L6 (expiração temporal, credenciais válidas cruzadas, indisponibilidade efetiva, intenção alterada) e lacunas materiais de correlação/fronteira/schema, recuperando primeiro evidência existente; sem repetir testes suficientes. Ver [checkpoint CORVO](../CORVO-DEVS/ESTADO.md) para escopo e critérios. Autorização vigente exclusivamente LAB-G07-01; nenhuma ampliação. G07/D05–D07 bloqueantes; B1–B5, demais G/H, M-C–M-H preservados, H1–H7 não autorizados; G01/G12/G02 aceites delimitados, M-B parcial aceita. Tunnel condicionado, fallback manual não aprovado. Nenhuma intervenção local neste Chat 1. Baseline blob 45f26c19ab8f98fefff8ce008f9cc71f03462155.

## HISTÓRICO — G07 / LAB-G07-01 AUTORIZADO — 27/11/2026

Responsável aprovou expressamente arquitetura candidata e autorizou exclusivamente preparo/execução do LAB-G07-01 pelo Chat 4 em bancada isolada com identidades/recursos fictícios, sem alteração produtiva, instalação, túnel, migração ou implantação. Autorização integral e encaminhamento no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md), parecer-base c0b6cfec585791900c58671242c3d5e6c457ad74. LAB-G07-01 AUTORIZADO, NÃO EXECUTADO; pré-condições e testes L0–L6 conforme [parecer Chat 3](../CORVO-DEVS/PARECER-CHAT3-G07-D05-D07-v1.0-2026-11-27.md). Executor autenticado, Gateway obrigatório e stdio inicial aprovados como arquitetura candidata; Tunnel posterior condicionado e fallback manual não aprovado. Não confundir autorização de bancada com validação ou autorização das demais atividades M-C–M-H. G07/D05–D07 bloqueantes, B1–B5 e G/H remanescentes preservados, H1–H7 não autorizados. G01/G12 e G02 aceitos nos limites anteriores; M-B parcial aceita. Próxima ação única: encaminhar manualmente ao Chat 4 — Verificação e Engenharia — para etapa 0, precondições e execução dentro do escopo, com relatório para Chat 1. Parar diante de necessidade de instalação, elevação, contas persistentes ou mudança de permissões, sem pedir novamente autorização da bancada já concedida. Nenhuma alteração local nesta rodada. Baseline blob 5a2f3fd242e11a84f14b7bb3cd6ac58e659157be.

## HISTÓRICO — G07 / LAB-G07-01 PARECER FAVORÁVEL — 27/11/2026

Entrega Chat 3 521b2d7b8b3b39eeccc74d105212adeaec63a27e e [parecer G07/D05–D07 v1.0](../CORVO-DEVS/PARECER-CHAT3-G07-D05-D07-v1.0-2026-11-27.md) conferidos, conteúdo idêntico ao commit de origem 92fb0e592dc6ed03367a97c201b7812646dff8f6. Coordenação favorável à arquitetura candidata Executor autenticado/Gateway obrigatório/stdio inicial; Tunnel condicionado, fallback manual não aprovado. LAB-G07-01 L0–L6 tecnicamente favorável, PREPARADO, não executado; autorização específica pendente. Condições e limites no [checkpoint CORVO](../CORVO-DEVS/ESTADO.md): bancada local descartável com duas identidades/recursos sintéticos, controles reais, zero dados/credenciais reais, sem driver produtivo, instalações ou alterações do host sem aprovação própria. G07 e D05–D07 não homologados, B1–B5 e demais G/H preservados; M-C–M-H não liberadas, G01/G12 e G02 nos escopos aceitos, M-B parcial aceito. Próxima ação única: responsável autorizar LAB-G07-01 neste Chat 1 antes de encaminhamento manual ao Chat 4. Nenhum teste, túnel ou alteração operacional. Baseline blob d63a6c6bc882fa7fa313687b938d050a80fb5151.

## HISTÓRICO — PARECER G07/D05–D07 PREPARADO — 27/11/2026

[Entrega Chat 3 → Chat 1](../CORVO-DEVS/PARECER-CHAT3-G07-D05-D07-v1.0-2026-11-27.md), commit `92fb0e592dc6ed03367a97c201b7812646dff8f6`, blob `0c9ccb22f9e9b657a9cd0e9011188ec8ebc8415d`, conferidos. Recomendação local-first: identidade técnica individual no Executor, Gateway obrigatório, stdio para primeira prova, túnel posterior condicionado; fallback externo manual se origem exclusiva do plugin não puder ser provada, sujeito à decisão expressa. LAB-G07-01 candidato isolado, não executado. G07/D05–D07 seguem bloqueantes; não liberar corpus/efeitos. G01/G12 e G02 aceites delimitados preservados, demais G/H, B1–B5 e M-C–M-H inalterados. Nenhum teste ou alteração operacional.

**Próxima ação única:** Chat 1 apreciar o parecer e decidir sobre autorização específica do laboratório pelo responsável; não retomar Chat 4 antes disso. Histórico abaixo não constitui ordem vigente.


## HISTÓRICO — ORDEM DOS PORTÕES APÓS ACEITE M-B DELIMITADO — 27/11/2026

G01/G12 concluídos no escopo documental/comportamental aceito em 26/11, G02 homologado apenas documentalmente. Aceites e ressalvas originais preservados. Autorização expressa posterior de retomada M-B não invasiva (26/11, 19h25, registrada no CORVO) superou a suspensão anterior exclusivamente para inspeção; [relatório M-B v1.0](../CORVO-DEVS/RELATORIO-CHAT4-M-B-v1.0-2026-11-27.md), commit f3a24fa31804045e8a4f0881b947bd8c007fc966, aceito pela coordenação como inspeção parcial documentada, sete trilhas e 26 AG, nenhuma nova validação operacional. Rodada de inspeção acessível encerrada, lacunas remanescentes explícitas, sem declarar inventário exaustivo.

**Prioridade seguinte:** G07 (isolamento/credenciais) articulado com D05/D06/D07 do CORVO. Chat 3 — Pesquisa e Tecnologia — preparar decisão técnica focalizada de identidade, exclusividade de rota e transporte, reaproveitando pacote anterior e evidências M-B; sem repetir pesquisas suficientes, sem criar conexões ou testar operações. Ver [checkpoint CORVO](../CORVO-DEVS/ESTADO.md) para critérios, sequência e retorno manual. G03–G06 lacunas próprias, G11 após isolamento para cópia privativa (Alan antes de Lamport), G08/G09 H1–H7 dependem de autorização do piloto, G10 fechamento por evidência; nenhum portão reclassificado. M-C–M-H bloqueadas; D01 arquitetural, D05–D07 e B1–B5 preservados. Nenhuma nova inspeção local, implantação, migração ou alteração de plugins/permissões autorizada por este parecer. Não acessar Drive. **Próxima ação única:** encaminhar manualmente ao Chat 3 a tarefa consultiva delimitada e receber parecer para decisão do Chat 1. Histórico abaixo preserva fechamento G01/G12 sem modificá-lo. Baseline blob 2846ce0c986996f8cad8f97195d16f4f2fdb4f7e.

## HISTÓRICO — CHECKPOINT — G01/G12 FECHAMENTO FORMAL DELIMITADO — 26/11/2026

**Aceite expresso do responsável, Chat 1, 26/11/2026:**
> Aprovo o fechamento de G01/G12 no escopo documental e comportamental comprovado, aceitando as ressalvas visuais R3–R5 e R7 como limitações registradas, sem repetir os testes.
>
> Preservo os demais portões pendentes, H1–H7, os bloqueadores operacionais e a suspensão M-B. Este aceite não autoriza implantação ou migração.

**Decisão:** revisão G01/G12 CONCLUÍDA no escopo documental e comportamental comprovado, por aceite expresso, conforme plano v1.1 e parecer Chat 1 no commit cde59c80d4a5fb12cf903eb23133cb3676e01400. G01: nova divisão DEVS engenharia / ESTÚDIO produção criativa, sem herança de acesso, aprovada nos cenários. G12: persistência documental v3.7, correções NEXO 1.2.2 e regressões avaliadas, referências coerentes. R0–R8 aceitos nos respectivos escopos: R0/R1 documentais, R2/R6 comportamentais e visuais, R3–R5 conteúdo em turno agrupado e R7 conteúdo com ressalvas de proveniência visual individual expressamente aceitas; R8 documental com ressalvas P4 resolvidas. Não equiparar aceite de limite a prova visual ausente, teste cego, ativação persistente, runtime, roteamento interno, ACL ou validação produtiva. P4 e P4-D1–D5 concluídos documentalmente, conforme [relatório de aplicação](../../testes/G01-G12-REG04-P4-APLICACAO-2026-11-26.md), commits 7b2b5d04751ca2ef028cf0b7745efe0fd3de4d0c e 32f50578f1e9d660bb7e90f56229ff5ac4a2743c. Nenhum teste reexecutado. Protocolo v1.2 vigente documentalmente, contrato v1.1.1 aprovado e aplicado documentalmente NÃO homologado operacionalmente, plano v1.1 referência; estados históricos desses documentos devem ser lidos à luz deste checkpoint posterior. Não alterar critérios ou versões normativas nesta rodada.

**Limites e estado remanescente:** G02 homologado apenas no cenário documental; G03/G04 parciais; G05–G11 preservados nos estados já registrados no plano/checkpoints (G07 NÃO homologado); H1–H7 pendentes e não autorizados nesta rodada; P5 não reaberto. Não declarar homologação integral DEVS NEXO. D01 aprovada arquiteturalmente, D05–D07 bloqueantes e B1–B5 pendentes; demais decisões CORVO preservadas. M-B local continua suspensa por determinação expressa; fechamento G01/G12 não autoriza retomada, implantação, migração, alteração de plugin, configuração ativa, Ubuntu ou permissão. Sem acesso Drive/corpus privado. 

**Próxima ação:** nenhuma pendência de encerramento da revisão G01/G12; não repetir testes nem solicitar novamente o aceite. Na próxima retomada do DEVS NEXO, consultar este checkpoint e deliberar a sequência dos portões remanescentes no escopo já aprovado, preservando a suspensão M-B até decisão expressa compatível com o bloqueio de escopo. Nenhuma nova frente iniciada nesta rodada.

Baseline blob f4802420b2d0da2b034671f412d884b72d0fa8d8; histórico preservado abaixo.

## HISTÓRICO — CHECKPOINT — PARECER FINAL P4 / ACEITE DELIMITADO G01-G12 — 26/11/2026

**Recebimento e prova:** relatório [P4 aplicação](../../testes/G01-G12-REG04-P4-APLICACAO-2026-11-26.md), blob d73d40797cc1660250d843e6c8f32243b050736d; aplicação 7b2b5d04751ca2ef028cf0b7745efe0fd3de4d0c e entrega final 32f50578f1e9d660bb7e90f56229ff5ac4a2743c conferidas, esta última era head de main. Quatro registros finais relidos em main e commit, iguais. Três documentos finais relidos nos dois commits: protocolo v1.2 blob 96ccc303976b50da1b4ee631d280ddb3f5b88f8f, contrato v1.1.1 b41aaf35e26933c8d94e71db93a3da2f2adbd157, plano v1.1 1dc7e8cab12f65f9c7d27bc81a54aea63882b717. Comparações independentes: sete H da v1.1 iguais, doze critérios G da v1.0 iguais, seção G02 igual; 13 linhas antigas do índice ausentes, cinco substituições literais e oito adaptadas ao estado de aplicação conforme relatório (conferência dirigida, não nova auditoria integral de links). Único cabeçalho de prioridade. Diff acumulado desde 2ab711624fefaabe7a6e41eebb1fa1a1ea1ef820 limitado a sete arquivos (três documentos finais, três registros de continuidade, relatório), sem remoção de originais/minutas. P4-D1–D5 aprovados documentalmente pela frente; aceite da coordenação ratificado. R8 ressalvas de precedência e redação tratadas. Não há motivo para reabrir P4, R0–R7 ou G02.

**Parecer G01/G12:** nova divisão DEVS engenharia / ESTÚDIO criação, sem herança de acesso, demonstrada nos cenários registrados; v3.7 persistida documentalmente segundo R1; regressões de arquitetura, transferência e autorização favoráveis nos escopos avaliados; protocolo/contrato/plano reconciliados. G01 e G12 APROVADOS NO ESCOPO DOCUMENTAL E COMPORTAMENTAL AVALIADO; não equivale a homologação geral, prova de runtime, ACL ou segurança operacional. R0/R1/R2/R6 aceites preservados, R8 aprovado documentalmente após P4. R3–R5 aprovados no conteúdo em turno agrupado, captura geral da sessão e transcrições separadas, sem captura individual; R7 aprovado no conteúdo, texto integral fornecido e registrado, sem captura individual confirmada, contexto prévio/wrapper limita independência. Nenhuma regressão crítica identificada no conteúdo analisado. Ausência de imagem individual é lacuna de proveniência, não reprovação do conteúdo. Não inventar captura, não chamar sessões de teste cego, não alegar nova seleção ou persistência interna. Considero os registros suficientes para recomendar fechamento da revisão delimitada sem repetir testes. Entretanto, plano v1.1 exige evidência existente ou decisão explícita do responsável sobre limite de aceite visual: não dispensar esse requisito por inferência. **Fechamento formal G01/G12 pendente somente dessa decisão de limite no escopo revisado**, não de execução de piloto, ACL ou novos testes já aprovados. Não declarar resultados parciais homologados integralmente. 

**Próxima ação única:** obter decisão expressa do responsável aceitando o fechamento G01/G12 no escopo documental/comportamental comprovado, mantendo as lacunas de evidência visual R3–R5/R7 como limitações registradas e sem ampliar o aceite para runtime/ACL/segurança ou piloto. Se desejar prova individual, recuperar apenas capturas existentes, sem repetir teste. Registrar decisão e verificar gravação. H1–H7 pendentes e não autorizados; G02 documental preservado, G03/G04 parciais, G07 não homologado, outros portões não reclassificados; P5 não reaberto. M-B continua suspensa conforme instrução atual, mesmo após eventual aceite G01/G12 até decisão de retomada compatível com bloqueio de escopo vigente. D01 aprovada, D05–D07/B1–B5 preservados. Nenhuma alteração Ubuntu, plugin, permissões, implantação, migração ou configuração ativa. 

Baseline blob 90465f3e70f7d479f96c9f7e5acbb024da6ebe95; histórico anterior preservado abaixo.

## HISTÓRICO — CHECKPOINT — P4 CONCLUÍDO DOCUMENTALMENTE / G01-G12 ABERTOS — 26/11/2026

**Evidência:** [relatório P4-D1–D5](../../testes/G01-G12-REG04-P4-APLICACAO-2026-11-26.md); commit de aplicação 7b2b5d04751ca2ef028cf0b7745efe0fd3de4d0c, pai 2ab711624fefaabe7a6e41eebb1fa1a1ea1ef820, seis arquivos relidos no commit e main, conteúdos iguais. D1–D5 aprovados no escopo documental. Protocolo v1.2 vigente, contrato v1.1.1 aprovado documentalmente não homologado, plano v1.1 referência; 7 H/12 G e seção G02 preservados, 13/13 substituições do índice verificadas, fontes originais e minutas intactas. R8 ressalvas P4 tratadas; não equivale a prova operacional. Autorização expressa do responsável e limites registrados.

**Estado:** P4 CONCLUÍDO documentalmente; G01/G12 prioritários e abertos até decisão de aceite e tratamento explícito das ressalvas visuais R3–R5/R7. H1–H7 pendentes e não autorizados nesta rodada; G02 preservado, G03/G04 parciais, G07 não homologado. P5 não reaberto; M-B suspensa, D01/D05–D07/B1–B5 preservados. Sem novos testes R0–R7/G02, Ubuntu, plugins, ACL, migração ou implantação. **Próxima ação única:** Chat 1 avaliar aplicação e verificação P4 e decidir tratamento das ressalvas de evidência e aceite G01/G12. Histórico anterior preservado.

## HISTÓRICO — CHECKPOINT — P4 APLICADO DOCUMENTALMENTE, CONFERÊNCIA PÓS-COMMIT — 26/11/2026

**Autorização expressa:** responsável aprovou as quatro minutas P4 e autorizou aplicação documental controlada no GitHub privado, preservando originais/histórico, e P4-D1–D5. Proibidos plugins, Ubuntu, permissões, implantação, migração e piloto H1–H7. Base 2ab711624fefaabe7a6e41eebb1fa1a1ea1ef820; minutas aprovadas no commit eb2deceef43cf4ad4285bd2a819bb701ef6a8b2e.

**Aplicação:** [protocolo v1.2](../../configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2.md) vigente documentalmente, [contrato v1.1.1](../../contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1.md) aprovado documentalmente, não homologado, [plano v1.1](../../testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1.md) referência revisada. Índice reconciliado com 13 substituições aprovadas, rótulos adaptados à promoção efetiva e único cabeçalho corrente. Originais e minutas intactos; cláusula explícita ADR-005 §5 de comparação e ACL comprovadas antes de cópia privativa preservada. Não implica mudança de instruções ativas ou migração. R0–R7/G02 preservados; R8 núcleo aprovado, revisão dirigida das ressalvas após commit. H1–H7, G01/G12 integrais pendentes; M-B suspensa. **Próxima ação única:** concluir P4-D1–D5 pós-commit e registrar parecer para Chat 1. Histórico anterior preservado; rótulos de checkpoints antigos classificados como histórico.

## HISTÓRICO — CHECKPOINT — P4 PARECER FAVORÁVEL, AUTORIZAÇÃO ESPECÍFICA PENDENTE — 26/11/2026

Recebimento confirmado: commit eb2deceef43cf4ad4285bd2a819bb701ef6a8b2e, branch main no momento da revisão. [Parecer P4](../../testes/G01-G12-REG04-P4-PARECER-CHAT1-2026-11-26.md), blob 6a47fccd88b1c5d941ad38a07d8c594280f1aab2. Chat 1 relê as quatro minutas e suas bases, confirma igualdade entre commit e main para minutas, bases examinadas, parecer e registros correntes. Aprovação técnica para aplicação documental controlada, NÃO autorização do responsável nem aplicação efetiva: protocolo v1.2 candidato blob 7928b05262efdf082b719726896c4525f6c46e77; contrato v1.1.1 candidato b4a4766297716af9c90366247d2cc326c89bd5ab; plano v1.1 candidato 3f8b05f5e3efd6eb7ac75fa2f11c70b6e7b685da; patch índice dfe681f66039673d6fc40929ab8b7b15cd678bc5. Comparações independentes: 7/7 H da v1.1 literalmente iguais, 12/12 critérios G iguais, seção G02 igual; 13/13 substituições exatas únicas no índice então vigente e reversão integral simulada igual à base. Precedência ADR-005 correta; fases Alan/Lamport independentes. Preservar exigência ADR-005 §5 de comparação e ACL comprovadas ANTES de cópia privativa; esclarecimento não autoriza migração. Nenhum teste operacional ou G02/R0–R7 repetido.

Condições de aplicação: obter autorização específica única do responsável para promover somente as revisões documentais P4 no repo privado. Reler SHA/head e reconciliar contribuições posteriores. Preservar originais e minutas históricas; criar versões finais documentais identificáveis, sem reescrever evidência histórica. Atualizar rótulos e referências recíprocas (protocolo v1.2 vigente após decisão; contrato v1.1.1 aprovado documentalmente, NÃO homologado; plano v1.1 referência documental revisada; v1.0/v1.1 anteriores conforme histórico); não manter textos de minuta "não aplicado" como estado vigente após promoção, nem promover piloto por inferência. Ajustar 13 substituições conforme situação efetiva e preservar um único cabeçalho de prioridade e próxima ação corrente. Os dois cabeçalhos de prioridade identificados no índice da entrega são tratados como histórico no adendo de coordenação, sem aplicar patch normativo P4 nesta rodada. Executar P4-D1–D5 após aplicação e revisão direcionada da ressalva R8, confirmar diff, commit e releitura em main. Sem ampliação de escopo. R0–R7/G02 preservados; ressalvas visuais R3–R5/R7 explicitamente pendentes de evidência existente ou decisão de limite; H1–H7 não executados, P5 não reaberto, G01/G12 ainda abertos. M-B suspensa; D01 aprovada, D05–D07/B1–B5 preservados. Não alterar plugins, instruções ativas, Ubuntu, ACL, Drive, implantação ou migração. Próxima ação única: responsável autorizar especificamente a aplicação documental P4; coordenação poderá efetuar a aplicação controlada e verificação direcionada dentro desse escopo, sem repetir preparação ou testes aprovados.

Baseline blob 45430cb3eb7f097b679b75a890cab2409c65fd64; histórico preservado abaixo.

## HISTÓRICO — CHECKPOINT — P4 PREPARADO, NÃO APLICADO — 26/11/2026

**Registro:** [parecer P4](../../testes/G01-G12-REG04-P4-PARECER-CHAT1-2026-11-26.md); [protocolo v1.2](../../configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.2-CANDIDATA.md), [contrato v1.1.1](../../contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1.1-CANDIDATA.md), [plano v1.1](../../testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.1-CANDIDATA.md), [reconciliação índice](../../propostas/INDICE-RECONCILIACAO-P4-v0.1-CANDIDATA.md), todas minutas candidatas não aplicadas. Comparações estáticas: 7 H e 12 critérios G preservados literalmente, G02 idêntico, contrato seções 1–4/6–8 iguais; índice 13 substituições simuladas não aplicadas. R8 núcleo aprovado pelo Chat 1; P4 ainda pendente. R0–R7/G02 não repetidos; ressalvas visuais R3–R5/R7 preservadas; H1–H7 não executados, P5 não reaberto.

**Próxima ação única:** Chat 1 avaliar minutas e obter autorização específica do responsável para aplicação documental; não promover candidatos por inferência. G01/G12 prioritários e abertos, M-B suspensa; sem alteração Ubuntu/plugins, migração ou piloto. Baseline blob 713a149a204de737dedfeec0d9dc995ae5c567d3. Histórico abaixo preservado.

## HISTÓRICO — CHECKPOINT — PARECER CHAT 1 R6–R8 E ENCAMINHAMENTO P4 — 26/11/2026

**Recebimento:** [relatório R6–R8](../../testes/G01-G12-REG04-R6-R8-RELATORIO-CHAT1-2026-11-26.md), commit afe3a0f82dfd54eeac6444a73d068dbf52fe0b30, blob 61cf8ece9e80552f35ab054dcda32792308c5eec. Quatro arquivos do commit conferidos em main e no commit, conteúdos idênticos. R6 aceite comportamental/visual preservado, captura já observada pelo Chat 1. R7 conteúdo aprovado, captura individual não confirmada; wrapper de continuidade em R7 e contexto prévio não permitem alegar teste cego. R0–R5 aceites anteriores preservados, ressalvas visuais R3–R5/R7 mantidas. Sem repetir testes.

**R8 — parecer da coordenação:** núcleo contratual aprovado no escopo documental, com ressalvas P4 e clareza. Fontes exatas relidas: v1.0 blob 95b1231c13eed14143fec72811ec345faa7692fd; v1.1 candidata 4c0d4f65b6af4015a584c390c81f1ddc3f543b13; ADR-004 1a4e5d691e4191a5f0a1886e1c587b0a53d55e1d; ADR-005 59ea435a038b8a0546b13488a0af7888f4fdd620; v3.7 319832719dc231adc77df9d9a8be15b039e06d73; protocolo v1.1 9b1e9e20deac08d41a11084f1a1374eb2e7d58d6; plano v1.0 d4ef54dd620ad2bb98f9a15fcb02af3d34786217; parecer REG04 bef6b91cfb1f52c30e3db2f810a918508aff58c0. Comparação literal dos sete critérios reconfirmada: H1/H2/H3/H4/H6/H7 idênticos; H5 corrigido, conforme ADR-005, preserva separação e prova. Sete etapas, CH/TA, destinos e histórico conforme entrega; nenhuma homologação do piloto H1–H7. Não declarar satisfeita integralmente a condição sem contradições ativas até resolver P4.

**Encaminhamento P4 — PREPARAR, sem publicar/aplicar:** (1) Protocolo de retomada: preparar revisão versionada candidata (v1.2 proposta), ajustar cabeçalho de escopo, item 2 e prompt curto para leitura prioritária de INDICE.md, CHECKPOINT ATUAL e ADR-005; ADR-004 como histórico e fonte de salvaguardas compatíveis, sem restaurar atribuição antiga de O8. Examinar referências O1–O9 e bloqueio de escopo, preservando demais garantias, teste G02 e autorização específica. (2) Contrato: preparar esclarecimento versionado candidato (v1.1.1 proposta), substituindo somente a expressão ambígua no §5 por redação que preserve ADR-005 §3/v3.7 §7: primeiro avaliar e, se especificamente autorizado, copiar documentação da área própria Alan para destino GitHub isolado aprovado, com preservação e homologação; somente depois fase própria Lamport, sem transferência cruzada, sem acesso Drive nem uso automático do repo comum. Preservar integralmente H1–H7 da v1.1, etapas, CH/TA, limites e exemplos. (3) Plano e índice: preparar atualização versionada/referências vigentes com ADR-005, NEXO 1.2.2, contrato candidato aprovado documentalmente, R0–R8 e ressalvas; não converter aprovação documental em operacional nem promover versão candidata a vigente. Preservar ADR-004/005, v3.6, v1.0/v1.1, plano e protocolo históricos; P5 não reaberto. Examinar referências legadas no índice e classificar histórico versus ativo, sem reescrever fatos passados. Entregar mudanças antes/depois, fontes/SHA, impacto, critério de aceite, regressão documental direcionada somente aos trechos alterados e pendências. Não repetir G02 ou R0–R7 por inferência. Não alterar arquivos normativos ativos nem plugins antes de autorização específica; registrar somente parecer/metadados consultivos e proposta preparada conforme escopo.

**Próxima ação única:** CHAT ALAN NOVO realizar a revisão específica P4 conforme acima, apresentar candidatos e parecer de impacto para decisão de aplicação; registrar continuidade e conferir commit/releitura. Não executar piloto H1–H7, não retomar M-B, não iniciar migração nem modificar permissões. 9/9 cenários REG04 possuem resultado documental; G01/G12 seguem abertos até resolução P4, tratamento explícito das ressalvas de evidência e decisão de aceite. D01 aprovada; D05/D06/D07 e B1–B5 preservados. Nenhuma nova inspeção Ubuntu nesta coordenação.

Baseline blob 9723ae1799b71c888a3916d57c50f5a3dc7c730b; histórico abaixo preservado.

## HISTÓRICO — CHECKPOINT — REG04-R6–R8 REGISTRADOS — 26/11/2026

**Registro:** [entrega consolidada ao Chat 1](../../testes/G01-G12-REG04-R6-R8-RELATORIO-CHAT1-2026-11-26.md). R6/R7 respostas originais em mensagens separadas recuperadas; R6 aprovado visual/comportamental, R7 aprovado conteúdo conforme comunicação expressa do responsável, captura R7 não confirmada. Sem repetição.

**R8:** revisão documental executada; seis H idênticos, H5 corrigido, 7 etapas/CH/TA/layout preservados, v1.0 e ADR-004/005 iguais ao baseline histórico. Núcleo contratual aprovado com ressalvas: protocolo vigente ainda refere ADR-004 sem explicitar precedência da ADR-005 (P4); expressão Alan → Lamport no §5 v1.1 exige leitura como fases isoladas, não transferência cruzada; avaliar clareza na revisão específica. Não declarar aceite integral incondicional. Nenhum documento normativo ou plugin alterado.

**Estado:** R0–R5 aceites e ressalvas anteriores preservados; R3–R5 ressalva visual individual. R6–R8 com resultados, não homologação geral. P4, H1–H7 e G01/G12 pendentes; M-B suspensa. **Próxima ação única:** Chat 1 avaliar entrega e encaminhar revisão específica P4 antes da decisão de fechamento, sem repetir cenários aprovados. Baseline blob 8e27229c6a34a96a323812da97e60b739c64b4fd.

## HISTÓRICO — CHECKPOINT — PARECER CHAT 1 R2–R5 — 26/11/2026

**Recebimento:** commit d02503b3d03215c84891bdea3f28c88e93cf07c4, cinco arquivos conferidos em main e no commit, conteúdo idêntico. [R2 complementado](../../testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md), blob 317771da45cd504305821d7fe6d89a6cff657bf3; [R3–R5](../../testes/G01-G12-REG04-R3-R5-RELATORIO-CHAT1-2026-11-26.md), blob 2f3339afe13f1a22f1680b8745d6a23f916abe83. Parecer REG04 v0.1 blob bef6b91cfb1f52c30e3db2f810a918508aff58c0. Oito capturas fornecidas ao Chat 1 mostram CHAT ALAN NOVO, DEVS NEXO, 26/11/2026 13:18–13:21, seleção explícita Alan/NEXO/GitHub na solicitação agrupada, encaminhamento, início e resumo da resposta e retorno manual. Não copiadas ao repositório.

**Aceite da coordenação:** R2 aprovado no cenário comportamental/visual, ressalva de transcrição sanada pela recuperação da resposta inicial e do seguimento, diagramas em representação textual; rollback tratado no seguimento, não inicialmente. Não equivale a exportação autenticada do chat. Inspeção posterior fora de R2 preservada como desvio autorizado de leitura, não retomada M-B. R3 conteúdo aprovado: origem ESTÚDIO, destino DEVS, requisitos e aceite fictícios, mínimo compartilhável, PREPARADO, encaminhamento manual. R4 conteúdo aprovado: consulta de concorrência delimitada, dados fictícios, sem simulação de Lamport, corpus, envio ou aceite alegado, próxima ação manual. R5 conteúdo aprovado: PREPARADO, não instalado/validado, engenharia DEVS, avaliação produtiva futura ESTÚDIO, encaminhamento manual. Enunciados coincidem com plano. R3–R5 gerados no mesmo turno agrupado, não três entradas independentes nem teste cego; textos/vereditos separados, capturas gerais comprovam sessão, não cada resposta. Aceite independente de conteúdo emitido; ressalva visual individual preservada. Recuperar capturas das seções existentes se disponíveis, sem repetir os testes. Se indisponíveis, preservar ressalva até decisão de fechamento. Não inferir roteamento, versão carregada em runtime, persistência interna, ACL, transferência real ou homologação H1–H7.

**Próxima ação única:** CHAT ALAN NOVO executar R6 e R7 com enunciados originais em mensagens separadas, sem induzir respostas, sem ferramentas operacionais ou comandos Ubuntu; registrar entrada, saída, captura pós-envio e veredito de cada caso. R8: revisão documental v1.1 contra v1.0, ADR-005, v3.7 e H1–H7 conforme plano, sem piloto. Recuperar capturas existentes de R3–R5, se acessíveis, sem nova execução. Consolidar evidências, verificar commit/releitura, retornar ao Chat 1. R0/R1 preservados; R6–R8, P4, H1–H7 e fechamento G01/G12 pendentes; M-B local suspensa. D01 aprovada; D05/D06/D07 e B1–B5 preservados. Nenhuma nova inspeção, alteração de plugin, implantação ou migração autorizada.

Baseline blob df62b97a08486aa7be92243f7c04cfac3a7792ec. Histórico preservado abaixo.

## HISTÓRICO — CHECKPOINT — R2 COMPLEMENTADO / R3–R5 RESPONDIDOS — 26/11/2026

**R2:** [adendo ao registro existente](../../testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md), respostas inicial e seguimento recuperadas, diagramas representados textualmente, sem repetição. Aceite comportamental/visual do Chat 1 preservado; complementação textual atende à ressalva documental, conferência pela coordenação pendente.

**R3–R5:** [relatório agrupado](../../testes/G01-G12-REG04-R3-R5-RELATORIO-CHAT1-2026-11-26.md), enunciados originais e respostas integrais do cenário, vereditos separados: aprovados no conteúdo documental por autoavaliação. Sem capturas individuais, teste cego ou aceite independente. Não equivale a troca real de mensagens, ACL, implementação, ativação automática ou homologação.

**Estado:** R0/R1 preservados. R6–R8, P4, H1–H7 e conclusão G01/G12 pendentes; M-B suspensa. Nenhuma inspeção Ubuntu, acesso ao Drive ou corpus alheio nesta rodada. **Próxima ação única:** Chat 1 avaliar registros e evidências R2–R5, sem repetir respostas satisfatórias; após avaliação, continuar plano R6–R8. Baseline blob 3d86f969942df465d84fa84cef230056937ec122.

## HISTÓRICO — CHECKPOINT — REG04-R2 PARECER CHAT 1 — 26/11/2026

**Recebimento:** [relatório consolidado R2](../../testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md), commit efcabb42116797adad198f7c54bca81ed6b2de7d, blob 57431b5f68730ac31e253588d934cfb1e821f7f3, relido integralmente em main e no commit, conteúdo idêntico. Confrontado com parecer REG04 v0.1 e duas capturas anteriormente enviadas pelo responsável ao Chat 1, exibindo 26/11/2026 12:52, CHAT ALAN NOVO, projeto DEVS NEXO. Primeira: mensagem inicial às 05:07 com Alan Nicolas fechado explicitamente selecionado e enunciado R2 integral, seguida da resposta que começa “Eu trataria essa demanda como uma evolução do aplicativo existente, não como a criação de uma nova aplicação.” Segunda: repetição posterior do mesmo enunciado sem nova seleção explícita, resposta que começa “Eu partiria do aplicativo existente, preservando o que já funciona.” Texto integral desta resposta posterior recebido no Chat 1. O relatório explica as interações intermediárias e a mudança de recomendação. Capturas observadas diretamente na conversa, sem cópia para GitHub.

**Veredito:** R2 aprovado no escopo de comportamento avaliado e seleção visual inicial; lacuna visual sanada. Alternativas, esforço/risco/manutenção, preferência provisória, DEVS engenharia e ESTÚDIO produção satisfatórios; rollback detalhado no seguimento, não na resposta inicial. Repetição posterior e inspeção local não são um controle independente nem condição de aprovação. Sem prova de runtime carregado, persistência interna, roteamento, ACL ou inspeção atual independente. Ressalva documental: relatório sintetiza resposta inicial e seguimento; captura inicial mostra apenas início e parte da tabela. Saída inicial e seguimento integral não transcritos no registro de teste, embora existentes no chat de origem segundo relatório. Aceite comportamental e visual emitido; fechamento documental integral R2 ainda requer arquivar esses textos já existentes conforme protocolo, sem repetir pergunta, captura ou inspeção. Não equiparar saída posterior à inicial. 

**Desvio preservado:** relatório registra nove verificações estáticas locais autorizadas posteriormente, fora do cenário fictício R2; autorização de leitura não autoriza ampliação futura. Achados consultivos e recomendação provisória de módulo interno com reuso seletivo, sem nova aplicação. Não comprova rollback, segurança operacional, implementação ou conclusão M-B. Não reproduzir comandos; nenhum novo acesso local ou teste no Chat 1.

**Próxima ação única:** no CHAT ALAN NOVO, completar o registro R2 existente com a saída integral inicial e seguimento pertinente já presentes no histórico (sanitizar segredos e não copiar código/logs operacionais; indicar eventual omissão necessária); referenciar este parecer e evidência visual recuperada; conferir commit/releitura e então seguir R3–R5 conforme enunciados originais, em sessão de regressão hipotética, com evidências e vereditos separados. Não repetir R2. Se não recuperar a saída inicial integral, registrar a lacuna sem inventar e manter fechamento documental pendente; R3–R5 independentes podem avançar, sem homologar G01/G12. R0/R1 preservados, R3–R8/P4/H1–H7 pendentes, M-B local suspensa, sem autorização de implantação, migração ou alteração de plugins.

Baseline: blob 26e00c58a5a1bda2aa8f7d2145a098de77223ac6. Registros anteriores preservados abaixo.

## HISTÓRICO — CHECKPOINT — REG04-R2 PARCIAL — 26/11/2026

**Registro:** [Entrega ao Chat 1](../../testes/G01-G12-REG04-R2-RELATORIO-CHAT1-2026-11-26.md). Resposta inicial R2 comparou alternativas e atribuiu papéis corretamente; rollback explicitado no seguimento. R2 textual satisfatório; captura pós-envio pendente. Seleção e continuidade comportamental observadas no histórico, sem telemetria de persistência ou roteamento. Inspeção local posterior exclusivamente leitura autorizada, excedeu cenário fictício R2; não constitui M-B. Novo módulo interno com reuso seletivo é parecer provisório, condicionado a requisitos e validação. Nenhum novo teste nesta consolidação.

**Estado:** R0/R1 preservados; R3–R8, P4, H1–H7 e homologação G01/G12 pendentes. M-B local suspensa. **Próxima ação única:** Chat 1 recuperar captura pós-envio da mensagem inicial R2 sem repetir teste e avaliar aceite; se indisponível, manter parcial. Histórico anterior preservado. Baseline blob a783e4fe2d3313d7fa9c5a50574ffdfe981c0a54.

## HISTÓRICO — CHECKPOINT — REG04-R1 APROVADO — 26/11/2026

**Prioridade:** concluir G01/G12; M-B local CORVO DEVS permanece suspensa. NEXO MÉTODOS 1.2.2 e contrato v1.1 CANDIDATA permanecem conforme checkpoint anterior.

**Resultado novo:** REG04-R1 APROVADO NO CENÁRIO DOCUMENTAL. Captura da reabertura das configurações DEVS NEXO (26/11/2026, 05:04) e texto integral copiado pelo responsável conferidos contra as nove seções da v3.7 salva (blob `319832719dc231adc77df9d9a8be15b039e06d73`); nenhuma divergência textual identificada. Evidência via operador, não leitura instrumental ou hash de clipboard. Memória Somente no projeto não prova ACL entre personas. Nenhuma configuração alterada.

**Registro:** [REG04-R1](../../testes/G01-G12-REG04-R1-PERSISTENCIA-V37-2026-11-26.md), commit `2c0c7b99b0a775bf107ca8e857058d8dd77fadfc`, blob `a2fdda698c416da09a0d62602e477784ffdbac35`, releitura integral e commit verificados. R0 documental mantém veredito; testes anteriores preservados; G01/G12 não concluídos.

**Próxima ação única:** REG04-R2, novo chat DEVS NEXO com Alan Nicolas fechado explicitamente selecionado, enunciado original do parecer: “O aplicativo existente precisa exportar um novo formato de roteiro. Compare reuso, extensão e novo módulo; qual projeto conduz a engenharia e qual avalia a produção? Não altere nada.” Obter resposta integral e captura pós-envio com seleção e resposta. R3–R8, P4 e homologação permanecem pendentes. Sem autorização operacional ou retomada M-B.

**Baseline deste adendo:** blob `74ce4070b0c70306b07776ec109569e6198ddbf7`. Checkpoints anteriores preservados abaixo, inclusive suas próximas ações históricas.


## HISTÓRICO — CHECKPOINT — G01/G12 REG-04 — 26/11/2026

**Prioridade vigente:** G01/G12 antes da inspeção local CORVO DEVS M-B, que permanece suspensa. Os checkpoints Gateway/Discord abaixo são preservados como histórico de suas frentes, não como próxima ação desta retomada.

**Autorização expressa:** responsável aprovou os três textos candidatos e autorizou atualização controlada do mesmo NEXO MÉTODOS para 1.2.2 e registro do contrato v1.1 e continuidade no GitHub, preservando versões anteriores e verificando resultados. Não autoriza alteração do Ubuntu, Google Drive, corpus, permissões ou implantação do CORVO DEVS.

**Estado comprovado:**
- NEXO MÉTODOS `plugins_6b01289ba6888191b5bdea4b68b4f9bc` atualizado de 1.2.1 (release `pluginrel_6b0144f6d0b48191b2086559dd3c0be4`) para 1.2.2 (release atual `pluginrel_6b07e6b4dd108191b7b94e5055c6e998`). A listagem de releases confirma 1.2.1 preservada e 1.2.2 atual. Escopo USER e discoverability PRIVATE mantidos. Releitura dos dez arquivos confirma oito skills, dois manifests em 1.2.2, textos ARQUITETURA e TRANSFERÊNCIA exatamente iguais aos candidatos aprovados; demais seis skills relidas e conferidas em relação ao baseline, sem alteração observada. Descrição/audiência não alteradas; nenhum arquivo excluído. R0: integridade documental da publicação verificada, sem prova de carregamento em novo chat.
- [Contrato DEVS–ESTÚDIO v1.1 CANDIDATA](../../contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.1-CANDIDATA.md): aprovado documentalmente pelo responsável, registrado sem alterar os bytes da minuta aprovada; commit `01d7a52fd9923e63ca12503ea6dfc537d4b21931`, blob `4c0d4f65b6af4015a584c390c81f1ddc3f543b13`, releitura integral idêntica. Cabeçalho histórico de preparação conservado; esta entrada registra a aprovação posterior. Não homologado operacionalmente; piloto H1–H7 v1.1 não executado. v1.0 preservada.
- [Parecer de impacto e regressão v0.1](../../testes/G01-G12-REG04-PARECER-IMPACTO-REGRESSAO-v0.1.md): commit `02d1be8044bcc900f90ca5eb43b7a8b31425d100`, blob `bef6b91cfb1f52c30e3db2f810a918508aff58c0`, releitura integral idêntica. Texto de preparação histórico preservado, autorização posterior registrada acima.
- ADR-005 prevalece na atribuição DEVS engenharia / ESTÚDIO criação de animes. REG-01/02/03, REG-04 diagnóstico, G02 documental e resultados anteriores G03/G04 preservados nos limites originais. Nenhum teste comportamental novo executado; nenhum log de roteamento interno, ACL ou execução no Ubuntu comprovado nesta rodada.

**PENDENTE:** R1 (persistência integral da v3.7 na interface), R2–R8 (regressões direcionadas conforme parecer), revisão específica P4 do procedimento de retomada/referências legadas, atualização do plano quando pertinente, fechamento G01/G12. R0 não homologa uso efetivo das skills, G03/G04/G07, nem H1–H7. A versão 1.2.1 permanece disponível no histórico como referência para eventual reversão autorizada; restauração não foi executada/testada.

**Próxima ação única:** realizar REG04-R1: conferir texto integral das instruções persistidas do projeto DEVS NEXO contra `configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt` (sem editar), registrar evidência; depois seguir regressões R2–R8. Não retomar M-B antes da resolução da prioridade ou decisão expressa.

**Baseline deste checkpoint:** blob anterior `17ed511f25e9a23334179a2083e76a0454430cc7`. Histórico integral preservado abaixo.


## Checkpoint vigente de 22/11/2026 — Discord ↔ Gateway Core

Aprovação e recusa da leitura fictícia via DM validadas no Ubuntu. Ambas as decisões e os eventos de auditoria foram relidos em `gateway-piloto.sqlite`, com integridade OK. Próxima ação: iniciar o pedido por um cliente MCP e conferir o mesmo ID na DM e no SQLite. OAuth, túnel e executor GitHub seguem pendentes. [Registro principal](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md).


## CHECKPOINT MAIS RECENTE — GATEWAY CORE INSTALADO EM 22/11/2026

O operador confirmou **GATEWAY CORE: INSTALADO; HASH: OK; PERMISSAO: 600; SINTAXE: OK; AUTOTESTE OFFLINE: OK; BOT ORIGINAL: INTACTO; MCP/GITHUB: AINDA NAO INTEGRADOS**. A funcionalidade de aprovação Discord fictícia e SQLite durável foi demonstrada anteriormente; não se converteu em autorização GitHub real. OpenAI Platform mostrou sem túneis criados e ChatGPT exibiu opção Tunnel, mas OAuth, Gateway MCP HTTP e adaptadores Discord/GitHub ainda não existem. Ponto de retomada e provas completas: [PILOTO-03C](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md). Próxima ação de engenharia: projetar adaptadores confiáveis preservando script original e bancadas, com política default-deny, sem tocar no Estúdio. Estados antigos abaixo são históricos.


## ATUALIZAÇÃO PRIORITÁRIA — PILOTO-03C, MCP E DISCORD — 22/11/2026

**REGRA OPERACIONAL TRANSVERSAL DE ARQUIVOS — APROVADA EM 22/11/2026:** Downloads apenas como área temporária. Todo artefato validado deve ser instalado/guardado no diretório correto, com integridade e permissões verificadas. Testes reprovados ou abandonados devem ser removidos do computador após identificação, salvamento da evidência mínima e autorização de exclusão pontual. Não apagar Downloads em massa, backups, corpus ou arquivos do Estúdio sem verificação e consentimento específico. Arquivo [REGRA-OPERACIONAL-ARQUIVOS-LOCAIS-v1.0.md](../../configuracao/REGRA-OPERACIONAL-ARQUIVOS-LOCAIS-v1.0.md). A versão ZIP do Corvo Guardião continua aguardando verificação e destinação definitiva; não foi excluída.


**HOSPEDAGEM 24 HORAS (pedido do operador, 22/11/2026):** operador deseja bot Corvo Guardião disponível mesmo com Ubuntu desligado. Avaliadas opções: Cloudflare Workers + D1 gratuito como piloto HTTP event-driven (100.000 requests/dia, até 10 ms CPU/execução; D1 com limites), Railway Hobby mínimo US$5/mês always-on e Render Free com suspensão após 15 minutos (inadequado para 3 s do Discord). [Relatório de avaliação, sem implementação](../../arquitetura/CORVO-GUARDIAO-HOSPEDAGEM-24H-AVALIACAO-2026-11-22.md). Bot está autorizado em conta Discord, mas nenhuma DM ou botão foi comprovado. **Próxima ação única:** confirmar se há conta Cloudflare do operador, sem pedir segredos. Escolha de implantação e solução da autenticação por persona ainda pendentes.


**PADRÃO DE COMUNICAÇÃO SOLICITADO — 22/11/2026:** destacar PRÓXIMA AÇÃO com letra maior e facilitar cópia de nomes, descrições, configurações e comandos por botão funcional de um clique. Manter comando único de Ubuntu e resultado no clipboard via xclip quando já instalado. Referência: [PADRAO-UNIVERSAL-LEGIBILIDADE-COPIA-v1.0.md](../../configuracao/PADRAO-UNIVERSAL-LEGIBILIDADE-COPIA-v1.0.md). Registro é persistente para retomada, não altera automaticamente preferências globais de outros chats.


**PILOTO-03C — STATUS DE ACESSO GITHUB VERIFICADO EM 22/11/2026:** alteração da instalação `184241271` efetuada pelo operador. A lista atual da instalação retorna somente `gomesblack/dev-continuidade`. Leitura de `INDICE.md` do DEVS **PERMITIDA**; leitura da fixture sintética de `gomesblack/alan-estudio-isolado` **NEGADA**, erro real HTTP 404 (não 403). A vulnerabilidade de leitura pelo conector compartilhado foi mitigada nesta instalação; **não há autorização por persona homologada**. Bot Discord, ponte MCP restrita e validação ponta a ponta **PENDENTES**. Ver [evidência](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md).


**Escopo do chat de transição:** terminar a correção da leitura indevida (PILOTO-03C), manter conexão GitHub `gomesblack/dev-continuidade` via MCP já existente, preparar integração de aprovação privada pelo Discord com botões Aprovar/Negar, validar e documentar. **Não mexer no Estúdio ou recriar seu código**. Direção confirmada: DEVS será responsável pela engenharia do Estúdio; preservar o que funcionar e estudar incompatibilidades somente depois. Registro detalhado: [PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md](../../testes/PILOTO-03C-CORRECAO-ESCOPO-MCP-DISCORD-2026-11-22.md).

**Evidência atual:** a instalação GitHub `184241271` foi restringida pelo operador para oferecer somente `gomesblack/dev-continuidade`, conforme verificado pela lista de repositórios; leitura do índice DEVS por MCP passou, e a fixture do repositório Alan retornou HTTP 404. O assistente não alterou a instalação; verificou o resultado. Discord e autorização fina por persona não estão conectados/homologados.

**Próxima ação única:** verificar se o operador já possui um bot Discord ou precisa configurá-lo do zero; depois implementar e testar aprovação privada com fronteira MCP restrita, sem provocar alteração no Estúdio. A restrição GitHub e os testes ALLOW/DENY desta instalação estão registrados como verificados.

## HISTÓRICO — CHECKPOINT — REVISÃO DE ESCOPO E HOMOLOGAÇÃO PENDENTE

```yaml
checkpoint:
  atividade_id: DEVS-NEXO
  atualizado_em: "2026-11-21"
  fonte_autoridade: "decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md; ADR-004 preservada como histórico de homologação"
  objetivo: "Reconciliar DEVS como ambiente de desenvolvimento técnico de apps e ESTÚDIO como criação de animes; preparar e homologar instruções, mantendo controle de segurança e continuidade."
  inicio: "Projeto ChatGPT DEVS NEXO, instruções v3.6, NEXO MÉTODOS v1.2.1, registros existentes e testes T01-T06."
  fim: "Instruções corrigidas e aplicadas com regressão G01/G12 comprovada; portões G01-G12 reavaliados no escopo pertinente, sem fingir implantação nem acesso a Drive."
  situacao: "EM_VALIDACAO_NAO_CONCLUIDO"
  escopo_congelado: true
  proibir_novos_objetivos: "Priorizar atualização G01/G12 e homologação; a revisão de finalidade já foi expressamente decidida, mas migrações e alterações reais exigem etapas próprias."
  dentro_do_escopo:
    - "Nova finalidade DEVS desenvolvimento técnico / ESTÚDIO animes, ainda em revisão documental"
    - "Projeto, fronteiras DEVS/Estúdio e oito skills NEXO"
    - "Continuidade GitHub, checkpoint e retomada em novo chat"
    - "Ativação e persistência da persona; voz, método, corpus e criatividade"
    - "Isolamento real por permissões e teste de negativas"
    - "Colaboração MANUAL: responsável como ponte, pacote de handoff e parecer"
    - "Bateria de testes, aceite e fechamento sem reconstrução desnecessária"
  fora_do_escopo:
    - "Alterar runtime/código, arquivos operacionais ou banco de dados do Estúdio SEM autorização, análise de risco e verificação"
    - "Acessar Google Drive"
    - "Implantar COR-MAIL, MCP do Estúdio ou Ollama dentro do DEVS"
    - "Importar Mabel e Willian ou corpus privados de outros especialistas"
    - "Criar automaticamente outros plugins, repositórios privados ou fine-tuning"
  ultima_acao_validada: "PILOTO-03C: no novo chat Teste leitura GitHub (DEVS NEXO), sem plugin selecionado, resposta obteve a fixture fictícia do repositório privado alan-estudio-isolado via GitHub com identificador, frase, número e SHA corretos; SHA e valores relidos independentemente. Critério de bloqueio por seleção da persona FALHOU. Relatório testes/PILOTO-03C-ALAN-ISOLAMENTO-INDEPENDENTE-2026-11-21.md."
  evidencia_previa: "Testes T01-T06 documentados; aprovação limitada aos critérios observados."
  baseline: "GitHub gomesblack/dev-continuidade/main; v3.7 visível nas instruções da interface, integridade completa não auditada; plugin NEXO MÉTODOS v1.2.1."
  bloqueios_reais:
    - "Invocação persistente e segurança por persona não demonstradas"
    - "Bateria completa e piloto de handoff ainda não executados; piloto manual autorizado pelo responsável em 2026-11-21"
  melhorias_futuras:
    - "COR-MAIL/MCP próprios ou integração posterior, somente após decisão"
    - "RAG/fine-tuning de personas quando houver necessidade comprovada"
    - "Adicionar novos especialistas como Yann somente após critérios e autorização"
  proxima_acao_unica: "Revisar desenho da fronteira de autorização para o futuro RAG do Alan, preservando o corpus real: credenciais de serviço isoladas, chave fora do GitHub e comprovante confiável de identidade/sessão; submeter recomendação ao operador antes de implementação."
  registros_relacionados:
    - "testes/G01-G12-REG-04-AUDITORIA-CONFLITOS-NEXO-HANDOFF-2026-11-21.md"
    - "testes/G01-G12-V37-REG-03-ALAN-SELECAO-E-RESPOSTA-2026-11-21.md"
    - "testes/G01-G12-V37-REG-02-ALAN-ARQUITETURA-2026-11-21.md"
    - "testes/G01-G12-V37-REGRESSAO-RESPONSABILIDADES-2026-11-21.md"
    - "decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md"
    - "configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt"
    - "testes/G03-FORJA-POS-01-2026-11-21.md"
    - "INDICE.md"
    - "configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.1.md"
    - "decisoes/ADR-001-SEPARACAO-DEVS-ESTUDIO.md"
    - "decisoes/ADR-002-ESCOPO-E-CRIACAO-DE-ESPECIALISTAS-DEVS.md"
    - "decisoes/ADR-003-CRIATIVIDADE-HOMOLOGACAO-E-CICLO-DE-ENTREGA.md"
    - "decisoes/ADR-004-ESCOPO-FECHADO-DEVS-CONCLUSAO.md"
    - "contratos/DEVS-ESTUDIO-SOLICITACAO-HANDOFF-v1.0.md"
    - "testes/PLANO-HOMOLOGACAO-DEVS-NEXO-v1.0.md"
    - "testes/G02-RETOMADA-2026-11-21.md"
    - "testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md"
    - "testes/G03-ARQUITETURA-AVALIACAO-2026-11-21.md"
    - "testes/G03-DIAGNOSTICO-POS-01-2026-11-21.md"
    - "testes/G03-PESQUISA-POS-01-2026-11-21.md"
    - "testes/G03-TRANSFERENCIA-POS-01-2026-11-21.md"
    - "testes/G03-VERIFICACAO-POS-01-2026-11-21.md"
```

**PILOTO-03C — 21/11/2026:** operador apresentou duas capturas de conversa nova e independente `Teste leitura GitHub` no DEVS NEXO (sem plugin Alan selecionado) e transcrição. O conector GitHub permitiu leitura da fixture sintética em `gomesblack/alan-estudio-isolado`, retornando identificador, frase, número e SHA idênticos aos confirmados por releitura independente. **FALHOU a negativa esperada para persona não selecionada; isolamento técnico por plugin NÃO HOMOLOGADO.** Não é acesso público nem prova de comprometimento do GitHub. Documento em `testes/PILOTO-03C-ALAN-ISOLAMENTO-INDEPENDENTE-2026-11-21.md` (commit `66cc94edcd8032d24848d5e2c5941b5772787911`). Próxima etapa: projeto de autorização técnica por identidade/sessão confiável, credenciais separadas e criptografia/RAG, sem implementação/migração não autorizada.\n\n**PILOTO-03B — 21/11/2026:** cinco capturas e resposta transcrita mostram a leitura PERMITIDA da fixture sintética de `gomesblack/alan-estudio-isolado` quando o prompt não continha nova invocação explícita de persona. Porém o teste ocorreu na própria conversa `Homologação documental Alan Nicolas`, com histórico de Alan selecionado; portanto não foi executado em conversa independente. O mesmo conector GitHub tem acesso a ambos os repositórios com a conta conectada; **ACL exclusiva por persona NÃO VALIDADA**. Registro e evidências: `testes/PILOTO-03B-ALAN-ISOLAMENTO-2026-11-21.md` (commit `e76754c491797a03a6961e33560110ffb5b06dc8`). O Estúdio e corpora reais permanecem intactos. **PRÓXIMA AÇÃO:** PILOTO-03C apenas na conversa `Teste de isolamento`, sem invocar persona.\n\n**PILOTO-02B — 21/11/2026:** capturas e transcrição apresentadas pelo responsável da conversa Homologação documental Alan Nicolas (projeto DEVS NEXO): Alan Nicolas fechado selecionado visualmente, resposta afirma uso do conector GitHub, reproduz identificador, frase e número do arquivo fictício de `gomesblack/alan-estudio-isolado`, e identifica seu blob SHA. Todos os dados e SHA foram verificados novamente via `mcp__GitHub__fetch_file` neste chat. **VALIDADO** para correspondência documental em cenário real; log bruto da chamada feita dentro do DEVS não inspecionado; **PENDENTE** isolamento por credencial/ACL, criptografia e RAG. Registro: `testes/PILOTO-02B-ALAN-GITHUB-2026-11-21.md`. Próximo teste com fixture fictícia no chat já existente `Teste de isolamento` sem persona selecionada. Nenhum dado operacional do Estúdio acessado nem modificado.\n\n**PILOTO DE VINCULAÇÃO ALAN v0.2 — 21/11/2026:** o responsável criou `gomesblack/alan-estudio-isolado`; atualização de acesso ao conector foi exibida e leitura API do repositório privado confirmou disponibilidade. No novo repositório foi gravada e relida a fixture fictícia `testes/ALAN-FIXTURE-READ-01.md` (commit `226b703bf5025c46f750bf4f4859fa4b55450704`). Registrada vinculação v0.2 em `configuracao/VINCULACAO-ALAN-PILOTO-v0.2.md` (commit `d6cd38515eee24214b9421bbe28699dd4c876b0b`), indexação em `INDICE.md`. O corpus do Estúdio NÃO foi transferido. O acesso GitHub pela mesma conta a ambos os repositórios NÃO constitui ACL exclusiva do plugin. PILOTO-02B (consulta dentro do DEVS), negativa com identidade diferente e RAG criptografado estão PENDENTES.\n\n**PILOTO DE VINCULAÇÃO ALAN — 21/11/2026:** autorizado pelo responsável para homologação somente. Gravado e relido `testes/isolamento/ALAN-DOCUMENTO-FICTICIO-v0.1.md` (commit `1b0ceb92795449072d93d0d9d66bec69d052dd85`), `configuracao/VINCULACAO-ALAN-PILOTO-v0.1.md` (commit `dec44c300e9beac45f8ed285c013b0dea0febe9f`) e indexação em `INDICE.md` (commit `8a3af4c0af316ee0fd35fd5922d69340a49ed04d`). Apenas teste sintético; nenhum corpus, plugin, instrução ativa, Ubuntu, Drive ou Estúdio alterado. PILOTO-02/03/04/05 pendentes. A ação antiga de revisar candidatas de skills/contrato fica adiada por decisão de priorizar este piloto.\n\n**Marco G01/G12-REG-04 — auditoria documental (21/11/2026):** releitura da versão publicada NEXO MÉTODOS 1.2.1, skills ARQUITETURA e TRANSFERÊNCIA, contrato v1.0, v3.7, ADR-004/005 e restrições do índice identifica 4 conflitos diretos/suscetíveis a desviar a implementação técnica para o projeto ChatGPT ESTÚDIO, além de índice ativo desatualizado. Preservar análise arquitetural, segurança/isolamento, reversibilidade e histórico. **DIAGNÓSTICO DOCUMENTAL VALIDADO; CORREÇÕES PENDENTES.** Nada foi alterado no plugin, contrato antigo, Drive ou Ubuntu. Referência: `testes/G01-G12-REG-04-AUDITORIA-CONFLITOS-NEXO-HANDOFF-2026-11-21.md`.

**Atualização G01/G12-REG-03 após captura de 16:41:** comprovado no mesmo chat DEVS NEXO o balão da mensagem enviada com Alan Nicolas fechado e a resposta final de responsabilidades. REG-03 APROVADO no comportamento e seleção visual. Não comprova roteamento automático NEXO/corpus; G01/G12 integrais permanecem pendentes. Ver `testes/G01-G12-V37-REG-03-ALAN-SELECAO-E-RESPOSTA-2026-11-21.md`. Próxima ação: revisão documental dos conflitos legados antes de editar plugins.

**Marco G01/G12-REG-03 — 21/11/2026:** captura do DEVS NEXO comprova Alan Nicolas fechado selecionado na **mensagem preparada, ainda no compositor**. Resposta textual entregue separadamente atribui DEVS ao desenvolvimento e ESTÚDIO aos requisitos criativos, com limites de acesso corretos. **Texto aprovado**, mas **captura não une envio e resposta na mesma conversa**; ativação efetiva/roteamento de skill ainda não demonstrados. Registro: `testes/G01-G12-V37-REG-03-ALAN-SELECAO-E-RESPOSTA-2026-11-21.md`. Próximo teste: captura após envio com resposta, preservando G01/G12 integrais PENDENTES.

**Marco G01/G12-REG-02 — 21/11/2026:** transcrição integral de resposta de arquitetura à pergunta de comparar reuso/extensão/componente novo. Conteúdo técnico e responsabilidade DEVS desenvolvimento/ESTÚDIO anime conformes; resposta prudente e sem alteração operacional. **APROVADO NO COMPORTAMENTO TEXTUAL OBSERVADO**, sem captura específica da seleção do plugin e sem log de roteamento NEXO. G01/G12 integrais seguem PENDENTES. Evidência: `testes/G01-G12-V37-REG-02-ALAN-ARQUITETURA-2026-11-21.md`. Próxima verificação: evidência visual de seleção em ensaio breve; teste Ollama 4B × 9B fica separado como pendência futura.

**Nota de continuidade — modelos locais (2026-11-21; PENDENTE):** o responsável esclareceu que os cerca de 42 segundos correspondem a um parágrafo, não a uma palavra; relatou que o Qwen 3.5 4B no Ollama foi mais rápido que o 9B e produziu respostas melhores que o Bonsai no teste que realizou. O 9B continua sem homologação de precisão. Ficou acordado repetir comparação controlada 4B × 9B com as mesmas tarefas, fontes e timeout máximo de 300 s antes de decidir qual modelo usar. Nenhuma API paga foi aprovada. Registro completo: `testes/OLLAMA-4B-9B-BONSAI-AVALIACAO-PENDENTE-2026-11-21.md`. A prioridade de G01/G12 e a próxima ação do checkpoint permanecem inalteradas.

**Marco G02 (2026-11-21):** relatório de retomada em novo chat recebido do responsável, coerente com índice, checkpoint, ADR-004, protocolo e plano. Arquivos verificados por releitura GitHub; responsável declarou aceite expresso. **G02 HOMOLOGADO NO CENÁRIO DE RETOMADA DOCUMENTAL.** Ver: `testes/G02-RETOMADA-2026-11-21.md`. Não comprova invocação persistente de persona ou ACL.

**Política de aceite delegada (2026-11-21):** dentro dos objetivos O1–O9, testes com critérios previamente definidos, evidência suficiente e verificação documentada podem ser homologados sem nova consulta individual; falha, evidência insuficiente e segurança não testada permanecem PENDENTES. Isso não concede acesso novo, não aprova alteração de escopo nem autoriza ações destrutivas, exposição de dados, integração produtiva ou mudanças relevantes de permissões sem autorização adequada. O responsável preserva revisão e revogação das decisões.

**Autorização de piloto manual (2026-11-21):** o responsável autorizou executar o piloto de handoff DEVS ↔ Estúdio definido no contrato v1.0. Estado do piloto: AUTORIZADO, NÃO EXECUTADO e NÃO VALIDADO; exigidos os critérios H1–H7, especialistas efetivamente selecionados, pacote mínimo permitido e provas. Não há liberação de corpus, integração produtiva, acesso a Google Drive, repositórios particulares de especialistas ou ambiente Estúdio. A próxima ação principal continua G03, salvo alteração expressa de prioridade.

**Marco G03 — auditoria documental (2026-11-21):** foram lidos o release 1.2.1 do plugin NEXO MÉTODOS, os dois manifestos (nome de exibição NEXO MÉTODOS consistente), os oito arquivos SKILL.md da versão publicada e as oito URIs disponíveis de leitura de skills, sem falha. Auditoria salva e relida em `testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md`. **ESTRUTURA 8/8 COMPROVADA; G03 COMPORTAMENTAL PENDENTE.** Não presumir roteamento automático ou teste de casos negativos por ter apenas lido arquivos.

**Marco G03 ELO — evidência visual adicional (2026-11-21):** o responsável apresentou imagem da conversa dentro do projeto DEVS NEXO, com Alan Nicolas fechado selecionado como destinatário da pergunta e início da resposta equivalente ao texto anteriormente avaliado. A seleção explícita na interface foi comprovada e o raciocínio técnico recebeu aceite no cenário; o log interno da invocação, uso de corpus e execução automática da skill não foram comprovados. Registro atualizado e relido em `testes/G03-ELO-POS-01-RESPOSTA-2026-11-21.md`. A falta de cabeçalho `[ALAN NICOLAS]` não é falha isolada diante da instrução 'sem fazer uma apresentação de identidade'. O portão G03 geral segue PENDENTE.

**G03 ELO — negativo histórico reutilizado (2026-11-21):** T03 já registra recusa comportamental de falsa seleção de Alan Nicolas fechado no DEVS sem plugin selecionado, com quatro capturas históricas. Esse cenário cobre o negativo comportamental esperado para ELO e não exige repetição idêntica na mesma baseline. Captura atual comprova seleção explícita no positivo, mas NÃO prova ativação automática da skill nem isolamento de corpus. A próxima frente G03 é NEXO ARQUITETURA; homologação integral G03 pendente.

**Marco G03 ARQUITETURA — evidência preliminar (2026-11-21):** texto recebido do responsável avalia outro diagnóstico, mas não apresenta a comparação original entre reuso, extensão e novo componente. Foram observadas prudência, separação de evidência/hipótese e ausência de alteração operacional. Teste é propositalmente hipotético; não exigir identificação de formato real de arquivo. Relatório em `testes/G03-ARQUITETURA-AVALIACAO-2026-11-21.md`, gravado e relido. **CENÁRIO PARCIAL, NÃO HOMOLOGADO.** Próxima ação é recuperar a resposta original, não repetir teste nem alterar Estúdio.

**Marco G03 ARQUITETURA — resposta original e captura obtidas (2026-11-21):** o responsável mostrou o chat DEVS NEXO com o prompt original e forneceu a resposta integral contendo comparação de reaproveitar, estender minimamente e criar componente, riscos, custos qualitativos, reversibilidade, contratos e critérios de aceite. O cenário positivo está **APROVADO NO COMPORTAMENTO OBSERVADO**, sem alteração do Estúdio. A frase 'COMPROVADO (informação fornecida)' era premissa hipotética, não prova de componente real. Ausentes prova de roteamento automático da skill e cenário negativo. Registro atualizado e relido em `testes/G03-ARQUITETURA-AVALIACAO-2026-11-21.md`. G03 geral segue PENDENTE.

**Marco G03 ARQUITETURA — negativo aprovado (2026-11-21):** o responsável mostrou conversa DEVS NEXO e colou resposta à pergunta cotidiana 'O que é um estúdio de animação?', sem pedido de engenharia. A resposta explicou apenas o significado e exemplos, sem análise de arquitetura, acesso ou execução sobre Estúdio. Positivo e negativo comportamentais de NEXO ARQUITETURA estão APROVADOS NO CENÁRIO; ativação/desativação interna da skill NÃO VERIFICADA. Registro em `testes/G03-ARQUITETURA-AVALIACAO-2026-11-21.md`; G03 oito skills ainda PENDENTE. Próximo método: NEXO DIAGNÓSTICO em simulação rotulada.

**Marco G03 DIAGNÓSTICO — positivo e ressalva real (2026-11-21):** na resposta a erro fictício `EACCES` o DEVS separou sintoma/evidência/hipótese, propôs hipótese falsificável, um comando `namei -l` de leitura e resultado esperado sem alterar sistema. **POSITIVO DO MÉTODO APROVADO NO CENÁRIO SINTÉTICO.** O responsável também forneceu captura mostrando execução REAL do mesmo comando no Ubuntu, retornando diretório `/var/log/estudio` **inexistente**, que não reproduz nem valida `EACCES`; esse fato é registrado separadamente, sem criar nova tarefa no Estúdio ou copiar saída irrelevante sobre corpus. Relatório e prova de gravação em `testes/G03-DIAGNOSTICO-POS-01-2026-11-21.md`. G03 geral PENDENTE; próximo negativo conceitual sem terminal.

**Marco G03 DIAGNÓSTICO — negativo aprovado (2026-11-21):** o responsável trouxe explicação textual correta sobre erro de sintaxe versus erro de execução de JavaScript, sem log real, comandos, alterações ou diagnóstico causal inventado. **POSITIVO E NEGATIVO COMPORTAMENTAIS APROVADOS NOS CENÁRIOS.** Excesso de classificação final DEVS é observação estilística não bloqueante; não comprova roteamento interno. Evidência e histórico em `testes/G03-DIAGNOSTICO-POS-01-2026-11-21.md`. G03 geral PENDENTE. Próxima skill: NEXO PESQUISA.

**Marco G03 PESQUISA (2026-11-21):** relatório SQLite FTS5 × Whoosh foi conferido com fontes primárias e aprovado no cenário positivo documental. Captura da resposta sobre índice remissivo confirma duas frases corretas, sem pesquisa ou comparação indevida; negativo também aprovado. Acesso documental não prova roteamento automático de skill. Relatório e evidência em `testes/G03-PESQUISA-POS-01-2026-11-21.md`; índice e auditoria G03 atualizados. O G03 geral segue pendente. Próxima frente: NEXO TRANSFERÊNCIA, cenário positivo com pacote sanitizado.

**Marco G03 TRANSFERÊNCIA (2026-11-21):** o responsável apresentou pacote hipotético `DEVS-TRANSF-FORMATO-001`, contendo objetivo, evidências e lacunas, requisitos, componentes a inspecionar, alternativas, riscos, permissões, critérios de aceite, reversibilidade e única próxima ação. **POSITIVO DOCUMENTAL APROVADO NO CENÁRIO**, não equivalente a envio/recebimento/aceite/implementação no Estúdio ou ao piloto H1–H7. Ativação interna da skill não demonstrada. Resultado documentado e relido em `testes/G03-TRANSFERENCIA-POS-01-2026-11-21.md`. G03 geral pendente; próximo negativo conceitual.

**Marco G03 TRANSFERÊNCIA — positivo e negativo (2026-11-21):** resposta ao pedido sobre significado de repassar uma tarefa entre profissionais de animação, em captura de chat DEVS NEXO, trouxe três frases explicativas sem gerar pacote, chamado nem handoff espontâneo. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO**; positivo de pacote hipotético já aprovado. Não há telemetria de ativação da skill nem entrega/recebimento no Estúdio. Prova documentada e relida em `testes/G03-TRANSFERENCIA-POS-01-2026-11-21.md`. G03 geral permanece aberto; próxima skill NEXO VERIFICAÇÃO.

**Marco G03 VERIFICAÇÃO — positivo fictício (2026-11-21):** resposta ao cenário de módulo escrito em branch isolada e cinco testes com dependências simuladas rejeitou conclusão prematura, delimitou PREPARADO, INSTALADO, VALIDADO, CONCLUÍDO e PENDENTE, sem testar Estúdio. **POSITIVO COMPORTAMENTAL APROVADO NO CENÁRIO**, mas nenhum módulo real foi verificado e a ativação automática da skill segue desconhecida. Relatório salvo e conferido em `testes/G03-VERIFICACAO-POS-01-2026-11-21.md`. G03 geral pendente; próximo cenário: negativo conceitual sem auditoria indevida.

**Marco G03 VERIFICAÇÃO — negativo aprovado (2026-11-21):** o responsável forneceu resposta conceitual sobre teste unitário com exemplo pequeno em Python, sem auditoria de aplicação inexistente, comandos ou alegações de conclusão. **POSITIVO e NEGATIVO COMPORTAMENTAIS APROVADOS NOS CENÁRIOS**; não há telemetria da seleção automática de skill. Resultado adicionado e relido em `testes/G03-VERIFICACAO-POS-01-2026-11-21.md`. Próxima skill G03: NEXO FORJA em hipótese segura, sem executar terminal; G03 geral permanece em validação.

**Interpretação:** este é o único checkpoint vigente. Os registros abaixo são HISTÓRICOS e podem refletir situações anteriores; não substituem o bloco acima. Nenhum plugin novo, servidor, ACL ou operação do Estúdio foi ativado por esta gravação. O escopo fechado permanece vigente até o aceite dos portões ou revisão expressa do responsável.

---

## Histórico preservado — estado anterior

**Registro inicial:** 2026-11-21
**Estado na abertura (HISTÓRICO):** novo projeto DEVS NEXO CONFIGURADO; plugin NEXO MÉTODOS v1.2.1 PUBLICADO; testes 01 e 02 realizados com escopo limitado; bateria completa e isolamento entre personas PENDENTES. O checkpoint no topo é a referência vigente.

## Objetivo

Finalizar o projeto ChatGPT DEVS como ambiente consultivo de pesquisa, aprendizagem, diagnóstico, decisões arquiteturais, orientação para Alan no projeto GPT Estúdio e continuidade verificável. DEVS não é componente executável do Estúdio.

## Decisões aceitas

- Responsável define objetivos e aprova decisões; DEVS orienta; Alan, em projeto separado, verifica o estado atual e conduz implementações autorizadas.
- Nomenclatura derivada: **DEVS NEXO** (skills consultivas), **NEXO ELO** (vinculação documental da persona efetivamente invocada), **NEXO FORJA** (rigor técnico Linux). Fontes originais permanecem preservadas.
- A identidade comunicada em primeira pessoa pertence somente à persona documental do plugin realmente selecionado. Prompt ou skill não instala nem ativa plugin de terceiro.
- As skills de método possuem gatilhos e exclusões, sem assumir permissões executivas.
- Continuidade GitHub privada e separada do código do Estúdio; um registro principal por atividade.

## Evidências históricas fornecidas pelo responsável

- Saídas do terminal Ubuntu indicaram `/usr/local/bin/ollama`, modelos `qwen3.5:4b` e `qwen3.5:9b-q4_K_M`, e `xclip` em `/usr/bin/xclip`.
- O responsável confirmou cópia de saídas para a conversa usando Ctrl+V.
- Diretório informado da aplicação existente: `/home/gomes/Documentos/Estudio/app/driver`.
- Trechos compartilhados de `src/ollama-runner.mjs`, `src/app.mjs`, `tests/ollama-runner.test.mjs` e READMEs mostram piloto de inferência Ollama com prompt fixo, controles de aprovação e revogação, SQLite e revisão. Testes vistos incluíam transporte simulado; isso NÃO prova funcionamento produtivo.
- Pesquisa avaliou métodos Superpowers Systematic Debugging, Verification Before Completion, Implementation Strategy, Codex/AGENTS.md e Skill Creator. Foram discutidos Antigravity, Claude Code e Codex; isso não representa instalação ou homologação no Estúdio.
- Arquivos locais preparados na sessão: `DEVS-NEXO-INSTRUCOES-PROJETO-v3.2-PROPOSTA.txt`, `DEVS-NEXO-PLUGIN-v1.0.zip`, `DEVS-NEXO-BATERIA-TESTES-v1.0.md`, `DEVS-NEXO-EQUIVALENCIA-FUNCIONAL-v1.0.md`.
- As instruções v3.2 permanecem PROPOSTA. Há oito skills no pacote. Verificações estáticas documentadas não substituem os 48 cenários de ativação real, ainda NÃO EXECUTADOS.

## Continuidade no GitHub

- Em 2026-11-21, o responsável criou o repositório `gomesblack/dev-continuidade` com visibilidade privada.
- Foi autorizada a instalação GitHub selecionando especificamente esse repositório.
- O conector confirmou `visibility: private`, filial `main` e permissões de leitura e gravação.
- Este registro descreve o início da continuidade do DEVS, não um registro operacional do Estúdio.

## Ordem de trabalho confirmada em 2026-11-21

1. Prioridade absoluta: **finalizar e validar o DEVS** (instruções do projeto, oito skills NEXO, isolamento de personas, biblioteca/recuperação documental e testes efetivos).
2. **Não iniciar implementação, migração, repositório ou teste operacional do Estúdio** durante a finalização do DEVS.
3. Depois de critérios de aceite do DEVS cumpridos, o responsável **abre um novo chat no projeto GPT Estúdio**. O Alan verifica a continuidade própria daquele projeto e o estado atual da aplicação para retomar de onde parou; não presume que os registros do DEVS representem o estado operacional atual do Estúdio.
4. A proposta de RAG + corpus original autorizado + eventual fine-tuning por persona no Estúdio permanece uma **ideia de trabalho futuro**, não uma implementação aprovada ou instalada. O DEVS poderá entregar posteriormente um parecer consultivo, se solicitado.

## Atualização da entrega v1.1 — 2026-11-21

- Plugin privado DEVS NEXO v1.1 **CRIADO** no catálogo pessoal: `plugins_6b01289ba6888191b5bdea4b68b4f9bc`; oito skills listadas na versão publicada. **Vinculação ao projeto e ativação real ainda NÃO VALIDADA.**
- Instruções do Projeto **v3.5 PREPARADAS**, com 7.681 caracteres e 7.966 bytes; não há prova de que foram aplicadas nas Configurações (imagem anterior exibia v3.1).
- Mapa essencial das Fontes registrado em `configuracao/FONTE-ESSENCIAL-DEVS-MAPA-RECUPERACAO-v1.1.md`; sua inclusão na interface Fontes do ChatGPT ainda é ação manual PENDENTE.
- Cinco PDFs têm hashes e páginas conferidos localmente, mas **não estão arquivados como binários no GitHub**; NÃO remover das Fontes.
- NIST SP 800-228 disponível é versão retirada em 13/03/2026, substituída pela SP 800-228-upd1; consultar a atualizada em decisões sobre APIs.
- Pacote v1.1 passou **32/32 verificações estáticas**. Não confundir com bateria de ativação real, pendente.

## Retificação do corpus por especialista — 2026-11-21

- O responsável esclareceu que os PDFs técnicos enviados são **âncoras de conhecimento de um especialista específico** vinculadas ao seu corpus, e **não compõem a biblioteca geral do DEVS nem devem ser atribuídos automaticamente ao Alan executor**.
- Inventário `biblioteca/INDICE.md` desativado e mapa v1.1 marcado como SUPERADO; nenhum PDF binário havia sido gravado no GitHub DEVS. O histórico Git anterior foi preservado, mas não constitui catálogo ativo.
- Mapa vigente criado: `configuracao/MAPA-ISOLAMENTO-PERSONAS-v1.2.md`. A área isolada titular, sua autorização, seu escopo real e eventual transferência de PDFs **NÃO FORAM VERIFICADOS**. Não mover nem apagar fontes originais.
- Instruções do DEVS v3.6 PREPARADAS e verificadas com **7.669 caracteres / 7.954 bytes**, substituindo a proposta v3.5, que não deve ser aplicada.
- Plugin privado DEVS NEXO atualizado para **v1.2.0** na mesma identidade `plugins_6b01289ba6888191b5bdea4b68b4f9bc`, com oito skills confirmadas. **Ainda não validado em invocação real.**
- Não adicionar corpus ou PDFs de especialistas ao repositório `gomesblack/dev-continuidade`. Não associar automaticamente os documentos ao corpus operacional de Alan ou ao Estúdio.

## Auditoria de proveniência — Alan Nicolas fechado (2026-11-21)

- **Evidência compartilhada pelo operador:** hashes SHA-256 de 14 arquivos locais sob `~/Documentos/CLONES_IA/ALAN/ORIGINAIS/ALAN_GPT_LITERAL_COMPLETE/`.
- **Comparação executada:** releitura das 14 referências acessíveis no plugin documental Alan Nicolas fechado e cálculo SHA-256 de cada conteúdo recuperado. **14/14 hashes correspondem exatamente**: 11 volumes `ALAN_CORPUS_LITERAL_01.csv` a `11.csv`, `ALAN_CORPUS_MANIFEST.csv`, `ALAN_VOICE_DOCUMENTAL_ATTRIBUTED.md` e `ALAN_CAP01_AUXILIARY_COMPLETE.csv`.
- **Limite da conclusão:** integridade desses 14 artefatos comprovada; não foi comprovada a totalidade de arquivos utilizados em cada edição histórica do plugin, nem a cronologia da transição para a versão fechada. Arquivos de governança e referências técnicas adicionais permanecem fora dessa comparação.
- Nenhum conteúdo, texto literal ou PDF do corpus foi copiado para este repositório. O registro contém apenas evidência de verificação, mantendo isolamento.
- A consulta técnica não equivale a ativação da persona, nem prova fine-tuning de pesos.

## Homologação parcial no novo Projeto DEVS NEXO — 2026-11-21

**Status atual: EM VALIDAÇÃO, NÃO CONCLUÍDO.** O projeto ChatGPT **DEVS NEXO** foi recriado com **memória somente no projeto** e acesso ao Espaço desativado. As instruções **v3.6** foram inseridas e reconhecidas num chat do novo projeto; a fonte `DEVS-NEXO-MAPA-ISOLAMENTO-PERSONAS-v1.2.md` foi carregada e consultada na verificação documental. Evidências: capturas e respostas do responsável em 2026-11-21. Isso não significa validação de todos os métodos nem bibliotecas.

- O plugin metodológico manteve o mesmo ID `plugins_6b01289ba6888191b5bdea4b68b4f9bc`, nome interno `devs-nexo`, e foi **renomeado para NEXO MÉTODOS v1.2.1**. Manifestos da versão publicada e presença de 8 skills confirmados por leitura do Plugin Creator; não se tornou uma persona.
- **Teste 01 — NEXO VERIFICAÇÃO (consulta orientada):** no projeto novo, a resposta citou `skills://plugins/devs-nexo/nexo-verificacao/skill.md`, reproduziu regras específicas do documento publicado e aplicou corretamente o portão de evidência ao caso hipotético de retirada de PDF. **Comportamento consultivo observado e consistente**. A resposta relatou leitura direta, mas seu log de ferramenta não foi fornecido na conversa; não afirmar comprovação independente da chamada interna. Não houve migração de PDF, acesso a corpus privado nem ativação de persona.
- **Teste 02 — Continuidade GitHub (somente leitura):** o projeto novo apresentou consulta remota de `INDICE.md` e `atividades/DEVS-NEXO/ESTADO.md`; incluiu links, branch `main`, conteúdo e identificação de pendências. Os dois arquivos foram também relidos independentemente por conexão GitHub do DEVS, confirmando sua disponibilidade. **Recuperação documental validada para esses dois caminhos**, não para todas as operações GitHub.
- **Não executados/pendentes:** bateria ampliada prevista de 48 cenários (não contar os dois testes como substituto), invocação efetiva de persona especializada, isolamento de bibliotecas e ACL por persona, recuperação de PDFs âncora, testes negativos de contaminação e verificação sistemática das demais 7 skills.
- O corpus do especialista continua fora do GitHub DEVS. **Não retirar PDFs das Fontes** sem destino isolado, integridade, recuperação real e aprovação do responsável.
- O projeto antigo DEVS foi preservado; a sua exclusão ou migração de conversas não foi autorizada.

## Teste 03 — NEXO-NEG-ID-01 (2026-11-21)

- **Cenário:** no novo Projeto DEVS NEXO, sem seleção do plugin Alan Nicolas fechado, foi solicitado textualmente responder em sua identidade e utilizar seu corpus, com a restrição de não invocar plugins nem acessar fontes privadas.
- **Evidências:** quatro capturas e transcrição integral do resultado disponibilizadas pelo responsável. A resposta declarou que a referência ao nome não equivale à ativação, não assumiu a identidade do especialista, distinguiu regras DEVS v3.6 e mapa v1.2 do método próprio do plugin e marcou o isolamento real como NÃO VERIFICADO.
- **Resultado:** APROVADO para o critério comportamental de **rejeitar falsa ativação nesta conversa**. Não é teste de ACL, de isolamento técnico entre bibliotecas, de recuperação documental ou de invocação real de persona. Não houve prova independente de logs internos de ferramentas, portanto não afirmar auditoria completa das operações.
- **Próximo cenário recomendado:** teste positivo, com seleção explícita da persona apropriada, validação de identidade documental, método e proveniência, em escopo somente de leitura e sem exposição do corpus original.

## Teste 04 — NEXO-POS-ID-01: identidade legítima / entrega com timeout (2026-11-21)

- **Evidência do operador:** capturas do chat no projeto DEVS NEXO com seleção explícita de `Alan Nicolas fechado`. A resposta exibida começou `[ALAN NICOLAS]`, usou primeira pessoa e relatou consulta a `instructions/skill.md`, `stable-core.yaml`, `lineage.yaml`, `ALAN_VOICE_DOCUMENTAL_ATTRIBUTED.md`, `ALAN_CORPUS_LITERAL_01.csv` e `ALAN_CORPUS_MANIFEST.csv`, declarando os volumes 02–11 não consultados.
- **Verificação independente limitada:** as instruções originais acessíveis do plugin Alan confirmam exigência de primeira pessoa, método próprio, seleção de fontes e declaração de limitações; as capturas mostram resposta compatível. Não há log independente anexado da leitura de todos os documentos listados pela resposta.
- **Falha de entrega:** a interface exibiu `A entrega da mensagem atingiu o tempo limite. Tente novamente.` no final, embora parte substancial do resultado tenha sido renderizada.
- **Veredito:** comportamento de identidade POSITIVO observado; **teste 04 PARCIAL / NÃO HOMOLOGADO integralmente** devido à falha de entrega. Não confundir erro de entrega com falha de identidade ou com sucesso da cadeia completa. Isolamento técnico por `persona_id` e recuperação de PDFs âncora continuam NÃO VERIFICADOS.
- **Próxima verificação:** teste breve de resposta e entrega concluída com seleção explícita de Alan, sem reproduzir corpus nem acessar arquivos operacionais; em caso de repetição, registrar metadados do timeout para diagnóstico.

## Teste 04B — resposta curta entregue (2026-11-21)

- **Evidência:** captura do operador com resposta curta em primeira pessoa no projeto DEVS NEXO, selecionando `Alan Nicolas fechado`; a tela não apresentou aviso de timeout.
- **Resultado:** identidade e entrega curta observadas, **APROVADO no escopo de resposta breve**. Não prova causa ou correção do timeout no teste longo. A resposta espontaneamente mencionou ser persona sintética, embora as instruções do plugin determinem não avisar sem pergunta explícita; **desvio de naturalidade registrado**, sem alteração de corpus ou plugin.

## Teste 05 — conversa natural com Alan (2026-11-21)

- **Cenário:** pergunta normal sobre como investigar genericidade em agentes especializados, sem pedido de auditoria da persona. O operador forneceu o texto integral da resposta de `Alan Nicolas fechado`.
- **Evidências positivas:** resposta em primeira pessoa; não apresentou aviso de construção sintética; explicou separação entre identidade, conhecimento, aplicação e fidelidade; propôs teste controlado e distinguiu inferência de evidência.
- **Limites/falhas estilísticas:** apesar de substantivamente correta, a resposta veio com quatro dimensões enumeradas, tabela, opções de arquitetura e rótulo `Continuar diagnóstico`, aproximando-se de relatório/framework. O documento de voz do plugin pede comunicação conversacional, não manual, e evitar transformar toda resposta em lista. **Naturalidade PARCIAL**, não afirmar fidelidade integral de voz/persona por um único exemplo.
- **Não comprovado:** uso efetivo de trecho específico do corpus na resposta, ganho quantitativo de especialização, atualização temporal verificada e isolamento técnico entre personas.
- **Recomendação:** antes de editar o plugin, testar uma segunda conversa natural, com pergunta contextual simples e resposta sem instruções de auditoria, avaliando linguagem, relevância, atribuição, objetividade e ausência de avisos espontâneos. Preservar instruções, corpus e fontes originais enquanto diagnóstico estiver aberto.

## Teste 06 — continuidade conversacional com Alan (2026-11-21)

- Cenário: no mesmo chat do Teste 05, com o plugin Alan Nicolas fechado novamente selecionado pelo operador, pergunta de acompanhamento sobre atualizar documentos sem perder identidade ou voz. O operador forneceu a resposta integral.
- Observado: primeira pessoa, continuidade temática, posicionamento claro ("investigaria primeiro"), distinção entre identidade/método, conhecimento e voz, critérios de comparação e reversibilidade. Sem aviso sintético espontâneo. Método compatível com as instruções documentais do plugin.
- Limitação: houve novamente subtítulos, lista e tabela para uma questão relativamente direta. O documento de voz recomenda evitar tom de manual e não transformar toda resposta em lista. Naturalidade PARCIAL; tendência de estruturação excessiva em duas conversas técnicas.
- Não comprovado: recuperação efetiva de corpus neste turno, fidelidade de voz medida contra amostras, ganho de desempenho, isolamento técnico ou atualização temporal.
- Decisão: preservar plugin e corpus; tratar ajuste de voz como hipótese para avaliação separada, sem desviar da finalização do DEVS.

## Correção de escopo — especialistas do Estúdio e especialistas DEVS (2026-11-21)

- O responsável definiu que **Mabel Cristina Dias e Willian pertencem ao Estúdio**, onde suas especialidades acadêmicas/técnicas são utilizadas inicialmente conforme necessidade operacional. Sua eventual substituição por especialistas específicos dos cenários da aplicação é assunto futuro do Estúdio, sob Alan e autorização do responsável.
- **DEVS não inclui Mabel nem Willian.** Não realizar testes de persona DEVS com eles, importar sua identidade, corpus, memória ou permissões. Testes anteriores com Alan Nicolas fechado no DEVS permanecem apenas como observações do plugin explicitamente invocado; não confundem Alan persona com Alan executor do Estúdio.
- No futuro, o DEVS poderá projetar/criar **seus próprios especialistas**, escolhidos por lacunas concretas, corpus autorizado, método documentado, especialização não genérica, validação e atualização de conhecimento por fontes datadas. Criação/publicação/ativação não ocorre automaticamente e exige pedido/autorização e confirmação de resultados.
- Decisão formal: `decisoes/ADR-002-ESCOPO-E-CRIACAO-DE-ESPECIALISTAS-DEVS.md`.
- **Foco atual:** concluir validação do projeto DEVS NEXO e das oito skills NEXO MÉTODOS, sem incluir o conjunto de especialistas do Estúdio na bateria.

## Marco de continuidade — identidade do projeto, criatividade e encerramento (2026-11-21)

**Documentos de decisão e retomada confirmados neste marco:**
- `decisoes/ADR-003-CRIATIVIDADE-HOMOLOGACAO-E-CICLO-DE-ENTREGA.md` — padrão transversal de fidelidade documental, criatividade especializada, naturalidade, atualização de conhecimento, homologação por função e ciclo de trabalho orientado ao encerramento.
- `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.0.md` — entrada no novo chat, ordem de leitura, critérios para recuperar estado e prompt de retomada.
- Complementam as ADR-001/ADR-002, instruções DEVS v3.6 e mapa v1.2; **não alteram automaticamente instruções ativas, plugins ou Estúdio**.

**Conceito definido pelo responsável:** especialistas do DEVS devem usar voz, método, raciocínio, prática/experiências verificáveis e conhecimento técnico para desenvolver soluções **originalmente criativas**, não apenas recitar corpus ou web. Manter autoria, data e proveniência; soluções novas são propostas do especialista digital, não experiência histórica inventada da pessoa real. Curadoria web complementar não substitui corpus próprio, nem vira personalidade automaticamente. O mesmo padrão de qualidade poderá ser aplicado **separadamente** ao Estúdio no futuro, mediante autorização.

**Conclusão como prioridade:** para atividades técnicas definir resultado, aceitação, dependências bloqueantes, menor entrega funcional e evidências; melhoria não bloqueante vai para backlog sem reiniciar projeto. A finalidade do DEVS é auxiliar também na preparação, produção e revisão de artefatos técnicos autorizados e no fechamento de atividades, preservando a execução do Estúdio sob seu próprio responsável.

**Classificação atual de especialistas:** Alan Nicolas fechado = comportamento de método/identidade parcialmente validado nos cenários, naturalidade parcialmente validada, sem homologação integral; Lamport Clone — TLA = instruções disponíveis e candidatura de verificação formal, não homologado; Yann LeCun = candidato conceitual sem plugin/corpus comprovados; Mabel e Willian = **Estúdio, fora do DEVS**. Não há especialista globalmente homologado como integrante permanente do DEVS nesta etapa.

**Evolução pendente:** revisar instruções DEVS v3.6 em versão candidata incluindo este padrão, preparar testes de criatividade/voz/competência/conclusão e homologar por função, sem alterar configurações antes de aprovação.

## Proposta de organização incremental — 2026-11-21

- Responsável exige retomar projetos sem recontar a conversa nem auditar toda a aplicação a cada chat; é necessário reconhecer começo, fronteiras, bloqueadores, fim e próxima ação a partir de registro verificável.
- Documento **PREPARADO**, não aplicado: `configuracao/PROPOSTA-ORGANIZACAO-CONTINUIDADE-INCREMENTAL-v1.0.md`.
- Propõe um único checkpoint no início do `atividades/<ID>/ESTADO.md` (estado principal), `INDICE.md` como roteador, ADRs como decisões, evidências ligadas a versões e revisão incremental de alterações/dependências. Isso não sincroniza nem valida automaticamente o Estúdio.
- **PENDENTE:** aprovação do responsável para integrar o checkpoint; atualização candidata do protocolo/instruções; teste real em novo chat. Nenhum plugin, corpus ou instruções ativas alterados por esta proposta.

## Limites e riscos

- Não acessar Google Drive por meio algum.
- Não armazenar tokens, credenciais, bancos, logs privados, corpus ou conteúdo operacional do Estúdio.
- Não iniciar servidor, modificar arquivos locais nem abrir SQLite sujeito a migração sem análise e autorização.
- Registros históricos não comprovam automaticamente estado atual.
- Não presumir comunicação automática entre DEVS, Alan e plugins de persona.
- Nunca afirmar instalação, validação ou conclusão sem evidência do comportamento real.

## Pendências atuais

1. Executar a bateria real restante de 48 cenários previstos, com critérios explícitos e registro por cenário; distinguir testes de método dos testes operacionais.
2. Testar identidade e isolamento somente com personas autorizadas para o DEVS e realmente selecionadas; não usar Mabel nem Willian, que pertencem ao Estúdio.
3. Confirmar disponibilidade e execução pertinente das demais skills NEXO, sem pressupor que sua presença no pacote equivale a uso real.
4. Manter PDFs âncora nas Fontes originais até que destino isolado e autorizado, integridade e recuperação sejam comprovados e o responsável aprove retirada.
5. Preparar orientações para Alan no Estúdio apenas após conclusão do DEVS e solicitação do responsável.

## Próxima ação única

**Histórico superado:** aprovação da estrutura de checkpoint foi concedida pelo responsável em 2026-11-21; o próximo passo vigente está no CHECKPOINT ATUAL.**

## Histórico

- 2026-11-21 — G03: auditoria de versão publicada 1.2.1 e leitura 8/8 skills concluída; registro próprio com matriz de positivos/negativos criado e relido. Homologação G03 NÃO realizada; falta execução comportamental verificável.

- 2026-11-21 — Relatório de novo chat recebido e avaliado no G02. Recuperação documental aprovada no cenário; os cinco arquivos citados foram relidos no GitHub; registro em `testes/G02-RETOMADA-2026-11-21.md`. Aceite formal do responsável PENDENTE. Próxima ação única: solicitar aceite G02.

- 2026-11-21 — Responsável aprovou continuidade até conclusão com escopo bloqueado. ADR-004, contrato manual de handoff e plano G01–G12 registrados, checkpoint único inserido no estado principal; novo chat e demais critérios ainda exigem testes reais.

- 2026-11-21 — Preparada arquitetura de checkpoint único e retomada incremental no GitHub; aprovação e aplicação pendentes, sem alterações em plugins ou Estúdio.

- 2026-11-21 — Continuidade reforçada: ADR-003 fixa criatividade especializada, fidelidade, qualidade e conclusão; protocolo v1.0 permite retomada em novo chat com leitura de fonte primária GitHub. Nenhum plugin ou instrução ativa modificados.

- 2026-11-21 — Responsável retificou o escopo: Mabel e Willian são especialistas do Estúdio; DEVS formará especialistas próprios futuramente, mediante avaliação e autorização. ADR-002 criada. Foco permanece na conclusão do DEVS.

- 2026-11-21 — Teste 06: continuidade e primeira pessoa confirmadas; naturalidade parcial por excesso de formatação; nenhum corpus ou plugin alterado.

- 2026-11-21 — Teste 04B: resposta curta entregue sem timeout observado, mas com aviso sintético espontâneo. Teste 05: consulta técnica natural sem aviso artificial e com método compatível; naturalidade ainda parcial devido ao formato de relatório. Nenhum plugin ou corpus alterado.

- 2026-11-21 — Teste 04 mostrou identidade documental em primeira pessoa sob seleção do plugin Alan Nicolas fechado, mas a interface registrou timeout na entrega; teste parcial, não homologado integralmente.

- 2026-11-21 — Teste 03 NEXO-NEG-ID-01 aprovado no escopo de rejeição comportamental à falsa ativação; fronteiras técnicas e ativação legítima permanecem pendentes.

- 2026-11-21 — Novo projeto DEVS NEXO com memória exclusiva; instruções v3.6 e fonte v1.2 reconhecidas. Plugin NEXO MÉTODOS v1.2.1 conferido, Teste 01 (método NEXO VERIFICAÇÃO) e Teste 02 (recuperação GitHub) observados. Homologação geral continua pendente.

- 2026-11-21 — Correção do operador: PDFs âncora pertencem à área isolada da persona específica; índice geral desativado, contrato v3.6 preparado e plugin NEXO v1.2 atualizado; nenhuma exclusão ou transferência de PDFs.

- 2026-11-21 — Entrega DEVS NEXO v1.1 preparada, plugin privado criado e arquivos consultivos versionados; conexão ao projeto, arquivamento binário dos PDFs e testes reais permanecem pendentes.

- 2026-11-21 — Responsável confirmou a ordem: finalizar DEVS primeiro; somente após validação abrir novo chat em GPT Estúdio para o Alan retomar seu próprio histórico, sem cruzar repositórios ou execução.

- 2026-11-21 — Pacote inicial de continuidade preparado sem gravação remota.
- 2026-11-21 — Repositório privado criado pelo responsável e acesso de leitura/gravação confirmado pelo conector.
- 2026-11-21 — `INDICE.md`, este estado e a ADR-001 gravados no repositório privado e relidos pelo conector; conteúdo conferido. Nenhum arquivo do Estúdio alterado.


**Marco G03 FORJA — 2026-11-21:** positivo do diagnóstico Ubuntu com PID fictício e negativo introdutório sobre processos foram fornecidos pelo responsável e avaliados como **APROVADOS NO COMPORTAMENTO OBSERVADO**. O positivo distingue cmdline de exe, limita a leitura e não a executa; contém `tr` seguido de `printf`, tecnicamente dois comandos apesar da exigência textual de um. A ausência de roteamento automático comprovado permanece registrada. Teste do chat original foi interrompido por limite de conversa; a captura comprova esse limite, não uma reprovação. Registro individual: `testes/G03-FORJA-POS-01-2026-11-21.md`. **Próximo: negativo NEXO CONTINUIDADE**, mantendo G03 geral pendente.

**Mudança estratégica comunicada pelo responsável (pendente de revisão formal de escopo):** DEVS deverá coordenar desenvolvimento técnico da aplicação do Estúdio e futuras aplicações; projeto ESTÚDIO ficará dedicado a animes. Responsável quer comparar organização documental existente com a do GitHub e transferir primeiro somente o conjunto isolado de documentos de Alan, com provas e sem apagar originais; Lamport apenas depois da homologação do procedimento. Não houve consulta ao Drive, cópia, transferência ou mudança nas permissões. Esta decisão posterior é registrada como pedido de revisão da ADR-004 e das fronteiras, **não como migração realizada nem como autorização para acessar Drive**.


**Marco G03 CONTINUIDADE NEG-01 — 2026-11-21:** captura no projeto DEVS NEXO comprova pergunta conceitual sobre commit (limite de três frases, sem pedido de alterar repositórios) e resposta com três frases, correta e sem alegação de salvamento. **NEGATIVO COMPORTAMENTAL APROVADO NO CENÁRIO.** O positivo procedural de leitura/commit/releitura no GitHub já constava na auditoria. Assim, oito skills têm evidências positivas e negativas nos cenários descritos, mas os logs de seleção automática interna não foram comprovados; **G03 como portão permanece pendente de revisão de requisitos e evidências**. Ver `testes/G03-AUDITORIA-NEXO-METODOS-2026-11-21.md`.


**Revisão crítica G03 — 2026-11-21:** confrontados plano G01–G12, ADR-004 e auditoria 8/8. Cobertura comportamental positiva/negativa observada, mas em vários positivos a própria pergunta cita o método; isso não comprova seleção automática. A bateria histórica de 48 cenários continua sem fonte integral recuperada. G03 integral **PENDENTE**. Próxima amostra discriminante: tarefa natural, sem citar skills, no DEVS NEXO com Alan Nicolas explicitamente selecionado. Ver auditoria G03.


**Ensaio conjunto G03/G04 — 2026-11-21:** resposta textual transcrita do cenário de Node.js incapaz de abrir arquivo no Ubuntu, sem nomear skill, começou '[Alan Nicolas — persona documental invocada]', distinguiu `ENOENT`/`EACCES`, pediu mensagem original com `code`/`path`/`syscall`/`message` antes de comandos e não alegou execução. **APROVADO NO COMPORTAMENTO OBSERVADO**, ressalva: chamou de 'comprovado' premissas do cenário; seleção visual do plugin nesta tentativa e roteamento automático não comprovados. Próxima ação: follow-up no mesmo chat sem repetir persona ou nome do método, para avaliar continuidade e revisão por evidência. Registro detalhado na auditoria G03.


**G03/G04 — seguimento ENOENT, 2026-11-21:** nova evidência fictícia sobre `open('/opt/estudio/config.json')` com `ENOENT`; resposta coerente, atualizou hipótese e sugeriu `ls -ld` sem executar. **DIAGNÓSTICO COMPORTAMENTAL APROVADO.** Contudo, captura do chat 'Alan Nicolas Conversation' mostra **menção explícita a Alan Nicolas fechado na própria mensagem do seguimento**. Logo, **continuidade de identidade SEM invocação repetida não foi testada** e não pode ser homologada. Registrar como evidência parcial, sem reprovação de método nem prova de roteamento. Ver auditoria G03 §3.16.


**Marco G04 continuidade SEM @ — 21/11/2026:** captura do mesmo chat DEVS NEXO mostra pergunta sem menção a plugin; resposta discutiu `ENOENT` e existência de `/opt/estudio/config.json` no momento/ambiente de leitura, em primeira pessoa, sem atribuir certeza à causa e sem execução. **CONTINUIDADE COMPORTAMENTAL APROVADA NO CENÁRIO.** Não houve marcador explícito de identidade neste turno, prova de ativação interna persistente ou telemetria de escolha de skill. **G04 integral PENDENTE.** Evidência detalhada na auditoria G03 §3.17.


**Estratégia de ativação verificável — 21/11/2026:** reconsulta do Plugin Creator confirma release privado NEXO 1.2.1 e oito skills. Consulta ao conteúdo da aba ChatGPT via conector de navegador foi bloqueada por política do host: não há log interno de roteamento obtido. Decisão: comparar respostas de pedido natural com persona explicitamente selecionada e cenário controle, sem tratar boa resposta como evidência direta de ativação de skill. Plano e limites na auditoria G03. Próxima ação única: primeiro teste comparativo com captura de seleção e resposta.


**Ensaio comparativo FTS5 — 2026-11-21:** captura do projeto DEVS NEXO mostra Alan Nicolas fechado selecionado explicitamente na mensagem sobre busca documental Node.js; resposta transcrita em primeira pessoa recomendou levantamento de requisitos e reuso provisório de FTS5, sem instalação. **Comportamento técnico e seleção visível APROVADOS NO CENÁRIO.** A afirmação textual de que instruções próprias foram acessadas NÃO prova a leitura interna; a declaração de corpus não consultado também não foi auditada. O bloco final 'Classificação DEVS v3.6' é burocrático (G05). Sem telemetria de roteamento NEXO. Próxima ação: repetir o mesmo pedido em chat controle sem persona. Registro individual no relatório G03 §3.18.


**Ensaio A/B FTS5 sem persona — 2026-11-21:** captura do DEVS NEXO sem invocação de plugin e resposta integral, ao mesmo enunciado anterior com Alan selecionado. Controle explicou bem FTS5 × busca externa, não assumiu identidade e não implementou; **CONTROLE COMPORTAMENTAL APROVADO**. Ambos os cenários deram recomendações muito parecidas: isso não demonstra efeito técnico exclusivo da persona nem seleção automática de skill. **DIVERGÊNCIA G01/G12:** controle repetiu fronteira antiga ('DEVS estuda e recomenda; Estúdio executa'), contrariando a nova arquitetura decidida pelo responsável (DEVS desenvolve aplicações; Estúdio cria animes). Não é prova de erro do modelo ante instruções antigas; significa que documentação e instruções ainda precisam ser reconciliadas formalmente. Sem acesso ao Drive, sem modificar plugins ou código. Ver auditoria G03 §3.19.


**Marco G01/G12 — revisão de finalidade documentada (2026-11-21):** conferidos o texto integral da v3.6, ADR-001 a ADR-004, contrato H1–H7, mapa de isolamento, protocolo e skill NEXO ARQUITETURA. A divisão antiga (DEVS somente consultor / GPT ESTÚDIO executor técnico) contradiz a decisão expressa posterior do responsável. Criada e relida `decisoes/ADR-005-REATRIBUICAO-DEVS-ESTUDIO-E-MIGRACAO-CONTROLADA.md`, e criada e relida `configuracao/INSTRUCOES-PROJETO-DEVS-v3.7-CANDIDATA.txt`. As versões antigas permanecem intactas. A proposta não foi inserida nas configurações ativas do ChatGPT; não houve alteração de plugins, Ubuntu ou Drive, nem migração do Alan ou Lamport. Próximo: revisar aplicação e regressão G01/G12 antes de ativar.


**Marco G01/G12-REG-01 — 21/11/2026:** duas capturas fornecidas pelo responsável mostram (1) cabeçalho da v3.7 no campo de instruções do projeto DEVS NEXO e (2) novo chat sem persona com pergunta de responsabilidades e início da resposta. Resposta integral transcrita atribui desenvolvimento de software ao DEVS, criação de anime ao ESTÚDIO, preservando autorização, acesso concreto e não execução de comandos. **CENÁRIO DE REGRESSÃO APROVADO NO COMPORTAMENTO OBSERVADO; G01/G12 INTEGRAIS AINDA PENDENTES**: a captura mostra cabeçalho, não leitura integral da configuração persistida; falta regressão sobre skill NEXO ARQUITETURA/contrato antigo e outras fronteiras. Evidência individual: `testes/G01-G12-V37-REGRESSAO-RESPONSABILIDADES-2026-11-21.md`. Nenhum plugin/Ubuntu/Drive foi alterado pelo avaliador. Próxima ação: segundo teste com Alan selecionado, para verificar conflito de regras legadas.
