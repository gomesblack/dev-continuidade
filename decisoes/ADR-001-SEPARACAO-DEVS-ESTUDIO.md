# ADR-001 — Separar orientação DEVS de execução Estúdio

**Data:** 2026-11-21
**Status:** decisão aceita na conversa; registro de continuidade do DEVS.

## Contexto

O Estúdio já é uma aplicação local existente em Ubuntu com módulos Node.js, integração piloto Ollama e mecanismos de autorização e persistência, conforme evidências previamente compartilhadas pelo responsável. DEVS é um projeto ChatGPT consultivo; Alan atua no contexto separado do projeto GPT Estúdio. Permissões, arquivos e contextos não são automaticamente compartilhados.

## Decisão

Manter DEVS fora do runtime do Estúdio. O DEVS pesquisa, compara estratégias, diagnostica com base em evidências, propõe critérios de aceite, orienta o responsável e registra sua própria continuidade. O responsável encaminha ao Alan os pacotes de orientação pertinentes. Alan verifica o estado atual da aplicação e conduz somente mudanças autorizadas.

O repositório privado `gomesblack/dev-continuidade` destina-se exclusivamente a decisões, pesquisas e registros de orientação do DEVS; não deve receber código, banco de dados, registros operacionais ou documentação interna do Estúdio.

O DEVS não acessa Google Drive, inclusive por conectores e navegação. A eventual estratégia GitHub do Estúdio é assunto independente, sob avaliação e execução do Alan, mediante autorização.

## Consequências

- Evita misturar estados, permissões e responsabilidades.
- Mantém a implementação em seu ambiente correto.
- Exige encaminhamento explícito de orientações e devolução de evidências; nenhum commit notifica automaticamente outros projetos ou personas.
- Skills de método, quando instaladas e selecionadas pela plataforma, não equivalem à operação real no Ubuntu.
- Os componentes NEXO não substituem a identidade de uma persona documental efetivamente invocada.

## Critério de revisão

Reavaliar somente com necessidade concreta, autorização específica, mecanismos de acesso suportados, análise de segurança e benefício verificável.
