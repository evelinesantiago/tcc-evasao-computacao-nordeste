# TCC Eveline: evasão em cursos de Computação/TIC no Nordeste (2019 a 2024)

Classifica cursos de Computação/TIC do Nordeste em evasão alta ou baixa, usando os microdados do Censo da Educação Superior (INEP) de 2019 a 2024. A evasão é calculada pela fórmula do Instituto Semesp. Cinco algoritmos são comparados (Regressão Logística, Árvore de Decisão, Floresta Aleatória, Naive Bayes e Gradient Boosting), e o SHAP é usado para interpretar o de maior AUC (Floresta Aleatória). O estudo de caso é o campus de Quixadá, comparado às médias do Ceará e do Nordeste.

## Estrutura

| Pasta | O que tem |
|---|---|
| `1_dados_brutos/` | Microdados originais do INEP (não estão no repositório, ver abaixo), um subdiretório por ano (`microdados_censo_da_educacao_superior_AAAA/dados`), com o arquivo de cursos e o de instituições, e os dicionários de dados |
| `2_dados_tratados/` | `df_ti_presencial_nordeste_2019_2024.csv`: a base final (Computação/TIC, presencial, Nordeste, 2.502 curso-ano). Em `por_ano/` fica só o `df_nordeste_2019.csv`, como exemplo dos arquivos intermediários já filtrados e com a localização completada; os de 2020 a 2024 passam do limite de tamanho do GitHub e são gerados pelos notebooks de `1_preparar_por_ano` |
| `3_notebooks/1_preparar_por_ano/` | `analise_2019` a `analise_2024`: leem o microdado de cada ano, filtram o Nordeste, completam a localização com o arquivo de instituições quando ela está vazia no arquivo de cursos e geram `df_nordeste_AAAA.csv` |
| `3_notebooks/2_modelagem/` | `evasao_ti_nordeste_2019_2024.ipynb`: **o notebook principal do TCC** (junta os anos, calcula a taxa Semesp, monta a base curso-ano, treina e avalia os modelos, SHAP e, na Seção 7, os apêndices e o estudo de caso de Quixadá). Também traz análises complementares: rede × localização, regiões metropolitanas, idade dos cursos (3.2 a 3.6), intervalos de confiança, matrizes de confusão de todos os modelos e validação dos hiperparâmetros (4.10 a 4.14), referências no cenário de 25% (5.1), sentido do efeito no SHAP (6.4) e conferências nos microdados originais (7.9 e 7.10) |
| `3_notebooks/3_descritiva/` | `analise_2019-2024.ipynb`: análise descritiva (capital × interior, fluxo, público e privado) |
| `4_resultados/tabelas/` e `figuras/` | Saídas que vão para o texto |

## Dados

Os microdados do Censo da Educação Superior são públicos e estão no portal do INEP: https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-da-educacao-superior. Baixe as edições de 2019 a 2024 e descompacte cada uma em `1_dados_brutos/microdados_censo_da_educacao_superior_AAAA/`. A base tratada (`2_dados_tratados/df_ti_presencial_nordeste_2019_2024.csv`) já está no repositório, mas o notebook principal também lê os arquivos de instituições do INEP (para os nomes das instituições nos apêndices), então os microdados são necessários para rodá-lo inteiro.

## Fluxo dos dados

```
1_dados_brutos  ->  1_preparar_por_ano  ->  2_dados_tratados/por_ano
                                              ->  2_modelagem  ->  2_dados_tratados/df_ti_presencial...csv
                                                                ->  tabelas de desempenho
3_descritiva usa a base tratada e gera tabelas e figuras em 4_resultados
```

## Bibliotecas necessárias

Testado com Python 3.14.7. Para instalar as bibliotecas:

`pip install -r requirements.txt`

- `pandas` e `numpy`: leitura e tratamento dos microdados do Censo
- `scikit-learn`: os cinco modelos de classificação e as métricas (acurácia, precisão, revocação, F1, AUC)
- `matplotlib` e `seaborn`: os gráficos (capital x interior, matriz de confusão, importância das variáveis)
- `shap`: interpretabilidade da Floresta Aleatória (Seção 6)

O SMOTE do cenário complementar foi implementado no próprio notebook de modelagem, seguindo Chawla et al. (2002); não vem de nenhuma biblioteca.

As versões exatas estão em `requirements.txt`.
