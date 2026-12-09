# Narrativas docentes com PLN

**Processamento de linguagem natural para compreender narrativas de desenvolvimento profissional docente**

Este repositório analisa 89 histórias de vida de professores com PLN e aprendizado de máquina. Os textos são públicos e vêm do [Museu da Pessoa](https://museudapessoa.org/). As técnicas usadas são *embeddings* contextuais (BERTimbau), clusterização (K-Means), extração de palavras-chave (KeyBERT), análise de sentimento e rotulação de perfis emocionais com apoio de LLM. Os resultados automáticos são interpretados à luz da pesquisa (auto)biográfica em educação.

> Trabalho de Conclusão de Curso do MBA em Data Science e Analytics (USP/ESALQ, 2025).
> Autora: **Tamar Genz Gaulke**, doutora em Educação Musical (UFRGS) e professora da UFRN. Orientador: Lauro Marques Vicari.

*English summary: NLP pipeline (BERTimbau embeddings → K-Means → KeyBERT → sentiment → LLM-assisted emotional profiling) applied to 89 Brazilian teachers' life stories, combining computational analysis with qualitative (auto)biographical interpretation.*

---

## Pergunta de pesquisa
Quais padrões temáticos e emocionais aparecem quando professores narram suas trajetórias? E como técnicas de PLN podem apoiar, sem substituir, a leitura qualitativa dessas narrativas?

## Pipeline

```
Museu da Pessoa ──(Selenium)──▶ 89 narrativas
      │
      ├─ 01 · Exploração: tokenização, stopwords, lematização (spaCy) → nuvem de palavras
      │
      ├─ 02 · BERTimbau (mean pooling) → K-Means (k = 7) → KeyBERT → UMAP 2D
      │        └─ polaridade: nlptown/bert-base-multilingual-uncased-sentiment
      │
      └─ 03 · LLM (gpt-3.5-turbo) sugere perfil emocional, temas, tom e intenção
               → revisão manual dos rótulos → cruzamento com clusters
```

| Etapa | Ferramentas |
|---|---|
| Coleta e pré-processamento | Selenium, pandas, NLTK, spaCy |
| Representação semântica | `transformers`, BERTimbau (`neuralmind/bert-base-portuguese-cased`) |
| Clusterização e validação | scikit-learn (K-Means, Silhouette, Davies-Bouldin), UMAP |
| Palavras-chave | KeyBERT (`distiluse-base-multilingual-cased-v1`) |
| Sentimento | `nlptown/bert-base-multilingual-uncased-sentiment` |
| Perfis emocionais | OpenAI API (rótulos sugeridos) + revisão manual e interpretação qualitativa |

## Principais resultados

### Sete agrupamentos temáticos

![Clusters em 2D (UMAP)](figures/clusters_umap.png)

| Cluster | Textos | Leitura qualitativa | Palavras-chave (KeyBERT) |
|---|---|---|---|
| 0 | 15 | Identidade docente e cultural | historiador professor · sou professor · professor poeta |
| 1 | 11 | Memórias de infância e natureza | natureza era · alegria humana · cachoeira |
| 2 | 2 | Voluntariado e engajamento comunitário | trabalho voluntário · voluntário |
| 3 | 15 | Infância e personagens marcantes | minha infância · esses personagens · infância passada |
| 4 | 15 | Memória institucional e histórica | professor 1940 · data comemorativa · professor fundador |
| 5 | 29 | Histórias de vida, família e identidade docente | pequeno bebê · do parto · (ser professor) |
| 6 | 2 | Expressão poética e artística | marcas · eu sou |

**Escolha de k:** o cotovelo aparece entre 7 e 9. Com k = 7, Silhouette = 0,075 e Davies-Bouldin = 2,20 (ver `figures/`). A separação é modesta, o que é esperado em textos longos e heterogêneos. Por isso a leitura qualitativa foi decisiva para interpretar os grupos.

### Sentimento e perfis emocionais
- Polaridade automática (n = 89): **59 positivas (66%), 25 negativas (28%), 5 neutras (6%)**.
  *Nota:* o texto do TCC informa 63% / 27% / 5% / 5% sem classificação. Esses percentuais foram calculados sobre o arquivo enriquecido, com 93 linhas (incluindo registros duplicados e 4 textos longos não classificados). Aqui os valores foram recalculados sobre o conjunto final, sem duplicatas.
- Os perfis emocionais foram **sugeridos pelo LLM e revisados manualmente pela autora**, com categorização inspirada na Teoria Fundamentada (Charmaz) e na pesquisa (auto)biográfica.
- Os perfis emocionais mais frequentes são **alegria, gratidão e esperança**, seguidos de saudade, orgulho e nostalgia.

![Top 10 perfis emocionais por cluster](figures/top10_perfis_emocionais_por_cluster.png)

### O que a leitura humana acrescenta
O classificador de polaridade reduz cada narrativa a um único rótulo. A leitura qualitativa mostrou textos com sentimentos positivos e negativos ao mesmo tempo, além de metáforas e ironia que o modelo não capta. A conclusão é que **PLN serve para mapear tendências em escala, e a interpretação continua humana**.

## Aplicações
- Monitorar continuamente experiências docentes em diários, relatórios e *feedbacks* de formação.
- Montar painéis de bem-estar e de necessidades formativas para redes de ensino.
- Servir de base para ferramentas de escuta e apoio a professores.

## Limitações
- O corpus é pequeno (89 textos) e não foi produzido para pesquisa sobre docência: são histórias de vida de pessoas cadastradas como "professor".
- Textos longos são truncados em 512 tokens no BERT e no classificador de sentimento.
- Os clusters têm baixa separação (Silhouette ≈ 0,07). As palavras-chave por cluster são sensíveis a textos dominantes; o cluster 5 é um exemplo.
- O classificador de polaridade foi treinado em avaliações de produtos, não em narrativas.
- Os rótulos sugeridos pelo LLM variam entre execuções (`temperature = 0.7`), daí a revisão manual.
- A figura de perfis emocionais foi gerada a partir do arquivo enriquecido original, que contém alguns registros duplicados. As contagens podem estar levemente infladas. O CSV publicado (`perfis_emocionais_llm.csv`) já está sem duplicatas (83 narrativas com perfil).

## Estrutura

```
notebooks/
  01_exploracao_nuvem_de_palavras.ipynb
  02_embeddings_clusters_sentimento.ipynb
  03_perfis_emocionais_llm.ipynb
data/
  raw/          ← textos brutos (não versionados; ver data/README.md)
  resultados/   ← saídas derivadas, sem os textos
figures/
```

## Como reproduzir

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download pt_core_news_sm
export OPENAI_API_KEY="..."   # só para o notebook 03
jupyter lab
```

Os textos brutos precisam ser obtidos à parte. Veja [data/README.md](data/README.md).

## Ética e dados
Os textos são de acesso público no Museu da Pessoa. Este repositório **não redistribui** as narrativas. Publica apenas títulos e resultados derivados (cluster, sentimento, coordenadas, perfis). Nenhuma pessoa é identificada nas análises.

## Referência

GAULKE, T. G.; VICARI, L. M. *Processamento de linguagem natural como recurso para compreensão de narrativas de desenvolvimento profissional docente*. TCC (MBA em Data Science e Analytics), USP/ESALQ, 2025.
