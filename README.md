# heloc-streamlit: previsão de risco de crédito

Aplicação em **Streamlit** que classifica um cliente como de **alto** ou **baixo risco de inadimplência**, a partir de 23 indicadores do histórico de crédito. O modelo é uma **Random Forest** treinada com o dataset público **HELOC**.

**Aplicação online:** https://heloc-app-izyqsjdna9yn798vhevto4.streamlit.app/

> Projeto educacional de ciência de dados e crédito. Não é uma ferramenta de decisão de crédito real.

---

## Sumário

1. [Contexto](#contexto)
2. [O que o projeto entrega](#o-que-o-projeto-entrega)
3. [Estrutura do repositório](#estrutura-do-repositório)
4. [Como o pipeline funciona](#como-o-pipeline-funciona)
5. [As 23 variáveis do formulário](#as-23-variáveis-do-formulário)
6. [Como rodar](#como-rodar)
7. [Pontos de atenção](#pontos-de-atenção)
8. [Próximos passos](#próximos-passos)

---

## Contexto

**HELOC** significa *Home Equity Line of Credit*: uma linha de crédito rotativa concedida com o imóvel do cliente como garantia. O dataset HELOC tem origem em um desafio de aprendizado de máquina explicável promovido pela FICO e reúne atributos do relatório de crédito de cada solicitante, como tempo de conta aberta, atrasos, consultas recentes e utilização do crédito.

O problema é de **classificação binária**: dada a situação de crédito de uma pessoa, prever se ela está em risco (`is_at_risk = 1`) ou não (`is_at_risk = 0`).

Os dados vêm do Hugging Face (`mstz/heloc`), carregados com a biblioteca `datasets`.

## O que o projeto entrega

- **Aplicação web** (`main.py`): o usuário descreve o cliente com 23 controles deslizantes e clica em **Prever Risco**. O resultado aparece como alto ou baixo risco.
- **Pipeline de dados e modelo** (`data_loader.py`, `eda.py`, `preprocessing.py`, `model_training.py`): carregamento, análise exploratória, preparação e treino com avaliação.
- **Modelo treinado** (`random_forest_model.pkl`): o `RandomForestClassifier` que a aplicação carrega.
- **Ambiente de desenvolvimento** (`.devcontainer/`): Python 3.11 com a aplicação servida na porta 8501 em GitHub Codespaces.

## Estrutura do repositório

| Arquivo | Responsabilidade |
|---|---|
| `main.py` | Interface Streamlit: 23 sliders, botão de previsão e exibição do resultado |
| `data_loader.py` | Baixa o dataset `mstz/heloc` (Hugging Face) e devolve um `DataFrame` |
| `eda.py` | Análise exploratória: estatísticas, dados ausentes, distribuição do alvo e mapa de correlação |
| `preprocessing.py` | Limpeza, separação entre treino e teste e padronização |
| `model_training.py` | Treina a Random Forest e imprime relatório de classificação e matriz de confusão |
| `random_forest_model.pkl` | Modelo treinado (cerca de 22 MB) carregado pela aplicação |
| `requirements.txt` | Dependências da aplicação: `streamlit`, `scikit-learn`, `pandas`, `joblib` |
| `.devcontainer/devcontainer.json` | Python 3.11, extensões do VS Code e encaminhamento da porta 8501 |

## Como o pipeline funciona

### 1. Carregamento (`data_loader.py`)

```python
dataset = load_dataset("mstz/heloc")["train"]
df = pd.DataFrame(dataset)
```

### 2. Análise exploratória (`eda.py`)

Imprime estatísticas gerais (`describe`) e a contagem de dados ausentes, e desenha dois gráficos: a **distribuição da variável alvo** (`is_at_risk`) e o **mapa de calor de correlação** entre todas as variáveis.

### 3. Pré-processamento (`preprocessing.py`)

| Etapa | O que faz | Por quê |
|---|---|---|
| `replace(-9, NA)` | Troca o valor `-9` por ausente | No HELOC, valores especiais como `-9` indicam ausência de informação, não um número real |
| `dropna(axis=1, thresh=80%)` | Remove colunas com mais de 20% de ausentes | Colunas muito vazias trazem mais ruído que sinal |
| `fillna(mediana)` | Preenche o restante com a mediana da coluna | A mediana é robusta a valores extremos |
| `train_test_split(0.2, random_state=42)` | Separa 80% para treino e 20% para teste | Permite medir o desempenho em dados não vistos, de forma reprodutível |
| `StandardScaler` | Padroniza as variáveis (média 0, desvio 1) | Ajustado no treino e aplicado ao teste, para não vazar informação do teste |

### 4. Treino e avaliação (`model_training.py`)

Treina um `RandomForestClassifier(random_state=42)`, faz previsões no conjunto de teste e mostra o **relatório de classificação** (precisão, revocação e F1 por classe) e a **matriz de confusão** em mapa de calor.

### 5. Aplicação (`main.py`)

Carrega o modelo com `joblib`, monta um vetor com as 23 respostas e chama `model.predict`. A classe `1` é apresentada como **alto risco** e a classe `0` como **baixo risco**.

## As 23 variáveis do formulário

Os nomes seguem as colunas do dataset HELOC. Os controles do app aceitam as faixas indicadas.

| Grupo | Variável | O que representa | Faixa no app |
|---|---|---|---|
| Estimativa externa | `ExternalRiskEstimate` | Pontuação de risco externa | 0 a 100 |
| Tempo de histórico | `MSinceOldestTradeOpen` | Meses desde a conta mais antiga | 0 a 400 |
| | `MSinceMostRecentTradeOpen` | Meses desde a conta mais recente | 0 a 400 |
| | `AverageMInFile` | Média de meses no arquivo | 0 a 400 |
| Contas | `NumSatisfactoryTrades` | Contas com pagamento satisfatório | 0 a 100 |
| | `NumTotalTrades` | Total de contas | 0 a 100 |
| | `NumTradesOpeninLast12M` | Contas abertas nos últimos 12 meses | 0 a 20 |
| | `PercentInstallTrades` | Percentual de contas parceladas | 0 a 100 |
| Atrasos | `NumTrades60Ever2DerogPubRec` | Contas com atraso de 60+ dias | 0 a 20 |
| | `NumTrades90Ever2DerogPubRec` | Contas com atraso de 90+ dias | 0 a 20 |
| | `PercentTradesNeverDelq` | Percentual de contas sem inadimplência | 0 a 100 |
| | `MSinceMostRecentDelq` | Meses desde a última inadimplência | 0 a 100 |
| | `MaxDelq2PublicRecLast12M` | Pior nível de atraso em 12 meses | 0 a 9 |
| | `MaxDelqEver` | Pior nível de atraso já registrado | 0 a 9 |
| Consultas de crédito | `MSinceMostRecentInqexcl7days` | Meses desde a última consulta (exceto últimos 7 dias) | 0 a 24 |
| | `NumInqLast6M` | Consultas nos últimos 6 meses | 0 a 10 |
| | `NumInqLast6Mexcl7days` | Consultas em 6 meses (exceto últimos 7 dias) | 0 a 10 |
| Utilização do crédito | `NetFractionRevolvingBurden` | Carga líquida do crédito rotativo | 0 a 200 |
| | `NetFractionInstallBurden` | Carga líquida do crédito parcelado | 0 a 200 |
| | `NumRevolvingTradesWBalance` | Contas rotativas com saldo | 0 a 20 |
| | `NumInstallTradesWBalance` | Contas parceladas com saldo | 0 a 20 |
| | `NumBank2NatlTradesWHighUtilization` | Contas com utilização alta | 0 a 10 |
| | `PercentTradesWBalance` | Percentual de contas com saldo | 0 a 100 |

## Como rodar

**Pré-requisito:** Python 3.11 ou superior.

### Aplicação

```bash
pip install -r requirements.txt
streamlit run main.py
```

A aplicação abre em `http://localhost:8501`. Em GitHub Codespaces, o `.devcontainer` já instala as dependências e inicia o servidor.

### Análise exploratória e treino

Esses módulos usam bibliotecas que não estão no `requirements.txt` (`datasets`, `matplotlib`, `seaborn`):

```bash
pip install datasets matplotlib seaborn
```

Não há um script que encadeie as etapas. Um exemplo de execução manual:

```python
from data_loader import load_data
from eda import run_eda
from preprocessing import preprocess_data
from model_training import train_and_evaluate_model

df = load_data()
run_eda(df)
X_train, X_test, y_train, y_test = preprocess_data(df)
train_and_evaluate_model(X_train, X_test, y_train, y_test)
```

## O que o modelo salvo contém

Verificado abrindo o `random_forest_model.pkl` (scikit-learn 1.9, ambiente isolado):

| Característica | Valor |
|---|---|
| Algoritmo | `RandomForestClassifier` com 100 árvores |
| Variáveis de entrada | 23 (as mesmas do formulário, na mesma ordem) |
| Classes | `0` (baixo risco) e `1` (alto risco) |
| Escala dos valores | **Crua**: os cortes das árvores estão nas unidades originais (por exemplo, `ExternalRiskEstimate` entre 22,5 e 92,5 e `MSinceOldestTradeOpen` até 700,5) |
| Códigos especiais | **Mantidos**: há cortes negativos (como -8,5 e -4,5), que indicam que valores como `-9` estavam nos dados de treino |

Com a entrada padrão do app, o modelo devolve cerca de 69% de probabilidade de alto risco.

## Pontos de atenção

Registrados aqui de propósito, para o projeto ser lido com honestidade:

- **O código de treino do repositório não reproduz o modelo salvo.** O `random_forest_model.pkl` foi treinado com valores **crus** (sem `StandardScaler`) e **mantendo os códigos especiais** (como `-9`), ao contrário de `preprocessing.py`, que troca `-9` por ausente, preenche pela mediana e padroniza. Além disso, `model_training.py` não grava o modelo. O `.pkl` foi gerado fora dos scripts versionados.
- **A aplicação está coerente com o modelo.** Como o modelo espera valores crus, enviar a ele direto os valores dos controles, como o `main.py` faz, é o correto. A ordem dos 23 controles também bate com a ordem das colunas do treino.
- **Nomes de colunas.** O modelo foi treinado com um `DataFrame` cujas colunas têm os nomes do dataset do Hugging Face (`estimate_of_risk`, `months_since_first_trade`...). O app envia uma lista sem nomes, o que funciona, mas pode gerar um aviso do scikit-learn.
- **Dependências incompletas.** O `requirements.txt` cobre só a aplicação. Para rodar EDA e treino, instale também `datasets`, `matplotlib` e `seaborn`.
- **Modelo acoplado à versão do scikit-learn.** Arquivos `.pkl` dependem da versão da biblioteca que os gerou. Versões muito diferentes podem falhar ao carregar ou emitir avisos.
- **Sem métricas publicadas.** O relatório de classificação é impresso no treino, mas os resultados não estão registrados aqui.

## Próximos passos

- Versionar o **script que de fato gerou o modelo** (valores crus, códigos especiais mantidos), ou refazer o treino com `preprocessing.py` e salvar tudo em um `Pipeline` do scikit-learn, para treino e aplicação usarem exatamente a mesma transformação.
- Criar um script único de treino que **grave o modelo** e registre as métricas (incluindo ROC-AUC).
- Mostrar a **importância das variáveis** (`feature_importances_` ou SHAP) para explicar cada previsão, que é o espírito do desafio de origem do HELOC.
- Completar o `requirements.txt` e fixar as versões.
- Adicionar testes para o pré-processamento.
