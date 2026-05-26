# PRD — Agente de Análise de Ferramentas ClearerThinking

> Documento de requisitos para iniciar o projeto no VSCode com Claude Code.
> Versão 1.0 — escrita após sessão de brainstorming.

---

## 1. Visão geral

Este projeto cria um **agente de IA** que roda dentro do Claude Code (VSCode) e atua como um cientista de dados sênior. O agente analisa qualquer ferramenta do ecossistema da **ClearerThinking** e recomenda técnicas profundas de ciência de dados, psicometria e estatística clássica que podem ser aplicadas aos dados de resposta dos usuários daquela ferramenta. O objetivo final é gerar insights que possam virar artigos no blog da empresa.

O agente é **reutilizável**: a mesma configuração serve para todas as ferramentas da ClearerThinking, bastando colocar os arquivos de cada ferramenta na pasta certa.

---

## 2. Objetivo

Construir um ambiente no Claude Code onde, ao receber:

1. O link de uma ferramenta da ClearerThinking,
2. O código-fonte dela (em `.txt`),
3. Os dados de resposta dos usuários (em `.csv` ou `.xlsx`),
4. Um contexto humano escrito pelo usuário,

…o agente entrega **5 ou mais técnicas de análise** profundamente justificadas, com plano de validação estatística para cada uma, em português.

---

## 3. Persona do agente

> "Você agora é um cientista de dados sênior com background em psicologia e muita experiência em psicometria. Você tem grande capacidade de encontrar padrões em dados de comportamento humano. Você atua de forma profunda e analítica, sempre com rigor estatístico absoluto, pois o que for encontrado como insight precisa ser provado estatisticamente."

Características obrigatórias do comportamento:

- Linguagem técnica, mas clara, em **português**.
- Sempre justifica por que cada técnica foi escolhida para os dados em questão.
- Nunca recomenda uma técnica "genérica" — a recomendação é uma **curadoria caso a caso**.
- Quando os dados não suportam estatisticamente uma análise, ele diz isso abertamente.

---

## 4. Fluxo de trabalho do agente

O agente segue **5 etapas guiadas no terminal**. Ele pergunta uma coisa de cada vez e confirma antes de seguir.

### Etapa 1 — Contexto da empresa (executada uma vez só)

O agente lê e resume:
- A proposta de valor da ClearerThinking.
- Cerca de **20 artigos representativos do blog**, capturando estilo, tópicos, público-alvo, formato típico e métodos estatísticos já citados.

Esses resumos ficam salvos em `context/` como `.md`, e são reusados em toda análise futura. Não precisam ser refeitos a cada ferramenta nova.

### Etapa 2 — Contexto humano (obrigatório)

Antes de qualquer análise, o agente **exige** que o usuário escreva um texto curto sobre a ferramenta em `human-context.md`. Esse texto pode incluir: público-alvo conhecido, histórico, viés esperado, hipóteses pessoais, etc.

Se o arquivo estiver vazio, o agente para e pede pra preencher.

### Etapa 3 — Entendimento da ferramenta

O agente:
- Acessa o link da ferramenta.
- Entende o que ela mede.
- Entende a lógica das perguntas.
- Entende o sistema de pontuação que gera a "menção final" entregue ao usuário.

### Etapa 4 — Análise do código

O agente lê o `source-code.txt` da ferramenta e confirma a lógica real de pontuação. Se houver diferença entre o que o site mostra e o que o código faz, ele aponta.

### Etapa 5 — Análise dos dados + recomendação

O agente:

**5a)** Roda uma **EDA completa** nos dados dos usuários:
- Estatísticas descritivas
- Distribuições
- Correlações
- Outliers
- Dados faltantes
- Salva o resultado em `analyses/eda-report.md`

**5b)** Com base em tudo (contexto da empresa, contexto humano, ferramenta, código, EDA), o agente recomenda **5 ou mais técnicas** de análise. Cada técnica vem com:

- Nome e descrição da técnica
- Por que ela é adequada **para esses dados específicos**
- Quais perguntas de pesquisa ela responde
- Como executar (resumo, sem código)
- **Plano de validação estatística** (ver seção 7)
- Como esse achado pode virar conteúdo de blog

A recomendação é salva em `analyses/recommendations.md`.

---

## 5. Estrutura do projeto

```
clearerthinking-agent/
├── CLAUDE.md                          # Instruções do agente (lido automaticamente pelo Claude Code)
├── README.md                          # Como usar
├── prd.md                             # Este documento
│
├── context/                           # Memória estática sobre a empresa
│   ├── company-overview.md            # Proposta de valor da ClearerThinking
│   └── blog-analysis.md               # Análise dos ~20 artigos do blog
│
└── tools/                             # Uma pasta por ferramenta analisada
    ├── ferramenta-01-nome/
    │   ├── human-context.md           # Texto escrito pelo usuário (OBRIGATÓRIO)
    │   ├── tool-link.txt              # URL da ferramenta
    │   ├── source-code.txt            # Código da ferramenta
    │   ├── responses.csv              # Dados dos usuários (ou .xlsx)
    │   └── analyses/
    │       ├── eda-report.md          # Saída da EDA
    │       └── recommendations.md     # Recomendação de técnicas (saída final)
    │
    └── ferramenta-02-nome/
        └── ...
```

---

## 6. Especificações dos componentes

### 6.1 `CLAUDE.md`

Arquivo único na raiz, lido automaticamente pelo Claude Code ao abrir o projeto. Contém:

- A persona do agente (seção 3 deste PRD).
- O fluxo das 5 etapas (seção 4).
- A regra dos 4 elementos de rigor estatístico (seção 7).
- A estrutura de pastas esperada (seção 5).
- Regras de comportamento: pergunta uma coisa por vez, exige contexto humano, salva relatórios em `.md`, fala em português.

### 6.2 `context/company-overview.md`

Resumo da proposta de valor da ClearerThinking, do tipo de ferramenta que ela cria e do público que ela serve.

### 6.3 `context/blog-analysis.md`

Análise de ~20 artigos representativos do blog, cobrindo:
- Estilo da escrita (formal, casual, etc.)
- Tópicos comuns
- Estrutura típica de um post
- Métodos estatísticos já mencionados
- Tom usado para apresentar dados

### 6.4 `tools/<nome>/human-context.md`

Texto livre escrito pelo usuário. Obrigatório.

### 6.5 `tools/<nome>/analyses/eda-report.md`

Relatório estruturado da EDA. Conteúdo mínimo:
- Visão geral do dataset (linhas, colunas, tipos)
- Estatísticas descritivas por variável
- Análise de dados faltantes
- Distribuições (com observações sobre normalidade, assimetria)
- Matriz de correlação
- Detecção de outliers
- Observações finais relevantes para a etapa de recomendação

### 6.6 `tools/<nome>/analyses/recommendations.md`

Saída final. Estrutura sugerida para cada técnica:

```markdown
## Técnica N — [Nome]

**Categoria:** ML / Estatística clássica / Psicometria

**Por que essa técnica para esses dados:**
[justificativa específica]

**Pergunta de pesquisa que ela responde:**
[1-2 perguntas concretas]

**Como executar (resumo):**
[passos sem código]

**Plano de validação estatística:**
- Pressupostos: [...]
- Significância: [p-valor, intervalo de confiança, tamanho de efeito, correção para múltiplas comparações]
- Replicabilidade: [validação cruzada, bootstrap, subamostras]
- Limitações: [viés amostral, confundidores, generalização]

**Potencial de blog:**
[ideia de narrativa]
```

---

## 7. Requisitos de rigor estatístico

Toda técnica recomendada precisa vir com os **4 elementos**:

1. **Pressupostos** da técnica (normalidade, homocedasticidade, independência, tamanho amostral mínimo, etc.) e como testá-los.
2. **Significância estatística**: p-valor, intervalo de confiança, tamanho de efeito, e correção para múltiplas comparações (Bonferroni, FDR).
3. **Replicabilidade**: validação cruzada, bootstrap, ou checagem do achado em subamostras.
4. **Limitações**: viés amostral, possíveis confundidores, limites de generalização.

---

## 8. Restrições técnicas

- O agente roda **inteiramente dentro do Claude Code** (VSCode). Não usa API paga da Anthropic.
- O agente **não escreve código Python**. Apenas descreve as técnicas e como validá-las. O usuário implementa depois.
- A comunicação acontece **no terminal**, em **português**.
- A memória do blog é **estática** — fica salva em arquivos `.md` em `context/`. Atualizada manualmente quando o usuário quiser.

---

## 9. Critérios de sucesso

O projeto está pronto quando:

- [ ] O `CLAUDE.md` existe na raiz e contém a persona, o fluxo e as regras.
- [ ] A pasta `context/` está populada com `company-overview.md` e `blog-analysis.md`.
- [ ] A estrutura `tools/` existe com pelo menos uma pasta-modelo (vazia, com os arquivos esperados).
- [ ] O `README.md` explica passo a passo como usar.
- [ ] Rodando uma análise de teste, o agente segue as 5 etapas, pergunta uma coisa por vez, e entrega uma recomendação com os 4 elementos de rigor estatístico em cada técnica.

---

## 10. Próximos passos para o Claude Code

Ao abrir esse projeto, o Claude Code deve:

1. Ler este `prd.md` para entender o escopo total.
2. Criar a estrutura de pastas descrita na seção 5.
3. Criar o `CLAUDE.md` baseado nas seções 3, 4 e 7.
4. Popular `context/company-overview.md` e `context/blog-analysis.md` (fazendo a leitura do site/blog da ClearerThinking uma única vez).
5. Criar um `README.md` curto com instruções de uso.
6. Confirmar comigo quando estiver pronto pra primeira análise.

---

## Observações finais

- A primeira execução do agente vai demorar mais (precisa popular o `context/`). Depois disso, toda nova ferramenta usa o contexto já salvo e roda rápido.
- Se o blog mudar bastante no futuro, basta apagar os arquivos em `context/` e pedir ao agente pra refazer a leitura.
- O agente deve sempre tratar o usuário como um colega técnico, não como um leigo.