# DEVS — Mapa de proveniência e isolamento de fontes (v1.2)

**Estado:** PROPOSTA de fonte essencial do Projeto DEVS; não equivale a conexão automática de plugins.

## Domínios sem mistura
1. **Instruções DEVS:** limites, consulta técnica e decisões do operador.
2. **Plugin de persona efetivamente selecionado:** identidade, método, habilidades e corpus acessível próprios da persona.
3. **Corpus âncora isolado do especialista:** conjunto documental atribuído expressamente ao especialista concreto, conforme proveniência e autorização. É vinculado ao seu escopo, **não** à biblioteca geral do DEVS. Não atribuir automaticamente ao Alan executor nem a outro plugin.
4. **NEXO:** oito skills consultivas auxiliares; não assume identidade ou corpus do especialista.
5. **GitHub do DEVS:** somente decisões, metodologia, testes e continuidade consultiva, sem PDFs/corpus privados de especialista.

## Consulta correta
- Quando um plugin for efetivamente invocado, confirmar identidade documental e recursos acessíveis. Só consultar a biblioteca isolada autorizada daquele `persona_id`, se a plataforma oferecer acesso. Caso contrário, declarar que a consulta é PENDENTE e não simular.
- Uma área por especialista exige **fronteira real de autorização** (repositório privado com acesso dedicado, armazenamento do plugin com permissões, ou solução equivalente), nunca apenas pastas num repositório comum.
- PDFs servem como **âncoras de conhecimento** para a persona específica. Não são regras operacionais, não alteram configuração da persona nem integram automaticamente o corpus de outros especialistas.
- A eventual destinação do corpus deve ser definida e validada por seu responsável. Não copiar os arquivos para outro projeto ou GitHub por inferência.

## Estado atual
- Os PDFs já fornecidos ao Projeto ChatGPT não foram apagados; não excluí-los antes de confirmar destino isolado, integridade e recuperação pela persona correta.
- O inventário PDF anteriormente chamado `biblioteca/INDICE.md` foi classificado incorretamente como biblioteca geral DEVS. Está **SUPERADO** e não deve ser utilizado para indexação ativa.
- A aplicação interna do DEVS permanece `gomesblack/dev-continuidade`, somente para continuidade e regras do DEVS.
- O Estúdio, o executor Alan e os plugins de persona têm responsabilidades diferentes. O DEVS não acessa Google Drive.

## Critério para validação
Um teste de invocação real deve demonstrar: especialista certo → acesso autorizado → recuperação de uma âncora do próprio especialista → referência verificável → nenhum conteúdo cruzado → resultado no método e na identidade documentais do plugin.
