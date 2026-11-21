# Biblioteca técnica — DEVS

**Estado:** INVENTARIADA; PDFs AINDA NÃO ARQUIVADOS NESTE REPOSITÓRIO.
**Referência:** 2026-11-21
**Escopo:** documentação de apoio ao DEVS; sem conteúdo operacional ou código do Estúdio.

## Convenção de linguagem

"Aplicação interna do DEVS" designa o repositório GitHub privado `gomesblack/dev-continuidade` usado para continuidade e biblioteca documental. Não é uma aplicação executável; arquivos nele não são automaticamente carregados nas instruções nem na memória do ChatGPT.

## Organização proposta

- `biblioteca/normas/nist/`: normas e publicações NIST.
- `biblioteca/programacao/python/`: material de estudo de Python.
- `biblioteca/INDICE.md`: catálogo com referências, versões e integridade.
- `atividades/` e `decisoes/`: estados e decisões, já mantidos separadamente.

## PDFs identificados (ainda somente nos materiais fornecidos ao DEVS)

| Arquivo original | Tema | Bytes | SHA-256 | Destino planejado |
|---|---|---:|---|---|
| `NIST.SP.800-63B-4.pdf.pdf` | Autenticação e autenticadores | 975476 | `1afebb9b0b7a514c985363a9b7e497459031f46b6a5e10bbc0704ca9795c5922` | `biblioteca/normas/nist/` |
| `NIST.SP.800-207.pdf` | Arquitetura Zero Trust | 966908 | `0290d6ece24874287316f4bf430fef770aa4ec08a2227c8f2c1e5b2ff975e03d` | `biblioteca/normas/nist/` |
| `NIST.SP.800-218.pdf` | SSDF, desenvolvimento seguro | 739891 | `617746e553a9e2da49bfbd4eef0dfc3094758a39b869314e4173ac36605cde22` | `biblioteca/normas/nist/` |
| `NIST.SP.800-228.pdf` | Proteção de APIs | 1746104 | `c553a071cbc7535d586c9cdbafb41ec6ddf79594043ae51c86e07a7cea907fb4` | `biblioteca/normas/nist/` |
| `pythonlearn.pdf` | Python para Todos | 2494037 | `67860423849abd3567f8e3e1c40371cd6e89c21e9fa042e93ff11f5f3bff35c1` | `biblioteca/programacao/python/` |

Identificações acima são provenientes de metadados locais e hash dos arquivos disponíveis nesta conversa. Não representam análise integral de conteúdo, autenticidade editorial ou direitos de redistribuição.

## Alerta de vigência (confirmado em 2026-11-21)

O PDF `NIST.SP.800-228.pdf` disponível é **histórico e foi retirado em 13/03/2026**. O NIST o substituiu pela **NIST SP 800-228-upd1** (https://csrc.nist.gov/pubs/sp/800/228/upd1/final). Para pareceres atuais sobre APIs, priorizar a versão atualizada; a cópia anterior não deve ser apresentada como referência vigente.

## Protocolo de arquivamento pendente

1. Conferir autorização de armazenamento e direitos de distribuição de cada PDF.
2. Enviar os arquivos binários ao GitHub privado, mantendo cópia original até verificar a subida.
3. Confirmar caminhos, tamanhos e SHA-256 remoto dos cinco PDFs.
4. Atualizar este índice para **ARQUIVADOS E VERIFICADOS**, com links para caminhos reais.
5. Só depois revisar quais fontes do Projeto ChatGPT podem ser removidas manualmente sem prejudicar recuperação futura.

## Limites

- Normas e materiais de referência não têm autoridade para alterar regras da aplicação DEVS.
- Instruções do ChatGPT Project são as regras operacionais do DEVS; o GitHub arquiva bibliografia, pesquisas e continuidade.
- O GitHub não injeta automaticamente o texto de PDFs nas conversas: a recuperação sob demanda exige acesso e leitura explícita.
- DEVS não acessa Google Drive e não armazena documentação operacional do Estúdio.
