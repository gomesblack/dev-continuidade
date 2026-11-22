# PILOTO-03C — Contrato preliminar do Gateway MCP (v0.1)

**Estado:** PREPARADO — proposta técnica; nenhum Gateway implementado ou conectado.  
**Data:** 2026-11-22.  
**Operador decide e autoriza mudanças.** DEVS apenas analisa nesta etapa.

## 1. Diagnóstico sustentado por evidências

- Instalação GitHub 184241271 lista somente gomesblack/dev-continuidade. Uma tentativa de leitura de gomesblack/alan-estudio-isolado retornou HTTP 404. Isso limita a instalação, mas **não comprova autorização por persona**.
- O Corvo Guardião instalado no Ubuntu autentica no Discord, entrega DMs, processa botões de teste, rejeita pedidos vencidos e grava decisões simuladas em SQLite; persistência após reinício validada. Nenhuma autorização GitHub/MCP real foi exercida.
- O plugin GitHub compartilhado pode operar diretamente nos repositórios que a instalação alcança; o bot Discord não intercepta essas chamadas. Se o mesmo recurso for acessível por plugin direto e pelo Gateway, a autorização será contornável.
- Nome, instrução ou seleção da persona no ChatGPT não são comprovante de autenticação técnica.

## 2. Fronteira obrigatória

ChatGPT/cliente MCP -> Gateway autenticado -> pedido durável -> DM Discord Aprovar/Negar -> Gateway valida decisão -> GitHub

- Excluir recursos protegidos de outras instalações e conectores diretos antes de afirmar isolamento. Não remover atualmente nenhuma instalação.
- Guardar credencial GitHub de privilégio mínimo **somente** no Gateway, isolada dos plugins de persona, do repositório de continuidade e do chat.
- Negar na ausência de identidade autenticada, política válida, aprovação humana aplicável, comunicação disponível ou operação exatamente correspondente à solicitação.
- O Discord é o canal de autorização humana, não autenticação automática da persona; o executor precisa de autenticação técnica adicional.

## 3. Contrato de ferramentas propostas

**request_access:** cliente informa operação entre read_file/write_file, repositório allowlisted, caminho canônico, referência ou commit fixado, justificativa, pré-condição de SHA em escrita. Gateway extrai subject, issuer, audience e scopes do OAuth verificado (não de argumentos autoafirmados), congela ação/recurso, gera request_id aleatório, registra nonce/hash/prazo, solicita aprovação privada e devolve somente PENDING ou DENIED.

**discord_decide:** evento interno do bot, não ferramenta pública MCP. Servidor verifica ID Discord do operador, ID do pedido, nonce, prazo, integridade e estado único. Registra APPROVED ou DENIED via transição atômica; não disponibiliza token GitHub ao Discord.

**execute_approved:** cliente informa request_id; Gateway verifica novamente identidade do solicitante, política, escopo, operação congelada, estado aprovado, prazo e pré-condições. Transição atômica APPROVED -> EXECUTING impede replay. Executa exatamente a operação autorizada no GitHub e registra resultado final. Erro incerto após possível escrita no GitHub => UNKNOWN, exigindo conciliação antes de tentar novamente.

**get_request_status:** somente solicitante autenticado pode consultar seu próprio pedido, sem segredos ou conteúdo de outro executor. Não oferecer ferramenta livre que leia repositório fora do fluxo.

## 4. Requisitos de segurança e aceite

- OAuth 2.1 authorization-code + PKCE; verificar assinatura, iss, aud, exp, scopes, revogação/política. OAuth autentica usuário/conexão, não automaticamente a persona selecionada.
- Allowlist exata de repo/operação/caminho e commit SHA ou precondição esperada; negar traversal, curingas e alvos alterados após aprovação. Nunca autorizar uma ação diferente da aprovada.
- Auditar solicitação, decisão, execução GitHub e resultado sem registrar tokens ou corpus. Persistência e reconciliação após reinício.
- Testar ALLOW; DENY; expiração; replay; duas decisões concorrentes; executor errado; recurso/ação/commit alterados; OAuth revogado; indisponibilidade do Gateway; acesso direto ao GitHub NEGADO; reinício e falha parcial.
- O protótipo mantém pendências expiradas como PENDING; definir futura política de limpeza mantendo auditoria. Não alterar SQLite atualmente.

## 5. Meios suportados pelo ChatGPT — documentação OpenAI

1. Plugin de MCP personalizado com URL HTTPS remota, autenticação OAuth, ferramentas read/write. Fonte: https://developers.openai.com/api/docs/guides/custom-mcp-server
2. Secure MCP Tunnel para MCP privado no Ubuntu sem porta pública. Exige serviço, tunnel-client e rede disponíveis quando Ubuntu ligado; disponibilização depende das permissões do workspace/Platform e de associação do túnel. Fonte: https://developers.openai.com/api/docs/guides/secure-mcp-tunnels
3. Servidor MCP remoto sob HTTPS com autenticação OAuth para operação independente do Ubuntu. Fonte: https://developers.openai.com/plugins/build/auth

**Não verificado:** disponibilidade da opção Tunnel na conta concreta do operador, existência de OAuth/servidor próprio, capacidade real de emitir identidade de executor/persona específica ou disponibilidade 24h. Não assumir integração já instalada.

## 6. Próxima ação única

No ChatGPT web, verificar visualmente em Plugins > + > Add custom MCP server se aparece opção Tunnel (sem criar servidor, fornecer credenciais ou instalar). Reportar captura ou texto. Em seguida decidir a arquitetura mínima sob autorização explícita.
