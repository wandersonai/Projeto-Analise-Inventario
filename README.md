# 📦 Projeto de Análise de Inventário

## Inventory Accuracy & Stock Control

Projeto de **análise de inventário e controle de estoque** desenvolvido
em **Excel + Power Query**, com foco em transformar dados operacionais
em indicadores para apoio à tomada de decisão.

O projeto simula uma operação de inventário com **1.000 registros**,
permitindo analisar acuracidade, divergências, validade dos produtos,
impacto financeiro, clientes e SKUs críticos.

> **Projeto desenvolvido para fins de estudo e portfólio. Os dados
> utilizados são simulados e não representam dados confidenciais de
> nenhuma empresa.**

------------------------------------------------------------------------

## 🎯 Objetivo

Desenvolver uma solução de análise de inventário capaz de responder às
principais perguntas de uma operação logística:

-   Qual é a acuracidade do estoque?
-   Onde estão concentradas as divergências?
-   Quais SKUs precisam de maior atenção?
-   As divergências representam qual impacto financeiro?
-   Existem produtos vencidos ou próximos do vencimento?
-   Qual cliente apresenta maior quantidade de ocorrências?
-   A acuracidade está melhorando ou piorando?
-   Existem mais faltas ou sobras de estoque?

------------------------------------------------------------------------

## 📊 Principais resultados

  Indicador                                            Resultado
  ------------------------------------------ -------------------
  📦 Registros/contagens analisados                    **1.000**
  🎯 Acuracidade                                      **86,80%**
  ⚠️ Registros com divergência                           **132**
  💰 Impacto financeiro das divergências       **R\$ 30.375,45**
  🔴 Registros classificados como vencidos               **298**

------------------------------------------------------------------------

## 🖥️ Dashboard Executivo

O dashboard consolida os principais indicadores e análises do projeto em
uma visão executiva.

### Principais visualizações

-   Acuracidade por cliente
-   Top 10 SKUs críticos
-   Status de vencimento
-   Evolução mensal da acuracidade
-   Impacto financeiro por cliente
-   Top 10 SKUs por impacto financeiro
-   Sobras x faltas de estoque

------------------------------------------------------------------------

## 🛠️ Tecnologias e recursos utilizados

### Excel

-   PROCX
-   PROCV
-   SOMASES
-   MÉDIASES
-   CONT.SES
-   SE
-   Tabelas Dinâmicas
-   Gráficos
-   Dashboard Executivo

### Power Query

-   Tratamento e padronização de dados
-   Definição de tipos de dados
-   Criação de colunas personalizadas
-   Cálculo de divergências
-   Cálculo de impacto financeiro
-   Classificação de validade
-   Preparação da base para análise

------------------------------------------------------------------------

## 🔄 Fluxo do projeto

``` text
BASE BRUTA
    ↓
POWER QUERY
    ↓
BASE TRATADA
    ↓
CÁLCULOS
    ↓
KPIs
    ↓
TABELAS DINÂMICAS
    ↓
DASHBOARD EXECUTIVO
```

A estrutura foi organizada dessa forma para separar **dados de origem,
tratamento, cálculos e apresentação**, facilitando manutenção e
atualização da análise.

------------------------------------------------------------------------

## 🔎 Análises realizadas

### 1. Acuracidade do estoque

A acuracidade foi calculada considerando a proporção de registros sem
divergência:

**Acuracidade = Registros sem divergência ÷ Total de registros × 100**

Resultado do projeto:

**86,80%**

------------------------------------------------------------------------

### 2. Divergências de inventário

Foi criada uma análise da diferença entre estoque físico e estoque
sistêmico:

**Divergência = Estoque Físico − Estoque Sistêmico**

Também foi calculada a divergência absoluta para identificar os maiores
desvios independentemente de serem faltas ou sobras.

------------------------------------------------------------------------

### 3. Sobras x Faltas

As divergências foram classificadas em:

-   **Falta:** estoque físico menor que o sistêmico
-   **Sobra:** estoque físico maior que o sistêmico
-   **Sem divergência:** estoque físico igual ao sistêmico

Essa análise permite identificar o comportamento predominante das
inconsistências.

------------------------------------------------------------------------

### 4. Top 10 SKUs críticos

Foi desenvolvido um ranking dos SKUs com maior **divergência absoluta**,
permitindo priorizar investigações e ações corretivas.

------------------------------------------------------------------------

### 5. Impacto financeiro

O projeto calcula o impacto financeiro potencial das divergências:

**Impacto Financeiro = \|Divergência\| × Custo Unitário**

Resultado identificado na base:

**R\$ 30.375,45**

Essa abordagem permite priorizar problemas considerando não apenas
quantidade, mas também relevância financeira.

------------------------------------------------------------------------

### 6. Gestão de validade

Os registros foram classificados em diferentes faixas:

-   Normal
-   Vence em 30--90 dias
-   Vence em até 30 dias
-   Vencido

Foram identificados **298 registros classificados como vencidos** na
base simulada.

------------------------------------------------------------------------

### 7. Evolução mensal

A análise temporal permite acompanhar a acuracidade ao longo dos meses e
identificar tendências de melhoria ou deterioração da operação.

------------------------------------------------------------------------

### 8. Análise por cliente

Os indicadores foram segmentados por cliente para identificar
concentrações de divergências e impacto financeiro.

------------------------------------------------------------------------

## 💡 Principais insights

A análise da base simulada apresentou **86,80% de acuracidade**,
indicando que **132 dos 1.000 registros** apresentaram alguma
divergência.

O impacto financeiro potencial associado às divergências foi de **R\$
30.375,45**, demonstrando que a priorização das ocorrências deve
considerar tanto o volume de unidades quanto o valor dos produtos
envolvidos.

A análise de validade também revelou **298 registros classificados como
vencidos**, criando um ponto de atenção relevante para a gestão do
estoque.

O ranking de SKUs críticos, combinado com a análise por cliente e
impacto financeiro, permite direcionar a investigação para os pontos de
maior relevância em vez de analisar todos os registros com a mesma
prioridade.

------------------------------------------------------------------------

## 📁 Estrutura do repositório

``` text
Projeto-Analise-Inventario/
│
├── README.md
│
├── PROJETO_01_INVENTORY_ACCURACY/
│   └── PROJETO_01_INVENTORY_ACCURACY.xlsx
│
└── imagens/
    └── dashboard-inventario.png
```

------------------------------------------------------------------------

## 🎓 Competências demonstradas

Este projeto demonstra conhecimentos aplicáveis às áreas de **Logística,
Inventário, Estoque, Operações e Análise de Dados**.

### Competências técnicas

`Excel` · `Power Query` · `Data Cleaning` · `Data Analysis` ·
`Tabelas Dinâmicas` · `KPIs` · `Inventory Management` · `Stock Accuracy`
· `Dashboard` · `Business Analysis`

### Competências de negócio

-   Análise de acuracidade
-   Controle de estoque
-   Identificação de desvios
-   Priorização de problemas
-   Análise de impacto financeiro
-   Gestão de validade
-   Análise de indicadores logísticos
-   Transformação de dados em informação para tomada de decisão

------------------------------------------------------------------------

## 👤 Autor

**Wanderson Oliveira Carneiro**

Portfólio direcionado ao desenvolvimento profissional em:

**Logística \| Inventário \| Análise de Dados \| Business Intelligence**

------------------------------------------------------------------------

⭐ Se este projeto foi útil ou interessante, considere deixar uma
estrela no repositório.
# 📦 Projeto de Análise de Inventário

## Inventory Accuracy & Stock Control

Projeto de **análise de inventário e controle de estoque** desenvolvido
em **Excel + Power Query**, com foco em transformar dados operacionais
em indicadores para apoio à tomada de decisão.

O projeto simula uma operação de inventário com **1.000 registros**,
permitindo analisar acuracidade, divergências, validade dos produtos,
impacto financeiro, clientes e SKUs críticos.

> **Projeto desenvolvido para fins de estudo e portfólio. Os dados
> utilizados são simulados e não representam dados confidenciais de
> nenhuma empresa.**

------------------------------------------------------------------------

## 🎯 Objetivo

Desenvolver uma solução de análise de inventário capaz de responder às
principais perguntas de uma operação logística:

-   Qual é a acuracidade do estoque?
-   Onde estão concentradas as divergências?
-   Quais SKUs precisam de maior atenção?
-   As divergências representam qual impacto financeiro?
-   Existem produtos vencidos ou próximos do vencimento?
-   Qual cliente apresenta maior quantidade de ocorrências?
-   A acuracidade está melhorando ou piorando?
-   Existem mais faltas ou sobras de estoque?

------------------------------------------------------------------------

## 📊 Principais resultados

  Indicador                                            Resultado
  ------------------------------------------ -------------------
  📦 Registros/contagens analisados                    **1.000**
  🎯 Acuracidade                                      **86,80%**
  ⚠️ Registros com divergência                           **132**
  💰 Impacto financeiro das divergências       **R\$ 30.375,45**
  🔴 Registros classificados como vencidos               **298**

------------------------------------------------------------------------

## 🖥️ Dashboard Executivo

O dashboard consolida os principais indicadores e análises do projeto em
uma visão executiva.

### Principais visualizações

-   Acuracidade por cliente
-   Top 10 SKUs críticos
-   Status de vencimento
-   Evolução mensal da acuracidade
-   Impacto financeiro por cliente
-   Top 10 SKUs por impacto financeiro
-   Sobras x faltas de estoque

------------------------------------------------------------------------

## 🛠️ Tecnologias e recursos utilizados

### Excel

-   PROCX
-   PROCV
-   SOMASES
-   MÉDIASES
-   CONT.SES
-   SE
-   Tabelas Dinâmicas
-   Gráficos
-   Dashboard Executivo

### Power Query

-   Tratamento e padronização de dados
-   Definição de tipos de dados
-   Criação de colunas personalizadas
-   Cálculo de divergências
-   Cálculo de impacto financeiro
-   Classificação de validade
-   Preparação da base para análise

------------------------------------------------------------------------

## 🔄 Fluxo do projeto

``` text
BASE BRUTA
    ↓
POWER QUERY
    ↓
BASE TRATADA
    ↓
CÁLCULOS
    ↓
KPIs
    ↓
TABELAS DINÂMICAS
    ↓
DASHBOARD EXECUTIVO
```

A estrutura foi organizada dessa forma para separar **dados de origem,
tratamento, cálculos e apresentação**, facilitando manutenção e
atualização da análise.

------------------------------------------------------------------------

## 🔎 Análises realizadas

### 1. Acuracidade do estoque

A acuracidade foi calculada considerando a proporção de registros sem
divergência:

**Acuracidade = Registros sem divergência ÷ Total de registros × 100**

Resultado do projeto:

**86,80%**

------------------------------------------------------------------------

### 2. Divergências de inventário

Foi criada uma análise da diferença entre estoque físico e estoque
sistêmico:

**Divergência = Estoque Físico − Estoque Sistêmico**

Também foi calculada a divergência absoluta para identificar os maiores
desvios independentemente de serem faltas ou sobras.

------------------------------------------------------------------------

### 3. Sobras x Faltas

As divergências foram classificadas em:

-   **Falta:** estoque físico menor que o sistêmico
-   **Sobra:** estoque físico maior que o sistêmico
-   **Sem divergência:** estoque físico igual ao sistêmico

Essa análise permite identificar o comportamento predominante das
inconsistências.

------------------------------------------------------------------------

### 4. Top 10 SKUs críticos

Foi desenvolvido um ranking dos SKUs com maior **divergência absoluta**,
permitindo priorizar investigações e ações corretivas.

------------------------------------------------------------------------

### 5. Impacto financeiro

O projeto calcula o impacto financeiro potencial das divergências:

**Impacto Financeiro = \|Divergência\| × Custo Unitário**

Resultado identificado na base:

**R\$ 30.375,45**

Essa abordagem permite priorizar problemas considerando não apenas
quantidade, mas também relevância financeira.

------------------------------------------------------------------------

### 6. Gestão de validade

Os registros foram classificados em diferentes faixas:

-   Normal
-   Vence em 30--90 dias
-   Vence em até 30 dias
-   Vencido

Foram identificados **298 registros classificados como vencidos** na
base simulada.

------------------------------------------------------------------------

### 7. Evolução mensal

A análise temporal permite acompanhar a acuracidade ao longo dos meses e
identificar tendências de melhoria ou deterioração da operação.

------------------------------------------------------------------------

### 8. Análise por cliente

Os indicadores foram segmentados por cliente para identificar
concentrações de divergências e impacto financeiro.

------------------------------------------------------------------------

## 💡 Principais insights

A análise da base simulada apresentou **86,80% de acuracidade**,
indicando que **132 dos 1.000 registros** apresentaram alguma
divergência.

O impacto financeiro potencial associado às divergências foi de **R\$
30.375,45**, demonstrando que a priorização das ocorrências deve
considerar tanto o volume de unidades quanto o valor dos produtos
envolvidos.

A análise de validade também revelou **298 registros classificados como
vencidos**, criando um ponto de atenção relevante para a gestão do
estoque.

O ranking de SKUs críticos, combinado com a análise por cliente e
impacto financeiro, permite direcionar a investigação para os pontos de
maior relevância em vez de analisar todos os registros com a mesma
prioridade.

------------------------------------------------------------------------

## 📁 Estrutura do repositório

``` text
Projeto-Analise-Inventario/
│
├── README.md
│
├── PROJETO_01_INVENTORY_ACCURACY/
│   └── PROJETO_01_INVENTORY_ACCURACY.xlsx
│
└── imagens/
    └── dashboard-inventario.png
```

------------------------------------------------------------------------

## 🎓 Competências demonstradas

Este projeto demonstra conhecimentos aplicáveis às áreas de **Logística,
Inventário, Estoque, Operações e Análise de Dados**.

### Competências técnicas

`Excel` · `Power Query` · `Data Cleaning` · `Data Analysis` ·
`Tabelas Dinâmicas` · `KPIs` · `Inventory Management` · `Stock Accuracy`
· `Dashboard` · `Business Analysis`

### Competências de negócio

-   Análise de acuracidade
-   Controle de estoque
-   Identificação de desvios
-   Priorização de problemas
-   Análise de impacto financeiro
-   Gestão de validade
-   Análise de indicadores logísticos
-   Transformação de dados em informação para tomada de decisão

------------------------------------------------------------------------

## 🚀 Próximos projetos

Este projeto faz parte de uma trilha de portfólio voltada para
**Logística + Dados + Business Intelligence**.

### Projeto 02 --- Warehouse Inventory Analytics

Foco em **SQL + MySQL**, com consultas analíticas sobre estoque e
movimentações.

### Projeto 03 --- Executive Logistics Intelligence

Foco em **Power BI + DAX + Power Query**, com desenvolvimento de um
dashboard executivo mais avançado.

------------------------------------------------------------------------

## 👤 Autor

**Anderson**

Portfólio direcionado ao desenvolvimento profissional em:

**Logística \| Inventário \| Análise de Dados \| Business Intelligence**

------------------------------------------------------------------------

⭐ Se este projeto foi útil ou interessante, considere deixar uma
estrela no repositório.

