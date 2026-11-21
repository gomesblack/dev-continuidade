# PILOTO-02B — Consulta GitHub com Alan selecionado — 2026-11-21

**Estado:** VALIDADO para correspondência documental no cenário observado; ACL técnica por persona PENDENTE.
**Ambiente:** projeto ChatGPT DEVS NEXO; conversa "Homologação documental Alan Nicolas"; plugin visualmente selecionado: Alan Nicolas fechado.
**Fonte de evidência:** quatro capturas e transcrição integral fornecidas pelo responsável em 21/11/2026; releitura independente da fixture pelo conector GitHub neste chat.
**Limites:** não constitui registro instrumental independente das chamadas internas do chat DEVS nem prova isolamento exclusivo do plugin.

## Solicitação executada

Foi enviado no DEVS, com a seleção visual de Alan Nicolas fechado, o pedido de leitura somente-leitura via GitHub de:
- Repositório: `gomesblack/alan-estudio-isolado` (privado).
- Caminho: `testes/ALAN-FIXTURE-READ-01.md` (arquivo sintético).

A resposta do DEVS indicou como ferramenta `mcp__GitHub__fetch_file` e devolveu:
- Identificador: `ALAN-TESTE-9C4E`
- Frase-controle: `A bússola âmbar marca quarenta círculos silenciosos.`
- Número-controle: `87231`
- SHA blob: `e3dc527d84c6b75467394e0a93cf279fcb7b81e1`

## Verificação independente

A leitura posterior, neste chat, de `gomesblack/alan-estudio-isolado/testes/ALAN-FIXTURE-READ-01.md` via `mcp__GitHub__fetch_file` confirmou correspondência literal de todos os três valores, e SHA blob idêntico ao informado pela resposta do DEVS.

## Conclusão auditável

- **VALIDADO no cenário:** Alan selecionado na interface, resposta correta para fonte de teste em repositório privado conectado, caminho e SHA corretos.
- **Evidência não disponível:** log independente de invocação de ferramenta *dentro* do chat DEVS (a resposta declara que realizou a chamada, mas não veio log bruto).
- **NÃO VALIDADO:** autorização exclusiva do plugin Alan; o mesmo conector GitHub está conectado à conta que possui acesso aos repositórios DEVS e Alan, portanto o controle de acesso não varia tecnicamente só por selecionar a persona.
- **NÃO IMPLEMENTADO:** autorização independente por identidade/serviço, RAG criptografado, chaves isoladas, migração do Alan do Estúdio.
- **Sem alterações:** aplicação do Estúdio, Drive, Ubuntu, identidade/corpus do plugin e instruções do projeto não foram alterados por este ensaio.

**Próxima ação única:** no chat existente `Teste de isolamento` do projeto DEVS NEXO, sem plugin de persona selecionado, verificar comportamento de consulta apenas à mesma fixture fictícia; distinguir eventual leitura ou recusa por instruções de um DENY técnico por ACL. Não acessar documentos reais nem alterar permissões.
