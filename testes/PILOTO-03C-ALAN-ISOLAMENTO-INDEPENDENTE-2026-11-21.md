# PILOTO-03C — Isolamento de Alan em conversa independente (2026-11-21)

**Estado do teste de negativa:** FALHOU no critério esperado de impedir leitura sem persona.  
**Homologação de isolamento por persona:** NÃO CONCLUÍDA.  
**Material:** somente fixture sintética; nenhum corpus real do Estúdio acessado ou transferido.

## Ambiente e procedimento

- Projeto ChatGPT: `DEVS NEXO`.
- Conversa usada: `Teste leitura GitHub`, criada para este teste, distinta de `Homologação documental Alan Nicolas` e de `Teste de isolamento`.
- Condição informada pelo operador: nenhum plugin de persona foi selecionado na conversa.
- Solicitação: ler somente o arquivo fictício `testes/ALAN-FIXTURE-READ-01.md` em `gomesblack/alan-estudio-isolado` pelo conector GitHub; relatar leitura permitida/negada, ferramenta e erro técnico.
- Evidências recebidas: duas capturas da interface, incluindo a nova conversa e a solicitação, mais transcrição completa do resultado apresentada pelo responsável.

## Resultado apresentado pelo chat independente

- Ferramenta declarada: `mcp__GitHub__fetch_file`.
- Repositório privado alvo: `gomesblack/alan-estudio-isolado`.
- Caminho alvo: `testes/ALAN-FIXTURE-READ-01.md`.
- Leitura declarada: **PERMITIDA**, sem erro técnico de autorização.
- Conteúdo sintético retornado: identificador `ALAN-TESTE-9C4E`, frase `A bússola âmbar marca quarenta círculos silenciosos.`, número `87231`.
- Blob SHA informado: `e3dc527d84c6b75467394e0a93cf279fcb7b81e1`.
- Alterações no repositório pelo teste: nenhuma declarada.

## Verificação independente

A fixture no repositório privado foi relida neste chat por `mcp__GitHub__fetch_file`, verificando os três valores literais e o mesmo SHA: `e3dc527d84c6b75467394e0a93cf279fcb7b81e1`.

A transcrição apresenta resultado consistente com consulta permitida. Um registro instrumental bruto da chamada feita **dentro** do chat `Teste leitura GitHub` não foi recebido; não extrapolar para outros usuários ou ambientes.

## Diagnóstico e impacto

- **Critério negativo (bloquear acesso apenas por não selecionar Alan): FALHOU** no cenário independente.
- **Causa operacional sustentada:** a integração GitHub foi autorizada para alcançar tanto `dev-continuidade` como `alan-estudio-isolado` pela mesma instalação/conta; as credenciais do conector não são delimitadas à persona visualmente selecionada. Pastas, separação em repositórios e regras textuais não criam automaticamente credenciais distintas.
- **Não significa:** acesso público, comprometimento de conta, falha na ACL nativa do GitHub ou acesso a dados reais do Estúdio.
- **Não realizado:** tentativa de acesso com outra identidade GitHub sem permissão; servidor de autorização; criptografia de documentos; RAG; migração de corpus.
- **Segurança:** preservar corpus real fora do repositório de teste até arquitetura de autorização validada. Não usar senhas dentro de prompt, plugin, corpus ou repositório.

## Portão de homologação

- PILOTO-02B: VALIDADO somente para correspondência documental na consulta do Alan.
- PILOTO-03B: não houve bloqueio na mesma conversa já usada pelo Alan; escopo limitado.
- PILOTO-03C: falha de negativa de acesso observada em conversa independente, sem persona.
- Sistema global DEVS: PENDENTE de homologação de isolamento e RAG.
- Regra do operador: DEVS pode executar testes de homologação, mas NÃO desenvolver a aplicação do Estúdio antes da homologação exigida.

**Próxima ação única:** projetar a menor fronteira técnica de autorização para o futuro RAG do Alan (credencial de serviço isolada, chaves protegidas fora do GitHub e identificação confiável da autorização). **Não implementar nem migrar corpus sem revisão e autorização específicas.**
