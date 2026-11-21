# Protocolo de retomada — DEVS NEXO v1.0

**Data:** 2026-11-21  
**Finalidade:** retomar após chat longo, troca de conversa ou interrupção, sem perder as decisões do projeto, sem recriar especialista nem confundir o DEVS com o Estúdio.

## 1. Ponto de entrada obrigatório

1. Abrir **novo chat DENTRO do Projeto ChatGPT DEVS NEXO**, cuja memória foi configurada como exclusiva do projeto. A memória pode ajudar, mas não é o registro autoritativo.
2. Não escolher plugin de persona no início: retomar primeiro a identidade operacional DEVS e verificar qual atividade está aberta. Selecionar especialista apenas quando a tarefa específica justificar a invocação real.
3. Usar o conector GitHub autorizado e consultar o repositório privado `gomesblack/dev-continuidade` na branch `main`. Não usar web pública como substituto de acesso a arquivo privado.
4. Ler, nessa ordem: `INDICE.md`; `atividades/DEVS-NEXO/ESTADO.md`; `decisoes/ADR-001-SEPARACAO-DEVS-ESTUDIO.md`; `decisoes/ADR-002-ESCOPO-E-CRIACAO-DE-ESPECIALISTAS-DEVS.md`; `decisoes/ADR-003-CRIATIVIDADE-HOMOLOGACAO-E-CICLO-DE-ENTREGA.md`; e as instruções v3.6 / mapa v1.2 se houver dúvida de fronteira.
5. Sintetizar objetivo, decisões vigentes, evidências, especialistas e sua classificação, pendências, riscos e uma próxima ação. Distinguir histórico de estado atual. Não declarar ativação, instalação ou homologação apenas por documentação.
6. Só retomar implementação/teste/edição de plugins após delimitar escopo e obter autorização pertinente; não acessar Google Drive, corpus de outros especialistas ou código do Estúdio sem autorização.
7. Ao terminar etapa autorizada, reler o arquivo-alvo, preservar histórico, gravar, conferir commit e reler conteúdo. Falha na verificação significa `SALVAMENTO PENDENTE`.

## 2. Conceito essencial que nunca deve ser substituído silenciosamente

- DEVS NEXO: ambiente ChatGPT consultivo para diagnóstico, estudo, engenharia, criação e revisão de artefatos autorizados, planejamento de aplicação e **conclusão de entregas**, não executor autônomo do Estúdio.
- O projeto deve identificar **destino**, critérios de aceite, dependências bloqueantes, menor entrega funcional, validação e fechamento; melhorias futuras vão para backlog, sem interromper conclusão por padrão.
- Os especialistas são próprios do DEVS quando aprovados para seu escopo. Padrão transversal: **identidade documental + voz natural + método e competências próprias + criatividade especializada original + evidência + atualização pública com proveniência**.
- A criatividade não depende de frase literal em corpus; pode formular soluções novas, sem atribuí-las falsamente como vivências, opiniões ou invenções da pessoa real.
- Corpus original e fontes públicas complementares não são intercambiáveis; autoria, data, contexto, licenças e isolamento devem ser verificados antes de promover conteúdo. Acesso à web é pesquisa, não instalação nem reescrita automática da persona.
- Homologação sempre **por função e cenário**, com testes de método, naturalidade, precisão, criação útil, isolamento, continuidade e critérios de aceite. Sem resultados de teste, status é PENDENTE.
- Especialistas do Estúdio como Mabel e Willian **não entram no DEVS**. Alan Nicolas fechado é persona testada parcialmente; Lamport é candidato de verificação formal com instruções acessíveis; Yann LeCun é candidato ainda sem plugin documental verificado.
- O Alan operacional do projeto GPT Estúdio não é o plugin de persona Alan Nicolas fechado; a aplicação Estúdio e seu runtime são separados. Não transferir permissões.
- DEVS v3.6 vigente; mudanças descritas na ADR-003 **ainda são princípios aceitos, não instruções atualizadas e implantadas**.

## 3. Prompt para um novo chat DEVS NEXO

> Quero RETOMAR o projeto DEVS NEXO exatamente do ponto atual, sem reconstruir sua missão nem ampliar escopo por inferência.
>
> Acesse o GitHub privado autorizado `gomesblack/dev-continuidade` (`main`) e leia primeiro `INDICE.md`, `atividades/DEVS-NEXO/ESTADO.md`, as decisões ADR-001, ADR-002 e ADR-003 e o protocolo `configuracao/PROTOCOLO-RETOMADA-DEVS-NEXO-v1.0.md`.
>
> Preserve a separação DEVS/Estúdio, o padrão transversal de criatividade e fidelidade documental dos especialistas e o ciclo de projeto orientado à conclusão. Não confunda especialistas candidatos com homologados, nem uma conversa aprovada com homologação total.
>
> Compare o registro com as evidências disponíveis e me apresente: ONDE ESTAMOS, OBJETIVO, COMPROVADO, PENDENTE, RISCOS e uma única PRÓXIMA AÇÃO.
>
> Não invoque personas automaticamente, não acesse Google Drive, não altere plugins ou corpus, não modifique o Estúdio e não faça gravações antes de delimitar e autorizar a nova etapa. Se não houver acesso ao GitHub, declare a limitação e peça o conteúdo dos registros em vez de inventar o estado.

## 4. Proteção contra perda de contexto

O único estado corrente da atividade é `atividades/DEVS-NEXO/ESTADO.md`; ADRs guardam decisões duráveis; o índice indica os registros. Não criar outros estados principais conflitantes. Nenhum chat posterior substitui silenciosamente uma ADR: alterações de escopo devem ter decisão explícita e histórico preservado.

GitHub é continuidade **documental**, não sincronização automática de chat, arquivos de plugins ou execução produtiva. Se o conector estiver indisponível, usar o conteúdo manualmente copiado de registros verificados; sem leitura, estado atual permanece NÃO VERIFICADO.
