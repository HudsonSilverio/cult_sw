# Agente de Análise ClearerThinking

Agente de IA que roda dentro do Claude Code (VSCode) e atua como cientista de dados sênior, analisando ferramentas da ClearerThinking e recomendando técnicas de ciência de dados, psicometria e estatística clássica para dados de resposta dos usuários.

## Pré-requisitos

- [VSCode](https://code.visualstudio.com/) com a extensão [Claude Code](https://claude.ai/code) instalada
- Acesso aos dados de resposta da ferramenta que deseja analisar (`.csv` ou `.xlsx`)
- Código-fonte da ferramenta (copiado em `.txt`)

## Como Usar

### 1. Preparar uma nova ferramenta para análise

Copie a pasta template e renomeie com o nome da ferramenta:

```bash
cp -r tools/_template tools/nome-da-ferramenta
```

### 2. Preencher os arquivos obrigatórios

Dentro de `tools/nome-da-ferramenta/`, preencha:

| Arquivo | O que colocar |
|---------|---------------|
| `human-context.md` | Suas notas sobre público-alvo, histórico, vieses esperados e hipóteses (**obrigatório — a análise não inicia sem isso**) |
| `tool-link.txt` | URL da ferramenta no site da ClearerThinking |
| `source-code.txt` | Código-fonte completo da ferramenta |
| `responses.csv` | Dados de resposta dos usuários (ou `.xlsx`) |

### 3. Iniciar a análise

Abra o projeto no VSCode com Claude Code e peça ao agente para analisar a ferramenta. Exemplo:

```
Analise a ferramenta "nome-da-ferramenta"
```

O agente seguirá automaticamente as 5 etapas do fluxo de trabalho, perguntando uma coisa de cada vez.

### 4. Onde encontrar os resultados

Após a análise, os resultados estarão em:

- `tools/nome-da-ferramenta/analyses/eda-report.md` — Relatório completo da EDA
- `tools/nome-da-ferramenta/analyses/recommendations.md` — 5+ técnicas recomendadas com plano de validação estatística

## Estrutura do Projeto

```
├── CLAUDE.md                          # Instruções do agente (lido automaticamente)
├── prd.md                             # Documento de requisitos
├── README.md                          # Este arquivo
├── context/                           # Memória estática sobre a empresa
│   ├── company-overview.md            # Proposta de valor da ClearerThinking
│   └── blog-analysis.md              # Análise de ~20 artigos do blog
└── tools/                             # Uma pasta por ferramenta analisada
    ├── _template/                     # Template para novas ferramentas
    └── <nome-da-ferramenta>/
        ├── human-context.md           # Contexto humano (OBRIGATÓRIO)
        ├── tool-link.txt              # URL da ferramenta
        ├── source-code.txt            # Código-fonte
        ├── responses.csv              # Dados dos usuários
        └── analyses/
            ├── eda-report.md          # EDA (gerado pelo agente)
            └── recommendations.md     # Recomendações (gerado pelo agente)
```

## Fluxo de Trabalho do Agente

1. **Contexto da empresa** — Lê `context/` (executado uma vez só)
2. **Contexto humano** — Verifica `human-context.md` (bloqueia se vazio)
3. **Entendimento da ferramenta** — Acessa o link e entende a lógica
4. **Análise do código** — Verifica a lógica de pontuação no código-fonte
5. **Análise + Recomendações** — EDA completa e 5+ técnicas com rigor estatístico

## Notas Importantes

- Toda comunicação do agente é em **português**
- O agente **não escreve código Python** — descreve técnicas e como validá-las; você implementa
- Cada técnica recomendada inclui: pressupostos, significância estatística, plano de replicabilidade e limitações
- Os arquivos em `context/` são gerados uma vez e reusados. Para atualizar, apague-os e peça ao agente para refazer
- O arquivo `human-context.md` é **obrigatório** — o agente não prossegue sem ele preenchido
