# Dados

## `raw/` (não versionado)
Os notebooks esperam estes arquivos, que **não** são publicados porque contêm os textos integrais das narrativas do Museu da Pessoa:

| Arquivo | Conteúdo |
|---|---|
| `stories.xlsx` | Coleta original: `title`, `content` |
| `stories_corrigidos.xlsx` | Após limpeza e remoção de duplicatas (89 narrativas) |
| `stories_enriched.xlsx` | `stories.xlsx` + colunas geradas pelo LLM (notebook 03) |

**Origem:** histórias de vida com profissão "professor" no [Museu da Pessoa](https://museudapessoa.org/), coletadas em março de 2025 com Selenium (17 páginas de resultados). Para cada história foram coletados o título, a aba "Bio" e a aba "Íntegra", depois unidos na coluna `content`.

## `resultados/` (versionado)
Saídas derivadas, **sem os textos**:

| Arquivo | Colunas |
|---|---|
| `clusters_sentimento.csv` | `title`, `cluster`, `sentimento`, `x`, `y` (UMAP) |
| `perfis_emocionais_llm.csv` | `title`, `sentimento`, `perfil_emocional`, `temas`, `tom`, `intencao` (83 narrativas, sem duplicatas; rótulos do LLM revisados manualmente) |
