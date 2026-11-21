# Avaliação local de modelos — Ollama 4B, 9B e Bonsai (21/11/2026)

**Tipo:** registro de decisão e observações relatadas pelo responsável, não laudo de benchmark nem homologação operacional.
**Situação:** TESTE COMPARATIVO PENDENTE, SEM MUDANÇA DE MODELO OU CONTRATAÇÃO DE API.

## Observações relatadas pelo responsável
- Modelos locais históricos identificados na continuidade: `qwen3.5:4b` e `qwen3.5:9b-q4_K_M`, executados por Ollama. Isto não confirma o estado atual da instalação.
- O modelo **4B** foi mais rápido que o **9B**, segundo comparação prática relatada pelo responsável.
- Em teste relatado com **Bonsai** (identidade exata do serviço/modelo e condições ainda não documentadas), o resultado foi considerado menos preciso que o do **4B rodando via Ollama**. Não generalizar esse resultado a todos os usos ou modelos Bonsai.
- A interpretação anterior de **42 segundos por palavra** estava errada. O responsável esclareceu: cerca de **42 segundos para formar um parágrafo**, não uma palavra. Não há relatório cronometrado anexado que permita medir tokens/segundo.
- O **9B** foi colocado em avaliação pela possível precisão superior, mas não foi homologado.
- O responsável mencionou configurar **timeout máximo de 300 segundos**; é um limite de execução, e não prova de exatidão ou tempo realmente usado.
- Uma meta de **90%** de respostas corretas e fundamentadas foi aventada na conversa como proposta inicial, **não é critério homologado** nem substitui requisitos de segurança e correção de código.

## Decisão do responsável e orientação técnica
- **Repetir e padronizar o teste** antes de definir qual modelo manter na aplicação; não presumir que maior número de parâmetros garante resposta melhor.
- Comparar 4B e 9B nas **mesmas tarefas, documentos e condições**, com limite máximo de 300 segundos, e registrar tempo real, resposta completa, exatidão em relação a gabarito/fontes, reconhecimento de ausência de evidência, problemas e consumo de recursos.
- Quando necessário, comparar também com a saída histórica do Bonsai, **somente se houver entradas, parâmetros e resultados recuperáveis**; não falsificar equivalência de cenários.
- Para código, avaliar correção por testes reproduzíveis; resultado textual plausível não significa que a aplicação funciona.
- Manter o **4B como referência provisória** para o novo teste, **sem aprovar definitivamente** o 4B, o 9B ou qualquer API paga.
- **Não alterar nem executar** a aplicação ou os modelos no Ubuntu, e não contratar API sem nova decisão, autorização e evidência.
- Esta é uma atividade técnica futura subordinada à prioridade vigente de homologação DEVS G01/G12, que **não muda** por este registro.

## Evidências ainda necessárias
Identificação exata dos modelos e configurações em uso; perguntas originais, saídas, fontes/gabarito, cronômetro/telemetria, logs sanitizados e resultados reproduzíveis. Testes passados são relatos úteis, mas **não homologação de precisão ou desempenho**.

**Próxima ação quando a atividade for retomada:** recuperar um caso de teste real documentado do 4B e do 9B, ou preparar um único caso comparável com critérios explícitos e aprovação para execução.