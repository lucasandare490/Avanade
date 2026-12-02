---
title: "Entrega final Squad 19 - Avanade - Senac-PE"
subtitle: "Residência em Software & IA · Planner Comercial — Split Tributário · Grow Up 2026.2"
lang: pt-BR
toc-title: Sumário
---

# Planner Comercial — Split Tributário

- **Projeto:** Planner Comercial — Split Tributário, planejamento de caixa para o pequeno comerciante não se descapitalizar com o split payment da Reforma Tributária.
- **Residência:** Grow Up 2026.2 (Porto Digital e Faculdade Senac de Pernambuco), com a empresa parceira Avanade.
- **Equipe:** Thayná Batista da Silva, Kássio Lima de Oliveira, Lucas André Cardoso de Lima, Kleysson Teixeira da Cruz Junior, Heitor Sette Couto de Melo e James Bernardino da Silva Neto.
- **Mentor:** Eryson Moreira.

| Item | Onde está |
|---|---|
| Produto publicado (site e API) | https://planner-api-tvmg.onrender.com/ |
| Repositório | https://github.com/lucasandare490/Avanade |
| Conta de teste: usuário (e-mail) | `teste.planner.squad19@example.com` |
| Conta de teste: senha | `Testepl@annersquad19` |
| Perfil da conta de teste | Gerente, o administrador da loja, com acesso a todas as telas e ações. O site publicado não tem outro perfil de administrador: toda conta criada em **Cadastre-se** é Gerente da própria loja. |
| Documentação de requisitos (V3) | https://docs.google.com/document/d/1Im3KDvwtpje7YdJog12cvH4eeJ2OwOkQ/edit?usp=sharing (também em `documentacao/requisitos/` no repositório) |
| Pitch deck | https://canva.link/no37b980necue99 (PowerPoint em `documentacao/pitch/Pitch_Deck_Split_Payment_e_credito.pptx` no repositório) |
| Protótipo no Figma Make | https://www.figma.com/make/tJXFL2o4nYoZnZARUCkBLQ/Planner-Comercial-MVP-Design?fullscreen=1&t=eHnrGK6MEaRFtph4-1&code-node-id=0-6 |

# 1. Link dos arquivos do MVP "AI-Powered"

## 1.1 Código-fonte e integrações de IA

**Repositório:** https://github.com/lucasandare490/Avanade

| Parte | Pasta | Tecnologia |
|---|---|---|
| API | `backend/` | Java 21, Spring Boot 3.5, PostgreSQL (Supabase na produção), Flyway V1–V13 |
| Site | `frontend/` | React 19, TypeScript e Vite |
| Aplicativo da maquininha | `android-pos/` | Kotlin |
| Publicação | `Dockerfile`, `render.yaml` | Site e API num único serviço no Render |

**Onde está a camada de IA no código** (`backend/src/main/java/br/com/avanade/split/finance/`):

| Arquivo | Papel |
|---|---|
| `AIProvider.java` | Contrato do provedor de IA. Qualquer modelo (local ou em nuvem) entra implementando esta interface. |
| `MockAIProvider.java` | Provedor ativo no MVP: gera a explicação por regras, sem chamar modelo externo. |
| `ServicoExplicacaoFinanceira.java` | Monta os fatos do servidor, chama o provedor com limite de tempo, valida a resposta, aplica o plano B e registra a interação. |
| `ValidacaoExplicacaoFinanceira.java` | Barra resposta com valor inventado, link, HTML, comando ou percentual. |
| `ConsultaExplicacaoLimitada.java` | Limite de 3 segundos, dois trabalhos ao mesmo tempo e fila de no máximo oito. |
| `InterpretacaoTendencias.java` | Comparação com o período anterior em texto determinístico, sem previsão nem relação de causa. |
| `SugestaoCategoriaController.java` | Sugestão de categoria de despesa a partir da descrição, sempre com confirmação da pessoa. |
| `ExplicacaoSplitController.java` | Explicação da composição de um split (tributo, taxa e líquido) de uma venda. |

Os testes ficam em `backend/src/test/java/br/com/avanade/split/` (`ValidacaoExplicacaoFinanceiraTest`, `ConsultaExplicacaoLimitadaTest`, `InterpretacaoTendenciasTest` e `BackendIntegrationTest`) e rodam no CI a cada mudança (`.github/workflows/validacao.yml`).

## 1.2 Documentação das integrações de IA e engenharia de prompt

### Contexto de uso

O comerciante vê números de caixa (entradas, despesas, saldo) e precisa entender o que eles significam sem ler planilha. A IA do Planner tem três usos, todos de **leitura**: ela explica, mas nunca move dinheiro, nunca sugere alíquota e nunca salva nada sozinha.

| Uso | Rota da API | Modelo (versão) | O que entra | O que sai |
|---|---|---|---|---|
| Explicação do caixa | `POST /api/v1/ai/cash-analysis` | `cash-explanation-v2` | Só fatos calculados pelo servidor: período, saldo inicial, entradas, despesas, saldo final e comparação com o período anterior | Resumo, nível de atenção, recomendação, limitações e versão do modelo |
| Explicação do split | `GET /api/v1/ai/split-explanation/{id}` | `split-explanation-v1` | Composição, estado e regra histórica da venda, só da loja autenticada | Texto curto sobre tributo, taxa e líquido |
| Sugestão de categoria | `POST /api/v1/ai/expense-category` | `expense-category-v1` | Descrição da despesa (até 240 caracteres) | Uma categoria sugerida ou nenhuma, sempre com `requiresConfirmation: true` |

### API de IA usada

**Nenhuma API externa de IA é chamada no MVP.** A decisão foi da equipe: o produto lida com dinheiro e tributo de pequenos comerciantes, e um texto errado sobre o caixa pode levar a uma decisão financeira errada. Por isso:

1. A interface `AIProvider` deixa a troca de provedor pronta (OpenAI, Anthropic, modelo local) sem mudar telas nem rotas.
2. O provedor ativo é o `MockAIProvider`, que escreve a explicação por regras a partir dos fatos. Ele é previsível, não custa nada por chamada e não envia dados de clientes para terceiros.
3. Toda resposta, de qualquer provedor, passa pelas mesmas proteções: limite de tempo, validação contra os fatos, plano B e registro.

### Prompt e modelo que sustentam o núcleo

O "prompt" do núcleo é o modelo versionado `cash-explanation-v2`, documentado em `backend/docs/modelos-de-explicacao/explicacao-caixa-v2.md`. Ele define:

- **Entrada permitida:** apenas o fluxo de caixa calculado pelo servidor. Nunca totais vindos do navegador, texto livre da pessoa, descrição de despesa nem dados de outra loja.
- **Saída esperada:** `summary`, `attention`, `recommendations`, `limitations` e `templateVersion`. Atenção e recomendação são calculadas pelo servidor a partir do sinal do saldo, não pela IA.
- **Proibições:** movimentação financeira, alíquota sugerida, links, HTML, comandos e percentuais.
- **Limitações declaradas ao usuário:** pagamentos e tributos são simulados; saldo histórico não é previsão nem garantia.

Formato da resposta do provedor por regras (valores ilustrativos):

> Explicação por regras: no período de 2026-11-01 a 2026-11-30, as entradas líquidas foram R$ 1125,00, as despesas pagas foram R$ 300,00 e o saldo final foi R$ 825,00. Apenas splits concluídos compõem as entradas. Esta análise não é uma projeção.

Para um provedor de modelo de linguagem, o modelo de sistema equivalente seria: "Você explica o caixa histórico de uma loja. Use somente os valores recebidos. Não invente valores, não faça previsão, não sugira alíquota nem operação financeira, não use links nem HTML. Responda em português simples, em até 4.000 caracteres." A resposta continuaria passando pelo validador antes de chegar à tela.

### Agente de validação

`ValidacaoExplicacaoFinanceira` funciona como um agente de validação determinístico:

- Todo valor em reais do texto (`R$ 1.234,56`) precisa existir nos fatos de entrada. Valor que não existe é tratado como alucinação e a resposta é descartada.
- Texto vazio, maior que 4.000 caracteres, com HTML, link, `javascript:`, bloco de código ou `%` é descartado.
- Resposta descartada, erro ou demora acima de 3 segundos acionam o plano B: "Explicação indisponível. Os indicadores financeiros permanecem disponíveis." Os números continuam na tela, porque não dependem do texto.

### Registro e privacidade

Cada chamada grava uma linha em `ai_interaction`: loja, versão do modelo, hash SHA-256 dos fatos (não os fatos em si), provedor, status (`OK` ou `FALLBACK`), duração em milissegundos e horário. Assim dá para auditar e medir sem guardar dados sensíveis.

## 1.3 Documentação e guia de implantação (README.md)

O guia completo está no [README](https://github.com/lucasandare490/Avanade#readme), em português, inglês e espanhol, e em `documentacao/DEPLOY-UNICO-RENDER.md`.

**Rodar na máquina (Linux ou macOS), um comando:**

```bash
git clone https://github.com/lucasandare490/Avanade.git && cd Avanade && ./scripts/dev.sh
```

Requisitos: Git, JDK 21, Node.js 20.19+ (ou 22.12+), Python 3 e curl. Para confirmar: o site abre em http://127.0.0.1:5173 e a API responde `{"status":"UP"}` em http://127.0.0.1:8080/actuator/health. O README também traz os comandos para Windows e uma demonstração só com o navegador.

**Chaves de API de IA:** nenhuma é necessária, porque o provedor ativo é o `MockAIProvider`. Para ligar um modelo externo, basta criar uma classe que implemente `AIProvider`, ler a chave de uma variável de ambiente do servidor (nunca do navegador nem do repositório) e manter o validador e o limite de tempo.

**Variáveis de ambiente da produção** (definidas no `render.yaml`; os valores ficam só no painel do Render):

| Grupo | Variáveis |
|---|---|
| Aplicação | `SPRING_PROFILES_ACTIVE`, `SERVER_ADDRESS`, `API_DOCS_ENABLED`, `DEMO_SEED_ENABLED`, `CORS_ORIGINS` |
| Banco (Supabase) | `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD`, `MIGRATION_URL`, `MIGRATION_USER`, `MIGRATION_PASSWORD`, `SUPABASE_SSL_ROOT_CERT` |
| E-mail de recuperação de senha | `PASSWORD_RESET_LINK_BASE`, `PASSWORD_RESET_FROM`, `SPRING_MAIL_HOST`, `SPRING_MAIL_PORT`, `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`, `SPRING_MAIL_PROPERTIES_MAIL_SMTP_STARTTLS_ENABLE` |

O exemplo para rodar localmente está em `backend/.env.example`.

## 1.4 Repositório de prompts com rastreabilidade

Os modelos de explicação ficam versionados no GitHub, junto com o código que os usa. Cada mudança tem autor, data e motivo no histórico.

| Versão | Data | Quem | O que mudou | Commit |
|---|---|---|---|---|
| `cash-explanation-v1` | 14/10/2026 | Kássio Lima de Oliveira | Primeira explicação do caixa: texto livre, conferido só por tamanho, com plano B | `3877dfd` |
| `cash-explanation-v2` | 15/10/2026 | Lucas André Cardoso de Lima | Validador contra os fatos, limite de 3 s, saída estruturada, atenção e recomendação calculadas pelo servidor, comparação de períodos | `36c84ef` |
| `expense-category-v1` | 15/10/2026 | Lucas André Cardoso de Lima | Sugestão de categoria por palavras-chave, com confirmação obrigatória | `36c84ef` |
| `split-explanation-v1` | 15/10/2026 | Lucas André Cardoso de Lima | Explicação da composição do split de uma venda | `36c84ef` |
| Textos da explicação | 27/10/2026 | Kássio Lima de Oliveira | A explicação passa a se identificar como "por regras" e as limitações dizem que pagamentos e tributos são simulados | `00fa4c1` |

Para conferir: https://github.com/lucasandare490/Avanade/commits/main/backend/docs/modelos-de-explicacao e https://github.com/lucasandare490/Avanade/commits/main/backend/src/main/java/br/com/avanade/split/finance

## 1.5 Exemplos de prompts que falharam

Os dois casos estão também em `documentacao/ia/PROMPTS-QUE-FALHARAM.md` (uma página), como pede o modelo.

**Caso 1: a explicação aceitava valor inventado.** No `cash-explanation-v1`, a resposta do provedor só era recusada se viesse vazia ou com mais de 4.000 caracteres. Um texto como "Saldo R$ 999,00" (valor que não existe nos fatos), "Lucro garantido de 90%" ou um link chegaria à tela, e não havia limite de tempo. **Ajuste (v2):** `ValidacaoExplicacaoFinanceira` confere cada valor em reais contra os fatos e barra percentual, link, HTML e comando; `ConsultaExplicacaoLimitada` corta em 3 segundos. **Validação:** `ValidacaoExplicacaoFinanceiraTest` testa exatamente esses textos e eles são recusados; `BackendIntegrationTest.invalidExplanationFallsBackWithStructuredFacts` prova que a tela recebe o plano B com os números intactos.

**Caso 2: texto livre misturava fato e conselho.** No v1, a explicação era um texto só. Qualquer orientação sobre o que fazer dependia do que o provedor escrevesse, e o sistema não tinha como separar o que era número do que era opinião. **Ajuste (v2):** a saída virou estrutura (`summary`, `attention`, `recommendations`, `limitations`); atenção e recomendação passaram a ser calculadas pelo servidor a partir do saldo, e a comparação de períodos usa texto determinístico, sem previsão nem relação de causa (`InterpretacaoTendencias`). **Validação:** `InterpretacaoTendenciasTest` cobre ausência de dados, base zero e arredondamento, e `ValidacaoExplicacaoFinanceiraTest` aceita saldo negativo quando ele existe nos fatos.

**Como a equipe valida o resultado da IA em geral:** testes automáticos no CI (backend 90 de 90, frontend 157 de 157), revisão manual das telas com a conta de teste (usuário `teste.planner.squad19@example.com`, senha `Testepl@annersquad19`) e regra fixa de que nenhum número da tela depende do texto da IA.

### Ferramentas de IA usadas no desenvolvimento

A equipe usou ferramentas de IA como apoio, sempre com revisão e decisão humanas:

| Ferramenta | Uso |
|---|---|
| Figma Make | Protótipo de alta fidelidade das telas: [design no Figma Make](https://www.figma.com/make/tJXFL2o4nYoZnZARUCkBLQ/Planner-Comercial-MVP-Design?fullscreen=1&t=eHnrGK6MEaRFtph4-1&code-node-id=0-6) |
| Claude (Anthropic) | Apoio em código, documentação e revisão |
| ChatGPT | Apoio em pesquisa, textos e código |
| Cursor | Editor com assistência de código |

Tudo o que entrou no projeto passou pelos testes automáticos e pela revisão da equipe antes de ir para o GitHub.

# 2. Apresentação e pitch final

**Responsável:** Heitor Sette Couto de Melo, que analisou o problema, propôs a solução em paralelo com a equipe e organizou a estrutura de comunicação do pitch.

Material de apoio no repositório para a apresentação:

- Pitch deck no Canva: https://canva.link/no37b980necue99 (PowerPoint: `documentacao/pitch/Pitch_Deck_Split_Payment_e_credito.pptx`)
- Roteiro do pitch: `documentacao/pitch/ROTEIRO-PITCH.md` (também em Word e PDF).
- Roteiro da demonstração: `frontend/documentacao/ROTEIRO-DE-DEMONSTRACAO.md`.
- Fatos de IA para os itens 2.2 e 2.3: seções 1.2 e 1.5 deste documento (custo atual zero por chamada, plano B quando a IA falha, validador contra alucinação, testes automáticos).

## Equipe e responsabilidades

| Integrante | Responsabilidades |
|---|---|
| Thayná Batista da Silva | Scrum Master; design e prototipação ([Figma Make](https://www.figma.com/make/tJXFL2o4nYoZnZARUCkBLQ/Planner-Comercial-MVP-Design?fullscreen=1&t=eHnrGK6MEaRFtph4-1&code-node-id=0-6)); pesquisa; [documentação de requisitos V3](https://docs.google.com/document/d/1Im3KDvwtpje7YdJog12cvH4eeJ2OwOkQ/edit?usp=sharing); README em português, inglês e espanhol; desenvolvimento e testes da entrega final (login seguro, temas, idiomas, explicações, acessibilidade, capital de giro, Reforma no caixa, deploy único no Render, correção da regra financeira da produção, conta de teste, contagem automática de testes e auditoria) |
| Kássio Lima de Oliveira | Desenvolvimento do back-end e do banco de dados; deploy do projeto; participação nas validações do front-end; primeira versão da explicação do caixa |
| Lucas André Cardoso de Lima | Primeira versão do painel web e do aplicativo Android; relatórios, despesas e projeção; validador e versão 2 da explicação do caixa, sugestão de categoria e explicação do split; testes e documentação dos contratos da API |
| Kleysson Teixeira da Cruz Junior | Organização das demandas; quadro no Trello; jornada, fluxo de valor e mapa de navegação; entrevistas com usuários; repositório inicial no GitHub; registro no Discord |
| Heitor Sette Couto de Melo | Análise e compreensão do problema; proposta da solução em paralelo com a equipe; estrutura de comunicação do pitch; apresentação do [pitch deck](https://canva.link/no37b980necue99) |
| James Bernardino da Silva Neto | Testes de funcionalidade; pesquisa sobre a legislação |
