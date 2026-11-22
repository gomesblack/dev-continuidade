# Padrão transversal de interface e instruções — legibilidade e cópia — v1.0

**Data da solicitação:** 22/11/2026
**Solicitante:** responsável pelo DEVS e pelo Corvalume Studios.
**Status:** REQUISITO DOCUMENTADO; aplicação operacional comprovada apenas quando observada em cada interface/chat. Não equivale a configuração global do ChatGPT e não altera automaticamente outros projetos/plugins.

## Pedido expresso do responsável

O responsável solicitou **letras maiores** nas respostas de orientação, sobretudo no bloco **PRÓXIMA AÇÃO**, porque o texto pequeno dificulta a leitura. Ao entregar texto pronto para copiar (nomes, títulos, descrições, comandos, valores de configuração, caminhos e mensagens), fornecer **controle de cópia de um clique**, em vez de exigir seleção manual. Esse comportamento deve ser usado como **padrão transversal em futuros atendimentos técnicos DEVS, Discord, MCP, GitHub e Estúdio**, respeitando limitações da interface e instruções superiores.

## Requisitos verificáveis de apresentação

1. **Legibilidade:** dar destaque tipográfico às próximas ações, com título claramente visível, texto simples e frases curtas; preferir componentes com fonte maior nas orientações cruciais quando disponíveis. Evitar conteúdo importante em legendas pequenas. Não usar fontes instaláveis ou alterações externas não autorizadas.
2. **Ação por vez:** uma ação/um comando por rodada no terminal Ubuntu, com finalidade, caminho, leitura/modificação, risco e critério de verificação; esperar retorno antes de outra ação.
3. **Copiar sem selecionar:** quando entregar valores para preenchimento, fornecer botão/controle real **Copiar** ligado ao texto exato ou bloco de código com ação nativa de cópia. Não exibir botão decorativo que não funcione. Se a interface não oferecer controle de cópia, explicar a limitação e fornecer conteúdo em bloco copiável.
4. **Ctrl+V:** quando um comando de Ubuntu produzir saída, se `xclip` já existir, copiar saída **resumida e sem segredos** com `xclip -selection clipboard`; responsável retorna ao chat e cola com **Ctrl+V**. Se não houver `xclip`, usar seleção/cópia pelo menu de contexto, sem instalar componente sem autorização.
5. **Capturas/segredos:** pedir capturas de tela que não mostrem senhas, tokens, client secrets ou códigos privados. Evitar instruções acumuladas e mudanças de segurança não analisadas.
6. **Validação:** observar se o botão copia efetivamente, se o comando copia resultado e se títulos são legíveis na interface real; não declarar que todas as interfaces foram alteradas por este registro.
7. **Fronteira da persistência:** este documento é referência de continuidade para leitura pelos próximos atendimentos que consultarem o repositório. Não há autoridade para mudar fontes do sistema, preferência global do navegador, configuração global de todas as conversas ChatGPT ou texto documental dos plugins de persona automaticamente. Para ampliações, solicitar configurações compatíveis explicitamente.

## Contexto do pedido

No Discord Developer Portal, durante a autorização do aplicativo `Corvo Guardião` (ID `1573911237044207646`), o responsável apresentou tela OAuth que oferecia permissão para criar comandos e enviar DMs. O uso efetivo do bot e a proteção MCP ainda NÃO foram homologados. A próxima orientação deve ser enfatizada visualmente e mencionar que a captura mostra fluxo de **instalação na conta do usuário**, não prova de instalação em servidor.

## Continuidade

Ler este padrão junto ao `INDICE.md`, ao estado principal e ao registro atual do PILOTO-03C. Aplicar daqui em diante onde houver suporte de interface; não modificar o Estúdio nem dar como concluída autorização Discord ou isolamento por persona.
