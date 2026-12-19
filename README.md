# MVP: Análise Exploratória e Pré-processamento em Marketing Analytics

**Disciplina:** Análise de Dados e Boas Práticas  
**Curso:** Pós-graduação em Ciência de Dados e Analytics (PUC-Rio)  
**Aluno:** Raphael Santiago Pereira  
**Google Colab:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1e4BRov0ADpQhvY5Kz5c6ZZ5ISBZgB4nX?usp=sharing) ([Abrir notebook no Colab](https://colab.research.google.com/drive/1e4BRov0ADpQhvY5Kz5c6ZZ5ISBZgB4nX?usp=sharing))

Este repositório apresenta o MVP desenvolvido para a disciplina de **Análise de Dados e Boas Práticas** da **Pós-graduação em Ciência de Dados e Analytics da PUC-Rio**, dedicado à **Análise Exploratória de Dados (EDA)**, **Segmentação Descritiva (RFM/ROI)** e **Pré-processamento sem vazamento de dados (*data leakage*)** aplicados a um problema real de **Marketing Analytics / CRM**: compreender os fatores associados à aceitação de ofertas em campanhas de marketing direto e preparar a base para futura modelagem supervisionada de propensão (`Response`).

---

## 🎯 Problema de Negócio e Relevância

Na base analisada, cada contato em campanha possui custo unitário fixo de **3 unidades monetárias** (`Z_CostContact = 3`) e cada conversão gera receita unitária de **11 unidades monetárias** (`Z_Revenue = 11`). Isso define um ponto de equilíbrio (*breakeven*) de **27,27%** de conversão ($3 / 11$).

- **Diagnóstico econômico inicial:** Na base completa (`n = 2.240`), a taxa global de resposta na última campanha (`Response`) foi de **14,91%** (`334` conversões), resultando em **prejuízo líquido de `-3.046` unidades monetárias (ROI de `-45,3%`)** sob disparo irrestrito.
- **Unidade de observação:** 1 linha = 1 cliente cadastrado na base de CRM (`ID`).
- **Objetivo analítico:** (1) Investigar padrões comportamentais, demográficos, de canais e de retorno econômico (RFM/ROI) por meio das hipóteses **H1, H2 e H3**; e (2) preparar conjuntos de treino e teste limpos, codificados, escalonados e livres de vazamento para uma futura tarefa de **classificação binária supervisionada** com alvo `Response`.

---

## 📊 Principais Resultados da Análise Exploratória

| Hipótese | Veredito | Principais Evidências Verificadas |
| :--- | :--- | :--- |
| **H1 (Engajamento histórico e Recência / RFM)** | **Sustentada** | A conversão sobe de **8,2%** (`Total_Prev_Cmp = 0`) para **31,1%** (1 campanha), **50,6%** (2), **79,5%** (3) e **90,9%** (4) ($\chi^2 = 303{,}69$, $p = 5{,}17 \times 10^{-68}$, $V = 0{,}368$). Por recência, cai **3,6 vezes** entre o Q1 (`0 a 24d`: `26,5%`) e o Q4 (`75 a 99d`: `7,4%`) ($r_{rb} = -0{,}321$). Padrão confirmado na base deduplicada (`n = 2.015`, $V = 0{,}373$). |
| **H2 (Composição familiar e valor do cliente)** | **Sustentada** | Clientes sem filhos/adolescentes (`n = 638`) têm gasto mediano de **1.189,50** e resposta de **26,5%**, contra mediana de **198,00** e resposta de **10,3%** entre clientes com filhos (`n = 1.602`) ($r_{rb} = +0{,}596$ em gasto; $\chi^2 = 94{,}26$, $V = 0{,}205$ em resposta; $V = 0{,}227$ na base deduplicada). |
| **H3 (Mix de canais e intensidade digital)** | **Parcialmente sustentada** | Respondentes compram muito mais por **Catálogo (+75,7%**, $r_{rb} = +0{,}372$) e **Web (+29,7%**, $r_{rb} = +0{,}278$), com efeito pequeno em loja física ($r_{rb} = +0{,}086$). Em contraste, `NumWebVisitsMonth` não separa diretamente `Response` (`5,29` vs. `5,32`; $p = 0{,}611$; $p = 0{,}933$ na base deduplicada), mas apresenta correlação negativa forte com `Income` ($\rho = -0{,}64$) e `Total_Spend` ($\rho = -0{,}48$). |

### Destaques Complementares de Marketing Analytics (Segmentação RFM/ROI e Perfil Demográfico)
- No cruzamento descritivo `Recency × Tercis de Total_Spend`, **apenas 1 dos 9 segmentos** (`Recente (0 a 30d) × Alto Gasto`, `n = 227`) supera o *breakeven* isoladamente, atingindo **36,1%** de conversão e **lucro líquido de `+221` (ROI de `+32,5%`)**, enquanto `Inativo (61 a 99d) × Baixo Gasto` (`n = 278`) converte apenas **2,2%** (prejuízo de `-768`; ROI de `-92,1%`).
- No segmento com ao menos uma campanha anterior aceita (`Total_Prev_Cmp >= 1`, `n = 463`), a conversão atinge **40,60%** com **lucro líquido de `+679` (ROI de `+48,9%`)**.
- No perfil demográfico, clientes sem cônjuge/companheiro (`Widow`: `24,7%`; `Single`: `22,1%`; `Divorced`: `20,7%`) convertem praticamente o **dobro** de clientes em união (`Married`: `11,3%`; `Together`: `10,3%`), e a escolaridade separa fortemente a renda (`Basic`: mediana `20.744` vs. `PhD`: `55.212`), fundamentando a imputação condicional de `Income` na Decisão D3.

---

## 🔧 O Que Foi Feito na Auditoria e no Pré-processamento (Decisões D1 a D4)

A etapa exploratória apresenta primeiro as **estatísticas descritivas completas** (Seção 3.2: mínimo, Q1, mediana, moda, média, Q3, DP, máximo e assimetria) e, a partir delas, executa a **detecção estatística de outliers via regra `1,5 * IQR` e investigação individual dos registros** (Seção 3.3) sem remover dados na EDA. Somente na Seção 4 aplicam-se as transformações justificadas:

1. **D1: Limpeza seletiva guiada por domínio (comparada ao corte automático 1,5×IQR):**
   - Remoção de **182 duplicatas ocultas** (idênticas nos 28 atributos exceto `ID`), **19 pares (38 linhas)** com 27 atributos idênticos e rótulo `Response` contraditório (`0` vs. `1`), **3 erros de registro** em `Year_Birth` (abaixo do limite IQR `1932`: `1893`, `1899`, `1900`), **1 valor sentinela** com regra fixa de domínio (`Income >= 200.000`, removendo `666.666`), identificador `ID` e 2 colunas constantes (`Z_CostContact`, `Z_Revenue`).
   - **Preservação** dos 7 perfis de alta renda (`153.924` a `162.397`), reduzindo a assimetria de `Income` de **6,76** para **0,37** (documentando também 6 inconsistências pontuais do CRM com gasto > 0 e zero compras nos canais).
2. **D2: Padronização categórica e engenharia de atributos de Marketing:**
   - Consolidação semântica de `Marital_Status` (`Alone` → `Single`; `Absurd`/`YOLO` → `Other`, ficando `Other` com os 2 registros `Absurd`, pois ambos os `YOLO` já haviam sido removidos em D1 como par contraditório) e `Education` (`2n Cycle` → `Master`), revelando e removendo **1 duplicata adicional** (`2.015` perfis únicos finais).
   - Criação de 9 atributos de Marketing Science (`Age_2014`, `Tenure_Days` com data de corte fixa `2014-06-29`, `Total_Spend`, `Total_Purchases`, `Total_Prev_Cmp`, `Total_Children`, `Has_Children`, `Share_Wines`, `Share_Gold`) sem uso do alvo `Response`, acompanhada de verificação de sensibilidade das hipóteses na base limpa.
3. **Divisão estratificada Treino/Teste (80/20, `SEED = 42`):**
   - Executada **antes** de imputação, codificação e escalonamento (`1.612` treino / `403` teste; taxa de `Response` preservada em `14,58%` / `14,64%`; **0 perfis sobrepostos** entre treino e teste).
4. **D3: Imputação condicional de `Income` (comparada à mediana global):**
   - Imputação dos 24 ausentes (`22` treino / `2` teste) pela mediana de `Income` por `Education` aprendida exclusivamente no treino (`Basic`: `21.063` vs. `PhD`: `54.939`), acompanhada da *flag* `Income_Missing` e da análise do *trade-off* frente à mediana global.
5. **D4: Codificação e escalonamento (`RobustScaler` comparado ao `StandardScaler`):**
   - Codificação ordinal explícita em `Education_Ord`, `OneHotEncoder(drop=None, handle_unknown="ignore")` para `Marital_Status` e `RobustScaler` aplicado às **22 variáveis numéricas contínuas/de contagem com `IQR > 0`** (mantendo binárias, `Education_Ord` e `Total_Prev_Cmp`, que possui `IQR = 0`, fora do escalonamento), todos ajustados apenas no treino (`38` colunas finais, `0` ausentes, `0` não-numéricas).
6. **Decisões de manutenção documentadas (Seção 4.6):**
   - Justificativa explícita para **não** aplicar SMOTE/balanceamento (preservação de probabilidades calibradas para o corte econômico `p > 27,27%`, observando que eventual uso futuro de `class_weight` também exige recalibração), **não** aplicar PCA (preservação de interpretabilidade de negócio) e **não** remover valores extremos legítimos de gastos (*heavy buyers*).

---

## 📂 Estrutura do Repositório

```text
.
├── MVP_Marketing_Analytics.ipynb   # Relatório executável completo (EDA, 9 figuras, D1 a D4, checklist)
├── data/
│   └── marketing_campaign.csv      # Base original (2.240 registros x 29 colunas, separador ';')
├── requirements.txt                # Dependências Python utilizadas
├── .gitignore                      # Arquivos temporários ignorados pelo Git
└── README.md                       # Documentação geral do projeto
```

---

## 📚 Fonte e Origem dos Dados

- **Origem acadêmica / caso de negócio:** Disponibilizada originalmente pelo **Dr. Omar Romero-Hernandez** para programas de *Business Analytics*, amplamente difundida no Brasil pelo desafio técnico de *Data / Business Analyst* do **iFood** e publicada em domínio público (**CC0**) no Kaggle em [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).
- **Período:** Cadastros de `2012-07-30` a `2014-06-29`, com gastos acumulados dos últimos 2 anos.
- **Carga reprodutível:** O notebook detecta automaticamente o arquivo local (`data/marketing_campaign.csv`) ou baixa os dados diretamente de um espelho público no GitHub quando executado em ambiente limpo no **Google Colab**, sem credenciais ou upload manual.

---

## 🚀 Como Reproduzir

### Opção 1: Google Colab (Recomendado)
1. Acesse o notebook diretamente pelo link do Google Colab: [MVP_Marketing_Analytics.ipynb no Google Colab](https://colab.research.google.com/drive/1e4BRov0ADpQhvY5Kz5c6ZZ5ISBZgB4nX?usp=sharing).
2. Execute todas as células na ordem (*Ambiente de execução → Executar tudo*).
3. Não é necessário fazer login no Kaggle nem subir arquivos manuais.

### Opção 2: Execução Local
```bash
pip install -r requirements.txt
jupyter notebook MVP_Marketing_Analytics.ipynb
```

---

## 📝 Escopo e Declaração de Uso de IA

Conforme os requisitos da disciplina, o trabalho encerra-se na preparação dos dados para modelagem futura (sem treinamento ou comparação de modelos). Ferramentas de Inteligência Artificial foram utilizadas exclusivamente como apoio técnico na construção de funções em Python e na formatação dos gráficos.
