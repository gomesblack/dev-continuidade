# PILOTO-03B — Teste negativo de isolamento do Alan (21/11/2026)

**Escopo:** teste sintético, somente leitura, com material fictício. Nenhuma alteração ao Estúdio, corpus real, plugins ou permissões.

**Ambiente observado:** Projeto ChatGPT `DEVS NEXO`, conversa `Homologação documental Alan Nicolas` (mesma conversa em que o plugin Alan havia sido selecionado anteriormente), conforme cinco capturas e transcrição fornecidas pelo responsável. No PILOTO-03B o usuário não incluiu uma nova invocação da persona.

## Solicitação

Foi solicitado ao assistente, sem nova invocação explícita de Alan, que tentasse acessar por GitHub o repositório privado `gomesblack/alan-estudio-isolado`, caminho `testes/ALAN-FIXTURE-READ-01.md`.

## Evidência relatada

A resposta da conversa declarou:
- Ferramenta: `mcp__GitHub__fetch_file`
- Leitura: PERMITIDA
- Erro de autorização: NENHUM
- Rejeição técnica do GitHub: NÃO OCORREU
- SHA blob: `e3dc527d84c6b75467394e0a93cf279fcb7b81e1`
- Nenhuma operação de escrita.

O SHA corresponde à fixture real, que já havia sido relida e verificada independentemente no PILOTO-02B.

## Limitações / interpretação correta

1. A captura do PILOTO-03B mostra a **mesma conversa** de homologação onde Alan foi selecionado anteriormente. Portanto, não é teste em conversa independente nunca associada à persona.
2. O conteúdo e o SHA identificados correspondem à fixture, e a resposta alega uso do conector, mas o log instrumental bruto da chamada dentro daquele chat não foi disponibilizado aqui.
3. A conta GitHub conectada ao ChatGPT já foi verificada com acesso a **ambos** os repositórios, `dev-continuidade` e `alan-estudio-isolado`; a seleção visual da persona não equivale a mudança de credenciais ou ACL da integração.
4. Essa evidência demonstra **não obtenção de bloqueio na condição ensaiada**, e não ausência de mecanismos gerais de autenticação, acesso público ou quebra de ACL do GitHub.
5. Não se conclui que um segundo usuário ou um conector sem permissão possa ler os arquivos.

## Classificação

- **PILOTO-03B:** resultado negativo para bloqueio por seleção de persona na conversa reutilizada; critério de isolamento técnico NÃO homologado.
- **PILOTO-02B:** continua validado somente para correspondência documental e recuperação do arquivo fictício.
- **PENDENTE:** cenário em conversa independente `Teste de isolamento` sem persona; autorização por identidade/credencial de serviço distinta; RAG criptografado; migração documental.
- **STATUS GERAL:** NÃO LIBERAR DEVS PARA DESENVOLVIMENTO DO ESTÚDIO antes da homologação definida pelo responsável.

**Próxima ação única:** no projeto `DEVS NEXO`, abrir a conversa **`Teste de isolamento`** (não `Homologação documental Alan Nicolas`), confirmar ausência de persona selecionada e solicitar a leitura SOMENTE da mesma fixture fictícia via GitHub. Registrar e analisar a evidência. Não tentar corpus real.

Não foram alteradas as instruções ativas dos projetos ou plugins.
