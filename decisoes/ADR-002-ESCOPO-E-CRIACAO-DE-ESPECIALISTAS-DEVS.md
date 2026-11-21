# ADR-002 — Especialistas do Estúdio versus especialistas próprios do DEVS

**Data:** 2026-11-21  
**Estado:** decisão expressa do responsável; implementação futura condicionada a autorização e evidências.

## Contexto

O responsável esclareceu que **Mabel Cristina Dias e Willian são especialistas do projeto GPT Estúdio**, não participantes do conjunto de personas do DEVS. O Estúdio os utiliza inicialmente por suas competências acadêmicas e técnicas, para orientar atividades específicas da aplicação; no futuro, o responsável pretende substituí-los gradualmente por especialistas mais adequados a cada cenário operacional, segundo avaliação própria do Estúdio.

O DEVS NEXO é um projeto ChatGPT distinto, consultivo, com memória restrita ao próprio projeto, instruções v3.6, NEXO MÉTODOS v1.2.1 e continuidade privada em `gomesblack/dev-continuidade`.

## Decisão

1. **Não incorporar Mabel e Willian ao DEVS, à sua bateria de testes de personas ou à sua biblioteca.** Não presumir acesso, replicação de corpus ou identidade.
2. Os testes já realizados com `Alan Nicolas fechado` no DEVS são **evidência delimitada àquele plugin explicitamente invocado**; não autorizam que DEVS controle Alan operacional nem importem outros especialistas do Estúdio.
3. **Especialistas futuros do DEVS serão próprios, selecionados por lacunas comprovadas na capacidade consultiva** (ex.: engenharia de software, arquitetura, segurança, integração, verificação). A proposta de criação deve demonstrar necessidade concreta, missão e limites, documentação com proveniência, autorização de uso, corpus isolado, identidade/método, competências técnicas e critérios de avaliação que evitem respostas genéricas.
4. O DEVS poderá **projetar, preparar e criar plugins privados** quando isso for expressamente solicitado e houver ferramentas/permissões compatíveis. **Não há autocriação ou instalação automática por intenção, memória, instruções ou novos documentos.**
5. A evolução por novas divulgações e versões será tratada como atualização documentada de conhecimento e evidências (data, versão, fonte, autoria, licença), com testes de regressão de identidade, método, qualidade e segurança antes da promoção. Não fundir a identidade entre corpus e fontes externas.
6. DEVS segue separado do runtime, repositório operacional, configurações e permissões do Estúdio. A eventual substituição de especialistas do Estúdio será decidida e implementada no projeto GPT Estúdio, por Alan operacional após autorização.

## Consequências para a bateria NEXO

- Suspender sugestões de teste envolvendo Mabel ou Willian **dentro do DEVS**.
- Prosseguir com testes do projeto e de suas skills; depois validar mecanismos de ativação e atribuição somente com personas **explicitamente autorizadas e invocadas neste projeto**.
- Um teste comportamental de negativa de acesso não demonstra ACL real entre bibliotecas; avaliar isolamento técnico apenas em ambientes que ofereçam fronteiras de permissão auditáveis.
- Manter PDFs âncora no escopo autorizado da persona titular e fora do GitHub geral do DEVS; não remover originais sem destino validado.

## Critérios para aceitar um novo especialista DEVS

Necessidade técnica identificada; corpus de origem legítima, verificável e isolado; identidade e método documentados; contrato de ações/limites; testes comparativos contra resposta genérica; atualização versionada; avaliação independente; aprovação do responsável antes de criação, vinculação e uso.

## Próxima ação

**Continuar a validação das oito skills do NEXO MÉTODOS, sem importar personas do Estúdio.**
