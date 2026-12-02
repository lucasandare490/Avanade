---
title: "Prompts que falharam — Planner Comercial (Squad 19)"
lang: pt-BR
---

A camada de IA do Planner usa modelos versionados (`cash-explanation`, `split-explanation`, `expense-category`). No MVP, o provedor ativo escreve por regras (`MockAIProvider`) e nenhuma API externa de IA é chamada. As falhas abaixo estão no histórico do GitHub (commits `3877dfd` e `36c84ef`).

**Caso 1: a explicação do caixa aceitava valor inventado**

- **Falha (`cash-explanation-v1`, 14/10/2026):** a resposta do provedor só era recusada se viesse vazia ou com mais de 4.000 caracteres. Textos como "Saldo R$ 999,00" (valor que não existe nos fatos), "Lucro garantido de 90%", um link ou HTML chegariam à tela. Também não havia limite de tempo.
- **Ajuste (`cash-explanation-v2`, 15/10/2026):** `ValidacaoExplicacaoFinanceira` confere cada valor em reais contra os fatos do servidor e recusa percentual, link, HTML e comando. `ConsultaExplicacaoLimitada` corta a espera em 3 segundos. Qualquer recusa leva ao plano B, e os números continuam na tela.
- **Como validamos:** `ValidacaoExplicacaoFinanceiraTest` envia exatamente esses textos e todos são recusados. `BackendIntegrationTest.invalidExplanationFallsBackWithStructuredFacts` prova que a tela recebe o plano B com os fatos intactos.

**Caso 2: o texto livre misturava fato e conselho**

- **Falha (`cash-explanation-v1`):** a explicação era um texto único. Qualquer orientação sobre o que fazer dependia do que o provedor escrevesse, e o sistema não separava número de opinião.
- **Ajuste (`cash-explanation-v2`):** a saída virou estrutura (`summary`, `attention`, `recommendations`, `limitations`). Atenção e recomendação passaram a ser calculadas pelo servidor a partir do saldo. A comparação com o período anterior usa texto determinístico, sem previsão nem relação de causa (`InterpretacaoTendencias`).
- **Como validamos:** `InterpretacaoTendenciasTest` cobre ausência de dados, base zero e arredondamento. Os testes rodam no CI a cada mudança. Regra que ficou: nenhum número da tela depende do texto da IA.
