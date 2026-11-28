# COR-MAIL-01 — ESTADO PRINCIPAL DE CONTINUIDADE

## CHECKPOINT ATUAL — B1/B3 ACEITOS NA BANCADA / B4 PENDENTE — 28/11/2026

**Baseline anterior deste arquivo:** blob `cff7df8cb3a75d798fe4b744552e34e09d97a51f`. **Aceite da coordenação Chat 1:** entrega do Chat 4 `753966957c38adb88b89777903b881da5788f50f`, blob `bb53f309fc0ddd194013f16075056e96bc8d506e`, relida no commit e main com igualdade integral; mandato `bf0cdff266ab871429c7e8f5e2138d49bfa14d0e`. **B1 e B3 VALIDADOS NA BANCADA; atividade delimitada CONCLUÍDA; autorização de execução B1/B3 consumida.** 8/8 critérios do mandato atendidos no alcance declarado, 25/25 cenários pós-correção (5 comparativo, 13 regressão, 7 fluxos), cinco casos baseline separados. Produção NÃO HOMOLOGADA, nenhum patch promovido. Originais pertinentes e evidências preservados conforme relatório; rollback de bytes e reaplicação comprovados na bancada, não recuperação de dados. Evidência operacional fornecida pelo operador e documentada pelo Chat 4; coordenação não repetiu testes nem executou Ubuntu. Candidato local em ~/.local/state/corvo-devs-labs/COR-MAIL-B1-B3-01/work, diferente do Patch 07 histórico, cuja disponibilidade/compatibilidade/instalação não foram comprovadas. Não promover automaticamente.

**Avaliação da entrega:** os dois módulos corrigidos na cópia foram mail-trusted-host.mjs (registro privado WeakMap para host legítimo e objeto conexão) e mail-durable.mjs (vínculo obrigatório, fence default true, retorno estritamente true, revalidação síncrona em BEGIN IMMEDIATE). Hashes do candidato e das provas constam na entrega Chat 4; não duplicar código operacional. Baseline reproduziu divergência B1 e ausência B3; comparativo confirmou quatro negativas e positivo; regressão distinguiu mesma localização SQLite de mesma conexão, clone/configuração inválida, falhas de fence injetadas em derivado de teste com serviço durável de bytes idênticos e revogação efetivamente commitada antes da transação; fluxos send/reply/forward com testemunha independente, cinco negativos de fluxos preservaram cinco tabelas protegidas; auditoria MAIL_OPERATION_REJECTED observada em cinco negativos de fluxos e duas negativas de regressão. Rollback/reaplicação 4/4, work permaneceu corrigido. Critério 7 aceito no escopo declarado: os três fluxos exercitados, composição/consumidores HTTP e payload apenas inspeção estática não recursiva. Não alegar auditoria universal, concorrência produtiva, proteção de runtime comprometido/mesmo UID adversarial, execução dinâmica HTTP/payload, compatibilidade de consumidores não inventariados, migração/restart/commit incerto ou restauração de dados. A decisão de manter guarda e não promover candidato é obrigatória; autorização de bancada encerrada.

**Próxima prioridade escolhida pela coordenação: B4 — contrato de consentimento e revogação do outorgante.** B4 permanece PENDENTE de decisão/implementação/validação; não é liberado operacionalmente. Motivo: a revogação de autorização testada em B1/B3 não define a validade dos consentimentos derivados quando seu outorgante perde autoridade ou é desativado. Resolver primeiro a semântica no mesmo núcleo de política evita incorporar comportamento ambíguo em B2 (interfaces/assinatura individual) e em B5 (recuperação). B2 e B5 continuam pendentes e indispensáveis; B2 não depende necessariamente do transporte ChatGPT e não fica descartado; B5 não é substituído pelo rollback de bytes. **Próxima ação única:** responsável encaminhar ao Chat 3 parecer consultivo focalizado B4, reutilizando COR-MAIL-01/ESTADO, retomada de 22/11, pacote técnico Chat 3, entrega B1/B3 e contratos existentes. Delimitar semântica de consentimento, perda/revogação/desativação do outorgante, efeitos futuros, reativação/reconcessão, preservação de histórico, vínculo transacional e falha fechada; comparar alternativas de invalidação/suspensão e propor decisão proporcional, matriz de testes positivos/negativos e dependências mínimas, sem aprovar política por inferência. Identificar lacunas de código/contrato que exijam informação adicional, sem repetir estudos. Entrega para decisão do Chat 1 antes de qualquer mandato B4 ao Chat 4. Sem operação Ubuntu, implantação, alteração produtiva, abertura de SQLite produtivo, instalação, novas credenciais ou integração externa.

**Demais estados:** Desktop/Tunnel suspensos, G07/D05/D06/D07 não homologados, P2/V102-B parciais, F1/V102-C/P3–P4 bloqueados; H1–H7 não autorizados, M-C–M-H não liberadas em bloco. D01 e demais aceites delimitados preservados. Guarda MAIL_VERIFIED_AUTHORITY_REQUIRED permanece intocada; COR-MAIL produtivo bloqueado. Nenhum acesso Drive/corpus, alteração operacional ou novo ensaio nesta coordenação.

**Histórico abaixo preservado integralmente.** Estados e próximas ações anteriores referentes a B1/B3 são históricos; este adendo prevalece quanto à entrega e prioridade atual, sem alterar aceites alheios.

**Atualização:** 2026-11-22  
**Finalidade deste arquivo:** retomar a engenharia existente sem repetir diagnósticos já documentados.  
**Escopo deste repositório:** continuidade técnica do DEVS / NEXO; **não** é repositório do código executável do Estúdio.  
**Estado:** DOCUMENTADO / TESTADO PARCIALMENTE / NÃO HOMOLOGADO.  
**Origem desta atualização:** trechos de código e saídas apresentados pelo responsável nesta conversa, mais cinco pareceres documentais enviados em 22/11 (Alan, Frank, Alexandre Cury, Lamport e recuperação consolidada). Nenhum código do Ubuntu foi executado ou alterado nesta atualização.

## 1. Objetivo, fronteira e destino

- COR-MAIL-01 foi concebido como **correio interno entre identidades distintas de especialistas/executores**, com Entrada, Enviados, Arquivados, threads, autenticação Ed25519, ACLs, persistência, revogação e auditoria. O objetivo é que A envie consulta a B e leia a resposta, sem que o responsável transporte manualmente cada mensagem.
- **Aplicação-alvo existente:** `/home/gomes/Documentos/Estudio/app/driver`. Não criar aplicação paralela.
- **Duas trilhas diferentes:** (a) camada documental de conversas/índices entre sessões ChatGPT, cuja bilateralidade autenticada não foi demonstrada; (b) runtime local Ubuntu, cuja ativação produtiva está bloqueada. Não equiparar testes de agentes sintéticos a autenticação de plugins reais.
- O **Corvo Guardião/Discord** é uma possível interface de decisão humana para operações excepcionais, separada do correio interno. Não houve integração COR-MAIL ↔ Corvo homologada. O Discord não substitui Trusted Host, assinatura, ACL ou revogação.
- O trabalho prioritário já existente de **Discord ↔ Gateway Core / PILOTO-03C** continua registrado à parte; este checkpoint **não muda sua prioridade automaticamente**.

## 2. Evidência de código efetivamente apresentada na conversa

### Ponto de entrada `src/app.mjs`

Trechos apresentados pelo responsável:

- `createApp({dbPath=resolve(root,'data/estudio.sqlite'), port=4173, ollamaTransport, mailRuntime=null})`.
- Se `mailRuntime?.enabled === true`, chama `requireProductionMailAuthority()` **antes** de abrir o banco.
- `const mailHost = mailRuntime?.enabled === true ? (mailRuntime.createTrustedHost?.(db) ?? mailRuntime.trustedHost) : null;`
- Integra o host com `createDurableMailService({db,trustedHost:mailHost,requireEffectFence:true})`.
- No ponto de execução direta: `assertMailRuntimeAvailable(process.env.STUDIO_MAIL_ENABLED==='1'); const app=createApp();`.
- Portanto, com `STUDIO_MAIL_ENABLED=1` a barreira atual impede a inicialização; sem ela, a chamada direta `createApp()` não fornece `mailRuntime` e mantém o correio desligado. O uso opcional de `mailRuntime.trustedHost` não atesta ligação ao mesmo SQLite.

### `src/mail-production-authority.mjs`

Código apresentado pelo responsável:

```js
export function requireProductionMailAuthority() {
  throw new Error('MAIL_VERIFIED_AUTHORITY_REQUIRED');
}
```

É **bloqueio incondicional** do código exibido. Não remover nem trocar por stub sintético. Não há evidência de provedor produtivo configurado no ponto de entrada normal.

### `src/mail-trusted-host.mjs`

O trecho apresentado mostra `createSignedMailTrustedHost({db, clock=Date.now})`, que usa conexão `db` recebida, consulta versões de schema, chaves e sujeitos ativos, permissões e épocas de política; revalida identidade. Isso **não prova**, por si só, que todo consumidor produtivo compartilhe a mesma conexão ou que todas as operações tenham sido cobertas.

### `src/mail-durable.mjs`

A busca apresentada identificou: `createDurableMailService({ db, trustedHost, requireEffectFence=false } = {})`. Em `app.mjs`, o argumento é `true`. O contrato geral com default `false` conserva a preocupação B3; não concluir que uma chamada sem o argumento bypassa automaticamente a revalidação quando o host fornece `revalidateEffectLocked`.

### `CORMAIL-test-http-loopback-stage05.mjs`

Foram apresentadas **linhas 1–88**, permitindo classificação precisa:

- Linha 12: `new DatabaseSync(':memory:')`: banco efêmero, não persistente.
- Linhas 15–22: identidades **sintéticas** alice/bob/carol, chaves Ed25519 criadas no teste.
- Linhas 23–25: Trusted Host e serviço durável recebem **o mesmo objeto `db` nesse teste**.
- Linha 24: `requireEffectFence` não é especificado.
- Linhas 54–55: servidor HTTP em `127.0.0.1` com porta dinâmica.
- Linhas 57–84: **sete cenários definidos em código**, para envio assinado, Bob recebendo, Bob lendo thread, Carol negada, falta de assinatura negada, replay negado e corpo adulterado negado.
- **Não foi entregue log de execução desses sete cenários** nesta conversa. Não promovê-los a testes aprovados observados. Não comprovam reinício, persistência em disco, integração com executores reais nem autoridade produtiva.
- Linhas 86–88 apenas imprimiriam relatório e encerrariam servidor/DB se o script executasse.

### Buscas estáticas já apresentadas

Uma varredura em `src` encontrou `createApp`, `mailRuntime`, `STUDIO_MAIL_ENABLED`. Varredura mais ampla encontrou como composições do COR-MAIL `src/app.mjs` e `CORMAIL-test-http-loopback-stage05.mjs`. **Escopo limitado ao padrão e extensões da busca**; não afirmar inexistência universal de outros consumidores. Essas buscas **não precisam ser repetidas por rotina**, salvo alteração de código/escopo.

## 3. Histórico documental recebido de quatro especialistas

- **Alan / recuperação técnica:** código já desenvolvido; Patch 06 relatado como instalado, Patch 07 candidato preparado; ativação e autoridade produtiva não finalizadas.
- **Frank / avaliação de coordenação:** piloto Frank–Alexandre documentalmente positivo, mas não comprovou troca bilateral autenticada entre as respectivas sessões; instalação/rollback do Patch 07 não homologados.
- **Alexandre Cury / avaliação retrospectiva:** mensagem inicial do piloto foi inserida por Frank a partir de briefing atribuído a Alexandre; a sessão individual de Alexandre não comprovou envio ou recuperação da resposta.
- **Lamport / análise independente:** relatórios e testes sintéticos anteriores não provam autenticação de autores/sessões reais; B1 e B3 críticos e outras pendências exigem provas independentes.
- Esses pareceres **são evidências documentais daquilo que cada avaliação afirmou**, não logs de produção nem validação de estado atual no Ubuntu. Nenhuma comunicação espontânea entre plugins decorreu da disponibilização desses documentos.

## 4. Bloqueios de segurança históricos — estado ainda não homologado

| ID | Falha/risco | Situação sustentada |
|---|---|---|
| B1 (crítico) | Auth e writer poderiam consultar bancos/estados divergentes, permitindo efeito após revogação | Patch 07 candidato; Stage 05 compartilha `db`, mas produção não atestada |
| B2 (alto) | Interface web sem assinatura Ed25519 individual ponta a ponta | Pendente |
| B3 (crítico) | Default `requireEffectFence=false` aceita configuração em que a barreira não é obrigatória | `app.mjs` exige `true`; contrato geral e outros consumidores não homologados |
| B4 (alto) | Sem política final comprovada sobre consentimento quando outorgante é revogado/desativado | Pendente de política e implementação |
| B5 (alto) | Migração, backup, restauração, reinício e `MAIL_COMMIT_UNKNOWN` | Pendente de ensaio controlado |

**Patch 06:** instalado/testado parcialmente **segundo registros anteriores**; hashes atuais não conferidos.  
**Patch 07:** preparação e ensaios relatados, mas **não houve prova de instalação**. Precheck laboratorial em 11/11 recebeu NO-GO por falta de ambiente isolado apto. Não instalar automaticamente.  
**Etapa 3B-2 (17/11):** preparo da autoridade administrativa real/contrato de autenticação. Decisões documentais: custódia humana de Gomes, chave privada administrativa Ed25519 fora de navegador/código/plugins, fingerprint público confiável, sessão administrativa separada, preferência por SQLite dedicado ao correio. **Nenhuma dessas decisões equivale a autorização para gerar chave, alterar driver ou migrar banco.**

## 5. Critério de sucesso da aplicação

Só considerar COR-MAIL-01 **VALIDADO/HOMOLOGADO** após evidência reproduzível de:
1. Duas identidades executoras reais e diferentes, autenticadas com credenciais próprias.
2. Envio, listagem da caixa do destinatário, leitura, resposta na mesma thread e leitura da resposta pelo remetente.
3. Acesso cruzado não autorizado negado, revogação efetiva antes do efeito, proteção de replay/alteração, idempotência e trilha de auditoria.
4. Estado autoritativo transacional único para autenticação, autorização e efeito, persistência após reinício, recuperação/backup e tratamento seguro de commit incerto.
5. Autoridade produtiva com origem confiável, sem depender de credenciais de teste, identidades textuais de plugins ou permissões do operador.

## 6. Política de continuidade — evitar auditorias duplicadas

- Em novo chat: ler `INDICE.md` e **este arquivo antes de solicitar histórico novamente**. Tratar as observações acima como **base documental já examinada**, não como garantia de código inalterado.
- Distinguir: **COMPROVADO NO TRECHO / RELATADO EM DOCUMENTO / PENDENTE DE TESTE REAL**.
- Não repetir buscas ou pedir os mesmos trechos de `app.mjs`, `mail-production-authority.mjs` e Stage 05 sem razão objetiva (mudança, contradição ou prova faltante).
- Não acessar Google Drive. Não guardar no GitHub código integral do Estúdio, chaves, tokens, bancos, corpus, mensagens privadas nem logs sensíveis.
- Atualizações devem preservar histórico, apontar diferenças, registrar evidência, estado, riscos e **uma próxima ação**; nenhum commit notifica automaticamente Alan, Frank, Alexandre ou Lamport.

## 7. ONDE ESTAMOS / PRÓXIMA AÇÃO

**ONDE ESTAMOS:** arquitetura e contexto técnico recuperados; ativação produtiva bloqueada; COR-MAIL não homologado.  
**COMPROVADO PELO TEXTO APRESENTADO:** Stage 05 usa SQLite `:memory:` com conexão comum; produção invoca barreira incondicional; `app.mjs` usa `requireEffectFence:true`; `mail-durable.mjs` tem default `false` segundo busca.  
**PENDENTE:** confirmar o comportamento concreto do serviço durável em casos com/sem `revalidateEffectLocked`, depois confrontar com correções existentes, sem retomar todas as auditorias antigas.  
**PRÓXIMA AÇÃO ÚNICA (quando responsável pedir continuidade técnica):** ler **somente as linhas relevantes de `src/mail-durable.mjs`** para confrontar o contrato geral com as proteções já documentadas. Somente leitura no Ubuntu; um comando por rodada; aguardar saída. Não aplicar patch, não ativar produção e não gerar credenciais nessa etapa.

---
Este é um **registro de continuidade técnica**, não uma declaração de correção, instalação, validação, nem de integração automática dos plugins.
