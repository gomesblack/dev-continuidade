# Corvo Guardião — avaliação de hospedagem 24h, sem implementação
Data: 2026-11-22
**Estado:** ANÁLISE DOCUMENTAL; escolha final/conta/hospedagem/implantação ainda NÃO autorizadas ou verificadas.
**Demanda:** bot de autorização Discord disponível mesmo com o Ubuntu desligado, menor custo justificável, segurança sem dependência do Estúdio.

## Diagnóstico

- Bot Discord criado e autorizado na conta: **Corvo Guardião**, aplicação `1573911237044207646`. Capturas demonstram o fluxo OAuth na conta e configuração do aplicativo, não a presença de código online, envio de DM, botão ou serviço.
- Node v24.21.0, npm, Python e xclip presentes no Ubuntu. A pasta `/home/gomes/Documentos/ChatGPT/dev` existe mas não tem subpastas diretas nem manifestos de aplicativo na raiz; não presumir que está vazia.
- Instalação GitHub compartilhada `184241271` restringida a `gomesblack/dev-continuidade` e verificada com leitura positiva do índice e negativa (HTTP 404) da fixture Alan. **Isolamento do corpus Alan por persona NÃO homologado.**
- Projeto DEVS é ambiente de consultoria e continuidade. Não alterar o código do Estúdio nem colocar corpus operacional no repositório de continuidade. Desenho de um serviço autorizado fora do Estúdio é uma integração futura específica, não reinicialização do Estúdio.

## Opções estudadas (preços em USD; consultar termos atuais antes de contratar)

| Provedor | Condição/custo | Adequação | Fonte |
| --- | --- | --- | --- |
| Cloudflare Workers + D1 | Workers Free: 100.000 requisições/dia, 10 ms CPU/req, gratuito nas cotas; D1 Free: 5 milhões de linhas lidas/dia, 100 mil escritas/dia, 5 GB armazenamento, 10 DBs. Limites atingidos ocasionam falhas, não garantia de 100% uptime. | RECOMENDADO **como piloto HTTP sem processo WebSocket persistente**, sujeito a teste de tempo CPU, assinaturas e restrições de uso. | https://developers.cloudflare.com/workers/platform/limits/ ; https://developers.cloudflare.com/workers/platform/pricing/ ; https://developers.cloudflare.com/d1/platform/pricing/ |
| Railway Hobby | US$5/mês de custo mínimo, com recursos incluídos e cobrança de excedentes; indicado para serviço always-on. O plano Free pode dormir. | Alternativa paga se precisar de processo Node/Gateway continuamente ativo ou limites Cloudflare não servirem. | https://docs.railway.com/pricing |
| Render Free | Suspende após 15 minutos sem tráfego, retorno pode levar ~1 min; filesystem efêmero. | NÃO RECOMENDADO para callback Discord cujo prazo inicial é 3 s. | https://render.com/docs/free |
| Render pago | Serviços a partir de US$7/mês sem suspensão por ociosidade. | Alternativa paga caso a arquitetura precise de runtime sempre ligado. | https://render.com/hosting/docker |

**Nota temporal:** valores pesquisados em 2026-11-22; sujeitos a alteração. A solução serverless responderá mediante eventos; **não garante indicador verde "online" no Discord**, já que não manterá Gateway WebSocket conectado. Disponível 24h ≠ SLA de uptime integral.

## Desenho mínimo recomendado para validação futura

`DEVS/cliente autenticado -> serviço HTTPS de autorização com ACL e credenciais separadas -> cria pedido restrito -> D1 (PENDENTE) -> envia DM com Aprovar/Negar via API Discord -> Discord entrega clique HTTPS com assinatura -> valida assinatura, Discord user ID allowlist, expiração, ação/recurso/solicitante, estado atômico (uso único) -> D1 (APROVADO/NEGADO + auditoria) -> serviço limitado libera somente o recurso autorizado.`

Controles exigidos:
1. Um endpoint público HTTPS acessível continuamente, com autenticação da origem das solicitações **antes** de enviar DM; não expor endpoint de criação como livre para qualquer pessoa.
2. Validar `X-Signature-Ed25519` e `X-Signature-Timestamp` sobre o corpo bruto, reconhecer PING, rejeitar assinatura inválida. Discord exige resposta inicial em até 3 segundos; operação longa fica para processamento posterior com resposta apropriada. Fonte: https://github.com/discord/discord-api-docs/blob/main/developers/interactions/overview.mdx ; https://github.com/discord/discord-api-docs/blob/main/developers/interactions/receiving-and-responding.mdx.
3. Vincular somente conta Discord autorizada por identificador imutável, não nome exibido; registrar identificador em configuração privada depois de comprovação legítima, não por suposição.
4. Aprovação contextual (recurso, ação, origem autenticada, justificativa), nonce único, expiração curta, replay negado, revogação e auditoria persistente; negar se D1/Discord falhar.
5. Segredos do bot/GitHub apenas em armazenamento seguro do provedor, não em texto de prompt, GitHub, logs, scripts de terminal copiados ou screenshots. Secret nativo do Cloudflare Workers: https://developers.cloudflare.com/workers/configuration/secrets/.
6. **GitHub com credenciais separadas:** manter instalação ChatGPT compartilhada restrita a continuidade; o serviço de leitura restrita do Alan deverá receber credencial mínima só para recurso/repos de Alan, nunca reabrir o repositório Alan na instalação compartilhada. Revalidar negativas depois de integração.
7. Testes obrigatórios antes de operar: PING válido; assinatura inválida negada; DM recebida apenas pelo operador; aprovação correta; recusa; vencimento; replay; concorrência; falha de D1; acesso permitido autorizado e acesso negado sem autorização; conferência de logs sem dados privados; CPU real dentro do Free; conexão independente do computador Ubuntu; restore/redeploy.

**Limitação decisiva do requisito PILOTO-03C:** seleção visual da persona no ChatGPT **não é credencial criptográfica confiável disponível ao serviço**. Discord confirma decisão do operador, mas não prova automaticamente qual plugin de persona está selecionado. O aceite possível exige outro mecanismo de identificação/autorização tecnicamente confiável (por exemplo usuário OAuth vinculado à ação aprovada); não prometer isolamento *por persona* na conexão até isso existir e ser demonstrado.

## Portão de decisão

**PREPARADO:** avaliação de hospedagem e riscos.
**NÃO INSTALADO:** Cloudflare Worker, D1, bot runtime, endpoint HTTPS, vínculo de Discord e GitHub credenciais de serviço.
**NÃO VALIDADO:** comandos/DMs/botões, identidade/autorização, performance, disponibilidade remota 24h.
**PRÓXIMA AÇÃO ÚNICA:** operador confirmar se já possui conta Cloudflare (sem fornecer senha, API key ou token). Se sim, validar acesso ao painel e cotas do plano antes de propor mudança; se não, orientar criação gratuita como etapa separada, sem contratar serviço pago.
