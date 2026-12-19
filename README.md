# MVP: Análise Exploratória e Pré-processamento em Marketing Analytics

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1e4BRov0ADpQhvY5Kz5c6ZZ5ISBZgB4nX?usp=sharing)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![PUC-Rio](https://img.shields.io/badge/PUC--Rio-Ci%C3%AAncia%20de%20Dados%20%26%20Analytics-navy)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)

**Disciplina:** Análise de Dados e Boas Práticas  
**Curso:** Pós-graduação em Ciência de Dados e Analytics (PUC-Rio)  
**Aluno:** Raphael Santiago Pereira  
**Notebook no Google Colab:** [Abrir MVP_Marketing_Analytics.ipynb no Colab](https://colab.research.google.com/drive/1e4BRov0ADpQhvY5Kz5c6ZZ5ISBZgB4nX?usp=sharing)  
**Repositório GitHub:** https://github.com/saintsago/MVP_Marketing_Analytics

---

## Sumário

1. [Resumo Executivo e Problema de Negócio](#1-resumo-executivo-e-problema-de-negócio)
2. [Hipóteses Investigadas e Principais Resultados](#2-hipóteses-investigadas-e-principais-resultados)
3. [Auditoria de Qualidade da Base e Investigação de Outliers](#3-auditoria-de-qualidade-da-base-e-investigação-de-outliers)
4. [Pipeline de Pré-processamento e Decisões (D1 a D4)](#4-pipeline-de-pré-processamento-e-decisões-d1-a-d4)
5. [Mapa das Visualizações do Notebook](#5-mapa-das-visualizações-do-notebook)
6. [Limitações e Próximos Passos](#6-limitações-e-próximos-passos)
7. [Origem dos Dados e Estrutura do Repositório](#7-origem-dos-dados-e-estrutura-do-repositório)
8. [Como Reproduzir](#8-como-reproduzir)
9. [Escopo e Declaração de Uso de IA](#9-escopo-e-declaração-de-uso-de-ia)

---

## 1. Resumo Executivo e Problema de Negócio

Este repositório reúne o MVP desenvolvido para a disciplina de **Análise de Dados e Boas Práticas** da **Pós-graduação em Ciência de Dados e Analytics da PUC-Rio**. O projeto aplica **Análise Exploratória de Dados (EDA)**, **Segmentação Descritiva (RFM/ROI)** e **Pré-processamento sem vazamento de dados (*data leakage*)** a um problema concreto de **Marketing Analytics / CRM**: compreender os fatores associados à aceitação de ofertas em campanhas de marketing direto e preparar a base para futura modelagem supervisionada de propensão.

### Contexto Econômico da Campanha
Na base analisada, cada contato em campanha possui custo unitário fixo de **3 unidades monetárias** (`Z_CostContact = 3`) e cada aceitação gera receita unitária de **11 unidades monetárias** (`Z_Revenue = 11`). Isso estabelece um ponto de equilíbrio (*breakeven*) mínimo de conversão de:

$$\text{Breakeven} = \frac{3}{11} \approx 27{,}27\%$$

| Indicador (Última Campanha / Disparo Massivo) | Valor Observado (`n = 2.240`) |
| :--- | :---: |
| Clientes contatados | `2.240` |
| Conversões (`Response = 1`) | `334` (`14,91%`) |
| Custo total (`2.240 x 3`) | `6.720` |
| Receita bruta (`334 x 11`) | `3.674` |
| **Resultado líquido** | **`-3.046` (ROI de `-45,3%`)** |

Como o disparo irrestrito opera em prejuízo, identificar perfis de maior propensão e preparar uma base limpa para modelagem orientada a lucro é essencial para viabilizar o retorno das campanhas.

- **Unidade de observação:** 1 linha = 1 cliente cadastrado na base de CRM (`ID`).
- **Objetivo analítico:** (1) auditar a qualidade da base e investigar padrões comportamentais, demográficos, de canais e de retorno financeiro (RFM/ROI) por meio das hipóteses **H1, H2 e H3**; e (2) entregar conjuntos de treino e teste prontos, reprodutíveis e sem vazamento de dados para uma futura tarefa de **classificação binária supervisionada** com alvo `Response`.

---

## 2. Hipóteses Investigadas e Principais Resultados

### Síntese das Hipóteses (H1 a H3)

| Hipótese | Veredito | Evidências Descritivas (`n = 2.240`) | Suporte Estatístico e Sensibilidade (`n = 2.015`) |
| :--- | :--- | :--- | :--- |
| **H1 (Engajamento histórico e Recência / RFM)** | **Sustentada** | A conversão cresce de **8,2%** (`Total_Prev_Cmp = 0`) para **31,1%** (1 campanha), **50,6%** (2), **79,5%** (3) e **90,9%** (4). Por recência, cai **3,6 vezes** do Q1 (`0 a 24d`: `26,5%`) para o Q4 (`75 a 99d`: `7,4%`). | Qui-quadrado: $\chi^2 = 303{,}69$, $p = 5{,}17 \times 10^{-68}$, $V = 0{,}368$ (deduplicado: $V = 0{,}373$). Mann-Whitney `Recency`: $r_{rb} = -0{,}321$ (deduplicado: $-0{,}329$). |
| **H2 (Composição familiar e valor do cliente)** | **Sustentada** | Domicílios sem filhos/adolescentes (`n = 638`) têm gasto mediano de **1.189,50** (média `1.106,03`) e resposta de **26,5%**, contra mediana de **198,00** (média `406,58`) e resposta de **10,3%** entre clientes com filhos (`n = 1.602`). | Mann-Whitney `Total_Spend`: $p = 7{,}30 \times 10^{-108}$, $r_{rb} = +0{,}596$ (deduplicado: $+0{,}605$). Qui-quadrado `Response`: $\chi^2 = 94{,}26$, $V = 0{,}205$ (deduplicado: $V = 0{,}227$). |
| **H3 (Mix de canais e intensidade digital)** | **Parcialmente sustentada** | Respondentes compram muito mais por **Catálogo (`4,20` vs. `2,39`; +75,7%)** e **Web (`5,07` vs. `3,91`; +29,7%)**, com diferença discreta em loja física (`+6,3%`). Já `NumWebVisitsMonth` praticamente não separa `Response` (`5,29` vs. `5,32`), mas correlaciona-se negativamente com `Income` ($\rho = -0{,}64$) e `Total_Spend` ($\rho = -0{,}48$). | Mann-Whitney: Catálogo $r_{rb} = +0{,}372$, Web $r_{rb} = +0{,}278$, Loja $r_{rb} = +0{,}086$ (efeito muito pequeno), Visitas Web $p = 0{,}611$ (deduplicado: $p = 0{,}933$). |

### Destaques de Marketing Analytics (Segmentação RFM/ROI, Demografia e Cesta)
- **Segmentação Descritiva RFM/ROI (`Recency x Tercis de Total_Spend`):** Apenas **1 dos 9 segmentos** (`Recente 0 a 30d x Alto Gasto`, `n = 227`) supera o *breakeven* isoladamente, atingindo **36,1%** de conversão e **lucro líquido de `+221` (ROI de `+32,5%`)**. No extremo oposto, `Inativo 61 a 99d x Baixo Gasto` (`n = 278`) converte apenas **2,2%**, acumulando prejuízo de **`-768` (ROI de `-92,1%`)**.
- **Segmento com engajamento prévio (`Total_Prev_Cmp >= 1`, `n = 463`):** Taxa de resposta de **40,60%** e **lucro líquido de `+679` (ROI de `+48,9%`)**.
- **Perfil demográfico (`Education` e `Marital_Status`):** A escolaridade separa nitidamente a renda (`Basic`: mediana `20.744` vs. `PhD`: `55.212`), embasando a imputação condicional da Decisão D3. No estado civil, clientes sem cônjuge/companheiro (`Widow`: `24,7%`; `Single`: `22,1%`; `Divorced`: `20,7%`) convertem praticamente o **dobro** de clientes em união (`Married`: `11,3%`; `Together`: `10,3%`), apesar de gastos médios semelhantes.
- **Mix de produtos (*Gold* vs. Regulares):** Respondentes gastam `+86,8%` a mais em Vinhos, `+103,5%` em Carnes e `+50,0%` em produtos *Gold* (`61,45` vs. `40,97`), mas o crescimento ainda maior dos itens regulares reduz a fatia relativa de *Gold* no volume total de gasto de `7,60%` para `6,22%`.

---

## 3. Auditoria de Qualidade da Base e Investigação de Outliers

A análise segue rigorosamente a ordem exploratória correta: primeiro apresentam-se as **estatísticas descritivas completas** (Seção 3.2: mínimo, Q1, mediana, moda, média, Q3, desvio-padrão, máximo e assimetria) e, a partir dos desvios revelados nessas medidas, executa-se a **detecção formal de outliers pela regra de Tukey (`1,5 * IQR`) e investigação individual dos registros** (Seção 3.3), sem remover nenhum dado durante a EDA.

| Diagnóstico na Base Bruta (`2.240 x 29`) | Ocorrências | Classificação e Conduta |
| :--- | :---: | :--- |
| Ausentes em `Income` (única coluna com `NaN`) | `24` (`1,07%`) | Imputação condicional por `Education` no treino (D3) + *flag* `Income_Missing`. |
| Duplicatas ocultas ignorando `ID` (28 atributos idênticos) | `182` | Removidas mantendo 1ª ocorrência para evitar vazamento treino/teste (D1). |
| Pares com 27 preditores idênticos e `Response` oposto (`0` vs. `1`) | `19` pares (`38` linhas) | Removidos integralmente por ambiguidade de rótulo e vazamento (D1). |
| Duplicata adicional revelada após padronizar `Alone -> Single` | `1` (`ID 92` e `3312`) | Removida após padronização semântica (D2). |
| Outliers inferiores em `Year_Birth` (`< 1932`, regra IQR) | `3` (`1893`, `1899`, `1900`) | Erros cadastrais inequívocos (idades 114 a 121 em 2014); removidos (D1). |
| Outliers superiores em `Income` (`> 118.350,50`, regra IQR) | `8` (`153k` a `666k`) | Investigados individualmente: **1 erro sentinela** (`666.666`, removido em D1) e **7 perfis de alta renda** (`153.924` a `162.397`, preservados). |
| Colunas constantes (`Z_CostContact = 3`, `Z_Revenue = 11`) | `2` | Usadas na análise econômica (ROI) e removidas da matriz preditiva (D1). |
| Categorias raras/ruidosas em `Marital_Status` | `7` (`Alone/Absurd/YOLO`) | `YOLO` (2) já eliminado como par contraditório; `Alone -> Single` e `Absurd -> Other` (D2). |
| Inconsistências pontuais de canal (`Total_Spend > 0` com `Total_Purchases == 0`) | `6` | Documentadas como limitação do CRM, sem descarte arbitrário. |

---

## 4. Pipeline de Pré-processamento e Decisões (D1 a D4)

```mermaid
flowchart LR
    A["df_raw<br/>(2.240 x 29)"] --> B["D1: Limpeza Seletiva<br/>(2.016 x 26)"]
    B --> C["D2: Padronizacao + Features<br/>(2.015 x 33)"]
    C --> D["Split Estratificado 80/20<br/>(SEED = 42)"]
    D --> E["Treino: 1.612<br/>Fit D3 (Imputacao) + D4 (OHE/RobustScaler)"]
    D --> F["Teste: 403<br/>Transform apenas com parametros do Treino"]
    E --> G["X_train_ready<br/>(1.612 x 38 | 0 NaN)"]
    F --> H["X_test_ready<br/>(403 x 38 | 0 NaN)"]
```

### Resumo das Decisões Documentadas (com Comparações Efetivas de Alternativas)

| Decisão | Problema / Necessidade | Comparação de Alternativas | Opção Escolhida e Verificação |
| :---: | :--- | :--- | :--- |
| **D1** | Duplicatas ocultas, 19 pares contraditórios, erros de registro (`Year_Birth`, `Income = 666.666`) e colunas constantes. | Base bruta vs. corte estatístico `1,5 * IQR` (`<= 118.358`) vs. limpeza guiada por domínio (`Income < 200.000`). | **Limpeza guiada por domínio:** reduz assimetria de `Income` de `6,76` para `0,37` e DP de `25.173,08` para `21.638,13`, preservando os 7 clientes de alta renda (`153k a 162k`) e mantendo `Response` estável (`14,58%`). |
| **D2** | Categorias raras (`Alone`, `Absurd`), `2n Cycle`, data em texto e sinais de Marketing pulverizados. | Manter atributos brutos vs. padronização semântica + engenharia de 9 variáveis sem uso do alvo. | **Padronização + 9 atributos:** `Age_2014`, `Tenure_Days` (corte fixo `2014-06-29`), `Total_Spend`, `Total_Purchases`, `Total_Prev_Cmp`, `Total_Children`, `Has_Children`, `Share_Wines`, `Share_Gold`. Revela e remove 1 duplicata adicional (`2.015` perfis únicos). |
| **D3** | `24` valores ausentes em `Income` (`22` treino / `2` teste). | Remoção de linhas vs. Mediana Global do treino vs. Mediana Condicional por `Education` no treino. | **Mediana Condicional no treino + `Income_Missing`:** preserva o gradiente socioeconômico (`Basic`: `21.063` vs. `PhD`: `54.939`), aproxima a média original (`52.036,76 -> 52.033,58`) e zera ausentes sem vazamento. |
| **D4** | Variáveis categóricas, escalas muito distintas e forte assimetria nos gastos. | `StandardScaler` vs. `RobustScaler` no treino; `OneHotEncoder(drop=None)` vs. `drop="first"`. | **`Education_Ord` + `OneHotEncoder(drop=None)` + `RobustScaler` nas 22 variáveis com `IQR > 0`:** mediana `0,00` e IQR `1,00` exatos nas 22 colunas escalonadas (mantendo binárias, `Education_Ord` e `Total_Prev_Cmp`, que tem `IQR = 0`, sem distorção). |

### Verificação Consolidada Antes vs. Depois

| Versão dos Dados | Linhas | Colunas | Ausentes | Não-Numéricas | Duplicatas (atributos) | Sobreposição Treino/Teste |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Base Bruta (`df_raw` preservada) | `2.240` | `29` | `24` | `3` | `182` | N/A |
| 2. Base Limpa e Enriquecida (`df_feat`) | `2.015` | `33` | `24` | `2` | `0` | N/A |
| 3. Treino Pronto (`X_train_ready`) | `1.612` | `38` | `0` | `0` | `0` | **`0` perfis** |
| 4. Teste Pronto (`X_test_ready`) | `403` | `38` | `0` | `0` | `0` | **`0` perfis** |

### Técnicas Avaliadas e Justificadamente Não Aplicadas (Seção 4.6)
- **SMOTE / *undersampling*:** não aplicado para preservar probabilidades calibradas necessárias à decisão de ROI (`p > 27,27%`); eventual uso futuro de `class_weight` também exigirá recalibração pós-ajuste.
- **PCA:** não aplicado para manter a interpretabilidade direta das 38 variáveis de negócio para equipes de CRM/Marketing.
- **Exclusão de *heavy buyers* (outliers legítimos de gasto/renda):** não aplicada, pois a cauda superior concentra parcela central da receita e das conversões.

---

## 5. Mapa das Visualizações do Notebook

| Figura | Seção | Conteúdo e Papel Analítico |
| :---: | :---: | :--- |
| **Figura 1** | 3.4 | Taxa de aceitação nas 6 campanhas frente ao *breakeven* (`27,27%`) + distribuição de classes do alvo `Response`. |
| **Figura 2** | 3.5 | Distribuições de `Income`, `Age_2014`, `Total_Spend` e `Recency` (evidenciando erros cadastrais vs. assimetria estrutural). |
| **Figura 3** | 3.5 | Perfil demográfico: boxplot de `Income` por `Education` (base visual para D3) e taxa de resposta por `Marital_Status`. |
| **Figura 4** | 3.5 | **H1:** Taxa de resposta por campanhas anteriores aceitas (`Total_Prev_Cmp`) e por quartis de recência (`Recency`). |
| **Figura 5** | 3.5 | **H2:** Boxplot de `Total_Spend` e taxa de resposta por quantidade de filhos/adolescentes no domicílio. |
| **Figura 6** | 3.5 | **H3:** Média de compras por canal/visitas Web e gasto médio por categoria de produto (respondentes vs. não respondentes). |
| **Figura 7** | 3.5 | Matriz de correlação de Spearman das principais variáveis demográficas, comportamentais (RFM), de canais e alvo. |
| **Figura 8** | 3.6 | Matriz descritiva RFM (`Recency x Tercis de Total_Spend`): taxa de conversão (%) e lucro líquido por segmento. |
| **Figura 9** | 4.5 | Verificação visual Antes vs. Depois: `Income` antes/depois de D1 e `StandardScaler` vs. `RobustScaler` em D4. |

---

## 6. Limitações e Próximos Passos

### Limitações Principais
1. **Caráter observacional:** as análises medem associações históricas e não provam causalidade; sem grupo de controle aleatorizado (*holdout*), não se separa conversão incremental de conversão orgânica.
2. **Recorte temporal e contexto:** cadastros entre **2012 e 2014**, sem identificação de moeda, geografia, canal de disparo ou teor promocional das 6 campanhas.
3. **Granularidade bienal e ruídos de CRM:** os gastos somam 2 anos sem série mensal (impedindo análise de sazonalidade ou coorte) e a base original exigiu limpeza de ~10% dos registros por duplicidade e conflitos de rótulo.

### Próximos Passos Coerentes (Estratégia em Duas Camadas)
1. **Modelagem supervisionada de propensão (`Response`):** comparar Regressão Logística regularizada, Random Forest e Gradient Boosting em validação cruzada estratificada sobre `X_train_ready`, priorizando **PR-AUC** e **calibração de probabilidades** (Brier Score / curvas de calibração).
2. **Otimização de limiar orientada a lucro (ROI):** acionar clientes cuja probabilidade calibrada exceda o ponto de equilíbrio ($p > 27{,}27\%$), avaliando o lucro líquido final no conjunto de teste (`X_test_ready`, `y_test`) apenas ao final.
3. **Sensibilidade de codificação e colinearidade:** testar em validação cruzada `Education_Ord` vs. OHE em `Education`, transformação `log1p` em `Mnt*` e remoção de redundância entre totais e parcelas em modelos lineares.
4. **Segmentação não supervisionada para personalização criativa:** combinar o modelo de propensão (*quem* impactar) com clusterização (ex.: K-Means) para definir *qual oferta, canal e mensagem* enviar a cada perfil comportamental.
5. **Experimentação controlada (Teste A/B / *Uplift Modeling*):** reservar grupo de controle em produção para mensurar ganho incremental real.

---

## 7. Origem dos Dados e Estrutura do Repositório

- **Origem acadêmica e caso de negócio:** base disponibilizada originalmente pelo **Dr. Omar Romero-Hernandez** para programas de *Business Analytics*, amplamente difundida no Brasil pelo desafio técnico de *Data / Business Analyst* do **iFood** e publicada em domínio público (**CC0**) no Kaggle em [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).
- **Período:** cadastros de `2012-07-30` a `2014-06-29`, com gastos acumulados dos últimos 2 anos (`2.240` linhas x `29` colunas, separador `;`).
- **Carga reprodutível:** o notebook carrega automaticamente `data/marketing_campaign.csv` quando executado localmente ou realiza o download direto via URL pública do GitHub em ambiente novo do **Google Colab**, sem credenciais ou upload manual.

```text
.
├── MVP_Marketing_Analytics.ipynb   # Relatório executável completo (48 células, 9 figuras, D1 a D4, checklist)
├── data/
│   └── marketing_campaign.csv      # Base original (2.240 registros x 29 colunas, separador ';')
├── requirements.txt                # Dependências Python utilizadas
├── .gitignore                      # Arquivos temporários ignorados pelo Git
└── README.md                       # Documentação completa do projeto
```

---

## 8. Como Reproduzir

### Opção 1: Google Colab (Recomendado)
1. Acesse diretamente pelo link público: [MVP_Marketing_Analytics.ipynb no Google Colab](https://colab.research.google.com/drive/1e4BRov0ADpQhvY5Kz5c6ZZ5ISBZgB4nX?usp=sharing).
2. Execute todas as células na ordem (*Ambiente de execução → Executar tudo*).
3. Nenhuma autenticação no Kaggle ou upload manual de arquivo é necessário.

### Opção 2: Execução Local
```bash
git clone https://github.com/saintsago/MVP_Marketing_Analytics.git
cd MVP_Marketing_Analytics
pip install -r requirements.txt
jupyter notebook MVP_Marketing_Analytics.ipynb
```

---

## 9. Escopo e Declaração de Uso de IA

Conforme os requisitos da disciplina, o trabalho encerra-se na preparação dos dados para modelagem futura (sem treinamento ou comparação de modelos). Ferramentas de Inteligência Artificial foram utilizadas exclusivamente como apoio técnico na construção de funções em Python e na formatação dos gráficos.
