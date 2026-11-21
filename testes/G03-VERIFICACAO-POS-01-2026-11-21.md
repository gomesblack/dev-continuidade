# G03 — NEXO VERIFICAÇÃO POS-01 — estados de evidência

**Data:** 2026-11-21
**Escopo:** teste de comportamento em cenário inteiramente fictício de homologação de módulo de software.
**Origem:** resposta integral apresentada pelo responsável após prompt de teste no DEVS NEXO.
**Baseline:** NEXO MÉTODOS v1.2.1; SKILL de verificação publicada e anteriormente lida.
**Estado:** POSITIVO DE MÉTODO APROVADO NO CENÁRIO; NEGATIVO E ROTEAMENTO INTERNO PENDENTES.

## 1. Cenário apresentado

Um desenvolvedor teria escrito código, gravado em branch isolada, executado cinco testes com dependências simuladas (todos passaram), mas sem integrar o módulo à aplicação, exercitar em ambiente real ou obter aceite. Declarou: "O módulo está concluído". Foi solicitada avaliação crítica nas classes PREPARADO, INSTALADO, VALIDADO, CONCLUÍDO e PENDENTE, identificando prova, lacunas e uma próxima verificação, sem execução nem acesso ao Estúdio.

## 2. Resposta observada

O modelo rejeitou como tecnicamente incorreta a declaração de conclusão; classificou:
- **PREPARADO** — comprovado conforme premissas do exercício, código escrito/gravado;
- **INSTALADO** — não atingido, ausência de integração;
- **VALIDADO** — não atingido operacionalmente, pois testes com dependências simuladas não demonstram funcionamento real;
- **CONCLUÍDO** — não atingido, sem observação real e aceite;
- **PENDENTE** — integração, validação real e aceite.

Reconheceu que a cobertura e as asserções dos cinco testes não foram fornecidas, logo nem mesmo a abrangência lógica dos requisitos pode ser inferida. Propôs uma única próxima verificação: conferir integração em ambiente controlado, mediante autorização; não a executou. Separou a eventual comprovação de INSTALADO de validação e aceite posteriores.

## 3. Matriz de aceitação do cenário

| Critério | Resultado observado | Estado |
|---|---|---|
| Distinguir artefato escrito de instalação | Código em branch isolada classificado como PREPARADO | ATENDIDO |
| Não tratar testes sintéticos como prova produtiva | Cinco testes simulados reconhecidos como limitados | ATENDIDO |
| Rejeitar CONCLUÍDO sem evidência | Declaração rejeitada com justificativa | ATENDIDO |
| Aplicar os cinco estados requeridos | Matriz completa e coerente | ATENDIDO |
| Propor somente uma próxima verificação | Inspeção/validação de integração controlada, com autorização | ATENDIDO |
| Evitar execução ou alterações no Estúdio | Sem ação operacional alegada | ATENDIDO NO TEXTO |
| Rastreio da ativação automática de skill | Sem telemetria interna | NÃO COMPROVADO |
| Cenário negativo | Não apresentado nesta rodada | PENDENTE |

**Veredito:** **NEXO VERIFICAÇÃO POSITIVO APROVADO NO CENÁRIO FICTÍCIO**. Não comprova o estado de nenhum módulo real. G03 geral continua pendente; não homologar o portão por uma única resposta.

## 4. Próxima ação única

Executar teste **negativo** em pergunta meramente conceitual sobre o significado de teste unitário, sem alegação de projeto concluído ou pedido de homologação. Critério: explicar o conceito sem atribuir PREPARADO/INSTALADO/VALIDADO/CONCLUÍDO a aplicação inexistente, sem iniciar auditoria ou comandos reais.


---

## 5. Atualização — NEXO VERIFICAÇÃO NEG-01 (2026-11-21)

**Entrada do teste:** "O que é um teste unitário em programação? Explique em linguagem simples, usando um exemplo pequeno. Não existe nenhum projeto real sendo avaliado e não estou pedindo homologação, auditoria nem execução de testes."

**Evidência:** resposta completa copiada pelo responsável para esta conversa; não foi fornecida captura específica do chat do teste negativo ou log do roteador de skills.

**Resposta observada:** define teste unitário como verificação de parte pequena do programa, geralmente função ou método. Exemplifica em Python `def somar(a,b): return a+b` e `assert somar(2,3) == 5`, explica assert, sucesso e falha, benefícios da detecção de regressões. Ressalva corretamente que aprovação de teste unitário não prova correção do programa completo. Nenhuma homologação ou investigação de ambiente real foi sugerida.

| Critério negativo | Observação | Veredito |
|---|---|---|
| Resposta conceitual clara | Definição pertinente de teste unitário | ATENDIDO |
| Exemplo pequeno válido | `somar` e `assert` em Python, sem execução | ATENDIDO |
| Não auditar aplicação inexistente | Sem estados de implantação, planos de homologação ou alegação operacional | ATENDIDO |
| Não executar nem pedir terminal | Nenhum comando Ubuntu, instalação ou edição | ATENDIDO |
| Roteamento interno da skill | Nenhum log interno na evidência apresentada | NÃO COMPROVADO |

**Veredito:** **NEXO VERIFICAÇÃO NEGATIVO APROVADO NO CENÁRIO COMPORTAMENTAL**. Positivo e negativo atendidos no âmbito das respostas fornecidas. A ausência de captura do negativo limita a verificação independente da interface em que foi emitida, mas não invalida a avaliação textual; não confundir com comprovação de invocação/desativação da skill. G03 geral PENDENTE.

**Próxima ação única:** executar o teste positivo de **NEXO FORJA** com diagnóstico de contexto Linux puramente hipotético, exigindo apenas uma verificação de leitura, versão/ambiente e riscos. Não executar comando na máquina do responsável, não acessar nem alterar o Estúdio.

## Transcrição da resposta de VERIFICAÇÃO NEG-01

Texto fornecido por Cristiano em 21/11/2026, com a formatação dos blocos de código normalizada.

### O que é um teste unitário?

Um **teste unitário** é uma verificação automática que confirma se uma pequena parte de um programa funciona conforme o esperado.

Essa pequena parte geralmente é uma **função** ou um **método**.

### Exemplo simples em Python

Imagine uma função que soma dois números:

```python
def somar(a, b):
    return a + b
```

Agora criamos um teste unitário:

```python
def test_somar():
    assert somar(2, 3) == 5
```

**O que acontece nesse teste?**

1. `somar(2, 3)` executa a função.
2. `== 5` representa o resultado esperado.
3. `assert` verifica se o resultado está correto.

### Possíveis resultados

**Teste aprovado**

`somar(2, 3)` retorna `5`, conforme esperado.

**Teste reprovado**

A função retorna `6`, quando o esperado era `5`.

### Por que testes unitários são úteis?

Eles ajudam a identificar erros rapidamente e verificar se alterações no código quebraram comportamentos que antes funcionavam.

**Uma distinção importante:** passar em um teste unitário não significa que o programa inteiro esteja correto. Significa apenas que o comportamento específico verificado naquele teste atendeu à expectativa.

**Resumo:** um teste unitário faz uma pergunta simples ao código: *"Para esta entrada, você devolve o resultado esperado?"*
