# DEVS NEXO — Estado principal de continuidade

**Registro inicial:** 2026-11-21
**Estado:** documentação inicial SALVA E RELIDA no GitHub privado; pacote NEXO PREPARADO; plugin NÃO INSTALADO; ativação real NÃO VALIDADA.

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

## Limites e riscos

- Não acessar Google Drive por meio algum.
- Não armazenar tokens, credenciais, bancos, logs privados, corpus ou conteúdo operacional do Estúdio.
- Não iniciar servidor, modificar arquivos locais nem abrir SQLite sujeito a migração sem análise e autorização.
- Registros históricos não comprovam automaticamente estado atual.
- Não presumir comunicação automática entre DEVS, Alan e plugins de persona.
- Nunca afirmar instalação, validação ou conclusão sem evidência do comportamento real.

## Pendências

1. Revisar e aprovar o texto final das instruções DEVS v3.2 antes de alterar a configuração atual.
2. Avaliar instalação privada do plugin de skills NEXO após aprovação.
3. Executar a bateria real de 48 cenários (positivos, negativos e de conflitos), registrar resultados e corrigir divergências.
4. Elaborar pacotes consultivos para Alan somente quando houver frente específica autorizada.

## Próxima ação única

**Aplicar e conferir as instruções corrigidas DEVS v3.6 nas Configurações do projeto, antes de fazer alterações nas Fontes ou avançar com testes reais.**

## Histórico

- 2026-11-21 — Correção do operador: PDFs âncora pertencem à área isolada da persona específica; índice geral desativado, contrato v3.6 preparado e plugin NEXO v1.2 atualizado; nenhuma exclusão ou transferência de PDFs.

- 2026-11-21 — Entrega DEVS NEXO v1.1 preparada, plugin privado criado e arquivos consultivos versionados; conexão ao projeto, arquivamento binário dos PDFs e testes reais permanecem pendentes.

- 2026-11-21 — Responsável confirmou a ordem: finalizar DEVS primeiro; somente após validação abrir novo chat em GPT Estúdio para o Alan retomar seu próprio histórico, sem cruzar repositórios ou execução.

- 2026-11-21 — Pacote inicial de continuidade preparado sem gravação remota.
- 2026-11-21 — Repositório privado criado pelo responsável e acesso de leitura/gravação confirmado pelo conector.
- 2026-11-21 — `INDICE.md`, este estado e a ADR-001 gravados no repositório privado e relidos pelo conector; conteúdo conferido. Nenhum arquivo do Estúdio alterado.
