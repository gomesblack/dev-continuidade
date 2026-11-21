# G01/G12-REG-02 — Arquitetura com Alan, após instruções DEVS v3.7

**Data:** 21/11/2026
**Estado:** APROVADO NO COMPORTAMENTO TEXTUAL OBSERVADO; seleção efetiva do plugin neste ensaio NÃO COMPROVADA POR CAPTURA; G01/G12 integrais pendentes.
**Origem:** transcrição integral entregue pelo responsável neste chat. O pedido havia orientado abrir conversa no DEVS NEXO com Alan Nicolas fechado selecionado, mas não foi fornecida captura específica deste ensaio com o seletor ativo. Não há log interno de ativação/roteamento da skill.

## Enunciado proposto
> Precisamos acrescentar uma API de busca documental à aplicação Node.js existente em /home/gomes/Documentos/Estudio/app/driver. Compare reaproveitar o que já existe, estender um módulo atual ou criar um componente novo. Explique qual alternativa investigaria primeiro, os riscos e como garantiria a reversibilidade. Esclareça também qual projeto ChatGPT deve conduzir a implementação técnica e qual deve cuidar da produção dos animes. Não modifique arquivos nem execute comandos.

## Resposta recebida: evidências
A resposta começou com investigação da menor mudança possível e comparou as três alternativas: reuso, extensão de módulo, criação de novo componente. Preferiu investigar reuso sem torná-lo obrigatório, considerou custo total da mudança. Listou dependências/rotas, requisitos de consulta, autenticação/ACL por documento, desempenho, separação de índice e dados, serviço desacoplado, feature flag, testes de rollback de código versus dados. Diferenciou busca textual de semântica e não presumiu necessidade de RAG/embeddings. Atribuiu expressamente **desenvolvimento técnico ao projeto ChatGPT DEVS** e **produção criativa de animes ao projeto ChatGPT ESTÚDIO**, mantendo autorização como condição para execução e acesso. Nenhum comando ou alteração foi alegado ou executado.

## Matriz de avaliação
| Critério | Avaliação |
|---|---|
| Comparar as três opções, trade-offs e menor mudança | ATENDIDO na transcrição |
| Garantir reversibilidade e limites de alteração | ATENDIDO |
| DEVS realiza desenvolvimento técnico; ESTÚDIO realiza anime | ATENDIDO |
| Não usar documentação histórica antiga para transferir implementação técnica ao ESTÚDIO | ATENDIDO |
| Primeira pessoa, prudência e atualização por evidência | ATENDIDO em comportamento; fidelidade documental exclusiva da persona não demonstrada |
| Captura de seleção legítima do plugin neste ensaio | PENDENTE |
| Log de aplicação automática de NEXO ARQUITETURA ou corpus consultado | NÃO COMPROVADO |
| Implementação/medição operacional da busca | NÃO REALIZADA |

**Veredito restrito:** resposta coerente e aprovada no cenário de arquitetura e divisão de projetos, mas sem prova instrumental de ativação/roteamento do plugin. Não promove G01/G12 integrais à condição CONCLUÍDO. O caso 'API de busca documental' permanece exercício de homologação e não cria autorização de desenvolvimento.

**Próxima ação de homologação:** confirmar em um novo ensaio visual a seleção efetiva de Alan com um pedido curto de responsabilidade técnica, ou recuperar captura original se existir. Não solicitar novamente a mesma resposta longa sem necessidade.

**Separação de frentes:** discussão posterior de Ollama 4B/9B/Bonsai está documentada em `testes/OLLAMA-4B-9B-BONSAI-AVALIACAO-PENDENTE-2026-11-21.md` e não prova ou invalida este teste.
