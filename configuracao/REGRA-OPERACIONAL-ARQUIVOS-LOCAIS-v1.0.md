# Regra operacional transversal — arquivos locais, Downloads e descarte controlado — v1.0

**Data:** 22/11/2026
**Autoridade de decisão:** responsável pelo DEVS e pelo Corvalume Studios
**Status:** DECISÃO APROVADA E DOCUMENTADA. Aplicação efetiva de cada operação deve ser comprovada separadamente; este arquivo não altera automaticamente permissões, sistemas, plugins nem diretórios.

## Decisão expressa do operador

**Downloads não é repositório de trabalho nem destino definitivo.** Arquivos baixados para instalação ou teste devem ser tratados como **temporários**. Todo arquivo validado deve ficar **no diretório correto de sua aplicação/atividade**, organizado e com permissões adequadas. Arquivos de teste que forem **reprovados ou definitivamente descartados** não devem permanecer no computador como resíduos. O responsável quer manter Downloads limpa, inclusive retirando de lá os artefatos criados neste trabalho após sua destinação ou descarte seguro.

A regra deve orientar **todas as aplicações futuras** conduzidas pelo DEVS, incluindo o Corvo Guardião e futuras integrações com o Estúdio; jamais usar a política para mover ou apagar dados do Estúdio sem diagnóstico e autorização própria.

## Fechamento de cada download solicitado pelo DEVS

Para cada arquivo que o DEVS pedir ao operador que baixe, informar o destino definitivo ao entregar o download. Instalar ou organizar o conteúdo nesse destino, conferir sua integridade e homologar o comportamento previsto. Após a homologação, concluir a mesma atividade excluindo a cópia temporária exata de Downloads. O operador já autorizou essa exclusão pontual. Conferir o caminho e a identidade do temporário antes de excluir e verificar depois que o temporário saiu e o conteúdo definitivo continua íntegro. Para ZIPs, conferir o pacote de origem e os arquivos instalados correspondentes. Enquanto faltar comprovação, manter a limpeza como PENDENTE. No Ubuntu do operador, conduzir a execução por terminal e conferir a saída.

## Procedimento obrigatório, por artefato

1. **Classificar o arquivo antes de agir**: temporário recebido, fonte necessária, teste em avaliação, teste reprovado/descartado, aprovado/validado, produção, corpus ou backup. Arquivo apenas PREPARADO não é VALIDADO; não confundir teste sintético com validação real.
2. **Identificar origem, destino e proprietário**: indicar o caminho exato do arquivo e o diretório definitivo da atividade. Verificar existência, nome, tipo, propriedade/permissões, integridade (SHA-256 quando aplicável), dependências, impacto e rollback. Reaproveitar diretórios existentes quando fizer sentido.
3. **Consolidar arquivos validados**: copiar ou mover para diretório de instalação/dados/documentação correspondente, com permissão mínima; executar verificação de integridade e teste de aceitação apropriado. Evitar duplicatas sem finalidade. Registro de continuidade no GitHub não equivale a instalação no Ubuntu.
4. **Limpar Downloads após comprovação**: remover **somente o(s) arquivo(s) temporário(s) explicitamente identificados**, depois de verificar que a cópia definitiva está íntegra ou de que a peça não é mais necessária. Não apagar o original de Downloads antes de comprovar o destino; não usar `rm -rf ~/Downloads` nem limpeza genérica por padrão/extensão.
5. **Testes reprovados ou abandonados**: documentar o resultado/causa e preservar evidências mínimas em local correto, sem segredos; examinar dependências e a necessidade de recuperação. Em seguida, solicitar/confirmar autorização para exclusão exata e **verificar que os arquivos rejeitados foram de fato retirados**. Não destruir dados ainda em avaliação ou que sejam necessários à investigação.
6. **Proteções especiais**: nenhuma exclusão/movimentação em massa de corpus, datasets, PixAI, backups, bancos, projetos, arquivos de produção, credenciais ou conteúdos do Estúdio sem inspeção, avaliação de impacto, aprovação e recuperação; não alterar serviços ativos incidentalmente.
7. **Um comando Ubuntu por rodada**: explicar finalidade, caminhos, leitura/escrita, impacto e riscos antes do comando; aguardar saída. Quando `xclip` estiver disponível, copiar saída resumida e sem segredos para envio por **Ctrl+V**. Não pedir senhas nem tokens no chat.
8. **Prova de conclusão**: registrar destino definitivo, verificação de hash/permissões, status real, remoção comprovada do temporário, alterações feitas, riscos e pendências. Nunca dizer “excluído”, “instalado” ou “validado” sem resultado observado.

## Aplicação imediata — Corvo Guardião, PILOTO-03C

- Diretório destinado ao serviço: `$HOME/.local/share/corvo-guardiao`. O operador apresentou evidência de criação com permissão `700`.
- ZIP de transporte `$HOME/Downloads/corvo-guardiao-pacote.zip`: download confirmado por captura do navegador; **ainda é temporário** e deve sair de Downloads **somente depois** de verificar conteúdo/hash e instalar a versão correta no destino, ou confirmar descarte sem prejuízo.
- Script `corvo-guardiao.mjs`: preparado e testado de forma sintética fora do Ubuntu; **ainda não comprovadamente instalado nem validado operacionalmente**; não classificá-lo como aprovado para produção.
- SHA-256 do ZIP anotado no histórico: `92c1d9957f5352f6a5e72e2179b721d4632d0eb966519f2ee5d9365d5d75e5a4`. SHA-256 do script: `28de4f72cf3e779a508d1db318faf68bcf481c70c86a09f6ef2f0b00ffbae712`. **Conferir em máquina do operador antes de confiar nos arquivos.**
- **Próxima ação única:** executar verificação somente de leitura do ZIP baixado (existência, integridade e lista de entradas), com saída curta e xclip para Ctrl+V. Depois decidir instalação ou descarte e limpeza pontual do ZIP. Não excluir nada nesta rodada.

## Alcance da palavra “universal”

Esta é uma **regra transversal de operação documentada na continuidade DEVS**. Todos os atendimentos que consultarem esta política devem aplicá-la; ela não instala regras automaticamente no sistema operacional, em todos os outros projetos ou em plugins desconectados. A aplicação prática deve ocorrer em cada fluxo técnico autorizado e verificado.
