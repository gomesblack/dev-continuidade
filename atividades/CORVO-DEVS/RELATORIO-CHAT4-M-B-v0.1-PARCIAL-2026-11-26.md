# CORVO DEVS — Chat 4 — M-B: relatório de inspeção não invasiva (parcial)
**Versão:** 0.1 | **Data:** 26/11/2026 | **Natureza:** continuidade consultiva, leitura documental e metadados, sem operação local.
**Autoridade:** D01 aprovada pelo responsável somente como decisão arquitetural; M-B autorizada exclusivamente para inspeção não invasiva; G01/G12 continuam prioritários.
**Estado:** INSPEÇÃO PARCIAL — NÃO HOMOLOGADA. Nenhuma trilha local Ubuntu executada. Não equivale à inspeção total M-B nem à entrega final de aceite.

## 1. Fontes efetivamente consultadas no GitHub privado (main)
- `INDICE.md`, blob `df4dcbd80dbc6b510a7ff35e85a7f11eddb953f6` (leitura atual).
- `atividades/DEVS-NEXO/ESTADO.md`, blob `17ed511f25e9a23334179a2083e76a0454430cc7`: G01/G12 não concluídos; revisão da finalidade DEVS/ESTÚDIO e conflitos legados pendentes.
- `atividades/CORVO-DEVS/ESTADO.md`, versão 1.7, blob `81b57e1b25a7e7fa1240fc3d047172bcf7b4c560`: D01 aprovada, M-B não iniciada no checkpoint.
- `atividades/CORVO-DEVS/ENCAMINHAMENTO-CHAT4-M-B-v1.0.md`, blob `1cd28170bc37be5184ed27b5936eccc849fa5a89`: missão, escopo a–g e limites.
- `atividades/CORVO-DEVS/CORVO-DEVS-PACOTE-CHAT3-CHAT1-v0.1.md`, blob `5635397a357b3a2cbcb594c998a49bb679e636b9`: matriz AG-01–26, V01–23 e análises candidatas, não viabilidade comprovada.
- `atividades/NEXO-INTEGRACAO-CORVO-CORMAIL/RETOMADA-CONSOLIDADA-2026-11-22.md`, blob `d387712598e061813f6935ead4a3de25a065c88e`: operações antigas do piloto, sem garantia de estado atual.
- `atividades/COR-MAIL-01/ESTADO.md`, blob `cff7df8cb3a75d798fe4b744552e34e09d97a51f`: análise histórica de composição e bloqueios B1–B5.
- `testes/OLLAMA-4B-9B-BONSAI-AVALIACAO-PENDENTE-2026-11-21.md`, blob `d293b7110e3307f77d7fb47fcdb0bab5a8a29868`: relatos não equivalentes a benchmark.

## 2. Inventário por trilha M-B (a–g)
| Trilha | Evidência atualmente acessível | Classificação e lacuna |
|---|---|---|
| a) Ubuntu/driver | Caminho histórico `/home/gomes/Documentos/Estudio/app/driver`; em `src/app.mjs` foram registrados `createApp`, `mailRuntime`, `STUDIO_MAIL_ENABLED` e SQLite padrão | DOCUMENTADO HISTORICAMENTE. Existência, árvore, versões, dependências e estado atual **NÃO VERIFICADOS**. |
| b) Gateway | Histórico do bot `corvo-guardiao.mjs`, `corvo-gateway-core.mjs`, entrada Discord, MCP fictício e patch de linha vazia | DOCUMENTADO HISTORICAMENTE. Local, metadados, versão, permissões e estado pós-patch atuais **NÃO VERIFICADOS**. |
| c) COR-MAIL | Registros de `mail-production-authority.mjs`, `mail-trusted-host.mjs`, `mail-durable.mjs` e Stage 05 sintético; barreira `MAIL_VERIFIED_AUTHORITY_REQUIRED` | TRECHOS HISTÓRICOS. B1/B3 críticos; B2/B4/B5 pendentes. Código atual, efetividade e persistência produtiva **NÃO VERIFICADOS**. |
| d) Hardware/Ollama | Relatos de `qwen3.5:4b`, `qwen3.5:9b-q4_K_M`; 4B provisório, Bonsai sem identificação precisa | HISTÓRICO. CPU, RAM, GPU, VRAM, disco, versão Ollama, modelos instalados e desempenho atual **NÃO VERIFICADOS**. Nenhuma seleção ou benchmark. |
| e) Plataforma | Conector GitHub desta sessão confirma leitura do repositório privado `gomesblack/dev-continuidade`; metadados: branch `main`, leitura/escrita concedidas nesta conexão. Capturas históricas referem opção Tunnel e ausência de túneis naquele momento | COMPROVADA somente a conexão documental GitHub atual. Plano, conta OpenAI Platform, disponibilidade de Tunnel, conexão produtiva e identidade individual **NÃO VERIFICADOS**. |
| f) Integração/segurança | Caminhos candidatos: Executor→Gateway→recursos, MCP stdio/HTTPS/túnel e eventual contexto externo autenticado. Prova histórica: restrição da instalação GitHub e negativa HTTP 404 a fixture do repositório Alan | PROPOSTAS/HISTÓRICO. D05 identidade individual, D06 prevenção de contorno, D07 integração híbrida continuam **BLOQUEANTES**. Nenhum ALLOW/DENY executado nesta fase. |
| g) Prioridade/recuperação | Checkpoint DEVS NEXO atesta G01/G12 incompletos; ADR-005 e REG-04 apontam conflitos de atribuição; registros de backup/recuperação futura | COMPROVADO DOCUMENTALMENTE: prioridade concorrente não resolvida. Backup, rollback, laboratório e recuperação reais **NÃO VERIFICADOS** e não executados. |

## 3. Matriz de evidência
| COMPROVADO NESTA SESSÃO | HIPÓTESE OU PROPOSTA | NÃO VERIFICADO |
|---|---|---|
| GitHub privado acessível; oito documentos relidos; D01 aprovada documentalmente; G01/G12 ainda pendentes no checkpoint; escopo M-B restrito | Reuso do driver/Gateway/COR-MAIL, fluxo externo autenticado, modelos 4B/9B, possíveis conectividades MCP | Estado e conteúdo atuais no Ubuntu; serviços; credenciais e ACL individuais; COR-MAIL produtivo; hardware, Ollama e Tunnel; execução, persistência e recuperação |

**Diferença frente ao histórico:** nenhuma mudança operacional detectável; simplesmente não houve inspeção local atual que permitisse afirmar igualdade ou alteração de versões. O estado histórico não é promovido a COMPROVADO operacional.

## 4. Decisões, bloqueios e preservação de critérios
- **D01:** APROVADA em 26/11/2026, exclusivamente arquitetural; Etapa 0 própria obrigatória no destino 2A, proporcional ao risco, autoridade final do usuário. Implementação e teste pendentes.
- **D02, D03, D04, D08:** propostas aceitas, ainda sem decisão definitiva.
- **D05, D06, D07:** bloqueantes para implantação; faltam identidade técnica, prevenção de rotas de contorno e verificação de integração.
- **B1 e B3:** críticos, sem liberação para efeitos reais. **B2, B4 e B5:** pendentes. Preservar `MAIL_VERIFIED_AUTHORITY_REQUIRED`.
- **AG-01–26:** matriz integral mantida no pacote original, 1 item documentado em alcance delimitado (AG-04) e 25 condicionais conforme parecer anterior; nenhuma reclassificação de prontidão. Inventário futuro impacta sobretudo AG-03/05/10/11/12/13/15/18/20/21/23/24/26, sem eliminar os demais.
- **V01–23, onze critérios e 90 IDs históricos:** preservados por referência às fontes; zero testes novos, zero homologações.
- Divergência da NOTA 04 (checkpoints intermediários) e identificação P01 v0.3 inferida seguem pendentes de conferência quando materialmente necessárias.

## 5. Riscos e portões seguintes
A inspeção M-B não é autorização de M-C–M-H, implantação, testes operacionais, treinamento nem troca de modelo. Não confundir seleção do plugin com credencial do Executor; nem aprovação Discord com autorização do servidor. Necessário futuramente identificar versão e dependências atuais; planejar backup consistente e rollback antes de qualquer intervenção; obter prova de isolamento e de recuperação em ambiente autorizado antes de homologação. Não existem evidências para estimar custo/compatibilidade do runtime atual.
**Impacto de prioridade:** G01/G12 continuam incompletos, com conflitos documentais REG-04 não corrigidos. Não executar inspeção local que retire atenção ou recursos da homologação vigente. A consulta documental feita aqui não alterou essa prioridade.

## 6. Próxima ação única / retorno ao Chat 1
**PRÓXIMA AÇÃO:** Chat 1 avaliar o conflito de agenda G01/G12 e manter sua conclusão como prioridade; somente prosseguir para a primeira leitura estática do driver no Ubuntu quando compatível, usando um comando seguro por rodada, após o operador fornecer a saída. Sem acesso remoto ao Ubuntu nesta sessão.
**Retorno manual:** apresentar ao Chat 1 o link deste relatório, versão, commit e limitações; publicação no GitHub não notifica outro chat automaticamente.
