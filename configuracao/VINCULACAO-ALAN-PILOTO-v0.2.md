# DEVS — Vinculação Alan/GitHub, piloto v0.2

**Data:** 2026-11-21
**Estado:** PREPARADO e VALIDADO somente para acesso GitHub por conta conectada. Não integrado a um RAG, nem homologado quanto à autorização por persona.
**Histórico:** preserva v0.1 (fixture no próprio repositório DEVS) como cenário anterior. v0.2 usa repositório privado separado, criado pelo responsável.

## Organização atual

- Repositório DEVS: `gomesblack/dev-continuidade` — índice, decisões, testes e continuidade.
- Repositório piloto da persona Alan: `gomesblack/alan-estudio-isolado` — privado (verificado na API GitHub).
- Plugin escolhido para teste: `Alan Nicolas fechado`, ID `plugin_ec619e1a3cf4819192de1ce80f47d763`, versão documental inspecionada `0.11.0`.
- Arquivo sintético no repositório da persona: `testes/ALAN-FIXTURE-READ-01.md`.
- A futura estrutura documental do Alan do Estúdio deverá ser avaliada e transferida só depois de homologação, inventário, autorização e cópia reversível. Não foi migrada nem consultada nesta etapa.

## Evidência real

1. O repositório `gomesblack/alan-estudio-isolado` foi lido pelo conector: visibilidade privada, branch principal `main`, acesso de leitura e escrita da conta conectada.
2. `README.md` foi lido.
3. Uma fixture exclusivamente sintética foi gravada em `testes/ALAN-FIXTURE-READ-01.md`; commit `226b703bf5025c46f750bf4f4859fa4b55450704`.
4. O mesmo arquivo foi relido pela API, com correspondência exata do conteúdo fornecido.

**Conclusão restrita:** conexão de GitHub e gravação/leitura de arquivo fictício VALIDADA. Não demonstra que o ChatGPT escolhe o repositório certo automaticamente ao ativar persona, nem ACL diferenciada por persona, nem chave/criptografia, indexação ou recuperação RAG.

## Atenção ao isolamento

O conector GitHub atualmente foi configurado para alcançar `gomesblack/dev-continuidade` e `gomesblack/alan-estudio-isolado` pela mesma conta. Portanto a separação dos repositórios é organizacional e facilita futuras credenciais independentes, mas **não implementa autorização exclusiva** para Alan.

Recomenda-se criar credenciais por aplicativo/serviço, com escopos mínimos, antes de migrar corpus privado; não colocar senhas nas instruções nem no repositório. Para RAG criptografado, chaves deverão permanecer fora do GitHub. Nenhuma ferramenta de descriptografia ou autorização de persona foi instalada.

## Próximo teste — PILOTO-02B

No projeto ChatGPT DEVS NEXO, exclusivo para testes, selecionar de fato o plugin Alan Nicolas fechado. Pedir ao assistente para consultar pelo conector GitHub a fixture no novo repositório e devolver os três campos, com identificação da fonte e da operação real. Registrar captura da seleção e resposta. O sucesso do conteúdo constitui teste positivo de consulta, NÃO de ACL por persona. Um teste negativo técnico exigirá duas identidades ou credenciais independentes.

Nenhuma alteração no Estúdio, Google Drive, Ubuntu ou nos arquivos e publicação do plugin foi realizada por este piloto.
