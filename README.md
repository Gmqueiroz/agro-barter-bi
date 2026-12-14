# 🌾 Operações Estruturadas Barter — BI & Simulador de Cenários

Case real desenvolvido em parceria entre a **Escola DNC** e uma **empresa parceira de tecnologia e Business Intelligence**, com foco na criação de uma solução completa no **Power BI** para o monitoramento, análise de viabilidade e simulação de cenários em operações de **Barter** no agronegócio.

## 📁 Estrutura do Repositório

```
operacoes-barter-bi/
├── assets/                          # Prints das 4 páginas do dashboard e GIF do simulador
│   ├── 01_visao_geral.png
│   ├── 02_painel_produtivo.png
│   ├── 03_painel_financeiro.png
│   └── 04_simulador_cenarios.png
├── data/                            # Base de dados estruturada (Google Sheets / Excel)
│   ├── base_barter_soycoop.xlsx     # Planilha consolidada com as 5 abas
├── docs/                            # Documentação oficial e entregas do projeto
│   ├── documentacao_projeto.pdf     # Relatório técnico e Business Understanding
│   └── apresentacao_barter.pdf      # Pitch final do projeto
├── powerbi/                         # Arquivo do dashboard e medidas
│   ├── SoyCoop_Barter_BI.pbix       # Arquivo principal do Power BI
│   └── medidas_dax.txt              # Documentação das fórmulas DAX utilizadas
└── README.md                        # Este arquivo

```

## 🎯 Contexto e Problema de Negócio

O **Barter** é uma modalidade de negociação muito comum no agronegócio brasileiro que consiste na troca direta de insumos agrícolas (sementes, fertilizantes e defensivos) por produção futura (grãos), sem a necessidade de transações monetárias imediatas.

Neste case real, a **empresa parceira** — especializada em soluções e plataformas de Business Intelligence — buscou expandir seu portfólio de dashboards integrados para atender clientes do setor agropecuário. Para tangibilizar e validar a solução antes da implementação em escala, o projeto foi modelado para uma cooperativa fictícia chamada **SoyCoop**, que gerencia 12 operações distintas de fazendas produtoras de **soja**.

**Objetivo:** Entregar um dashboard analítico, dinâmico e de leitura rápida (regra dos 15 segundos) que permita aos gestores avaliar a viabilidade técnica e financeira de cada operação de Barter e simular variações de mercado e custos antes da tomada de decisão.

## 🗄️ Arquitetura e Modelagem de Dados

A base de dados foi estruturada no **Google Sheets** (utilizando fórmulas automatizadas de cruzamento como `VLOOKUP`) e dividida em **5 tabelas principais** que alimentam o Power BI:

1. **Dados das Operações:** Informações gerais das 12 fazendas (município, estado, área em hectares, fornecedor, produtividade esperada).

2. **Lista de Insumos:** Catálogo de defensivos, fertilizantes e sementes (categoria, subtipo, ingrediente ativo, dosagem por hectare e preço unitário, baseados em bulas reais e referências de mercado como Agrofit/MAPA).

3. **Insumos Aplicados:** Cálculo automático da quantidade (kg/L/unidades) e do custo de cada produto por fazenda de acordo com a área plantada.

4. **Projeção Financeira:** Consolidação de Receita Estimada, Custo de Insumos, Custo Logístico, Custo Total, Break-even (sc/ha), Margem Projetada e ROI (%).

5. **Dados do Compromisso (CPR):** Detalhes da Cédula de Produto Rural (Valor CPR, quantidade de sacas comprometidas, datas de emissão/vencimento e preço fixado da saca).

## 📊 Estrutura do Dashboard (Power BI)

O relatório foi construído seguindo boas práticas de UX/UI para BI (hierarquia visual, semáforos de alerta e drill-down intuitivo) e dividido em **4 páginas**:

### 1. Visão Geral

* **KPIs:** Faturamento Esperado, Custo Total, Margem Projetada, Sacas Projetadas e Sacas Comprometidas.

* **Visualizações:** Comparativos agrupados por estado (produtividade média/ha, proporção do Barter no custo total, faturamento médio vs. custo médio/ha) e tabela resumo das fazendas.

### 2. Painel Produtivo / Técnico

* **Filtros:** Fazenda e Estado.

* **KPIs:** Média de Hectares, Média de Sacas Produzidas, Sacas Produzidas/ha, Sacas Comprometidas/ha e Break-even médio/ha.

* **Visualizações:** Proporção de sacas comprometidas vs. esperadas (barras 100% empilhadas), Treemap dos insumos mais utilizados por categoria, mapa geográfico de contribuição produtiva e gráfico de linhas comparando Produção/ha vs. Break-even.

### 3. Painel Financeiro

* **Filtros:** Fazenda e Estado.

* **KPIs:** Faturamento Esperado, Custo Total, Margem Projetada e Valor do Barter.

* **Visualizações:** Divisão de gastos (insumos, logística, CPR), Margem Esperada por fazenda (com formatação condicional para margens negativas), mapa de contribuição financeira, Custo/ha vs. Receita/ha e gráfico de ROI (%) por fazenda.

### 4. Simulador de Cenários (What-If)

* Utilizando **Parâmetros de Intervalo Numérico** no Power BI, foram criados **6 slicers interativos** (Defensivos, Produtividade, Fertilizantes, Sementes, Preço da Saca e Logística).

* Permite testar variações percentuais (ex.: queda de 10% no preço da soja ou aumento de 15% no custo de fertilizantes) e observar em tempo real o impacto na **Receita Simulada, Custo Simulado, Margem, Break-even e ROI (%)** de cada fazenda.

## 🧮 Principais Medidas DAX Utilizadas

```
// Métricas Base
Custo Total Original = 
    SUM('Projeção Financeira'[Custo_Insumos (R$)]) + 
    SUM('Projeção Financeira'[Custo_logístico(R$)]) + 
    SUM('Projeção Financeira'[Valor_CPR (R$)])

Receita por Hectare = 
    SUM('Projeção Financeira'[Receita_Estimada (R$)]) / 
    SUM('Projeção Financeira'[Área (ha)])

Margem Original = [Receita Original] - [Custo Total Original]

Break-Even = ROUNDUP(AVERAGE('Projeção Financeira'[Break-even (Sc/ha)]), 0)

// Métricas do Simulador (What-If)
Receita Total Ajustada = 
    SUM('Projeção Financeira'[Receita_Estimada (R$)]) * [Valor Fator_Preço] * [Valor Fator_Produtividade]

Custo Total Ajustado = 
    (SUM('Projeção Financeira'[Custo_Insumos (R$)]) * [Valor Fator_Fertilizantes] * [Valor Fator_Sementes]) + 
    (SUM('Projeção Financeira'[Custo_logístico(R$)]) * [Valor Fator_Logística]) + 
    SUM('Projeção Financeira'[Valor_CPR (R$)])

Margem Ajustada = [Receita Total Ajustada] - [Custo Total Ajustado]

ROI Ajustado = (([Margem Ajustada] - [Custo Total Ajustado]) / [Custo Total Ajustado]) * 100

```

## 🛠️ Ferramentas e Tecnologias

* **Power BI Desktop** (Modelagem, DAX, Parâmetros What-If e Storytelling de Dados)

* **Google Sheets / Excel** (Estruturação da base, ETL inicial e fórmulas relacionais)

## 👥 Equipe e Créditos

* **Desenvolvimento (Grupo 7 — Escola DNC):** Guilherme Maciel Queiroz, Ana Larissa e Rafael.

* **Cliente / Sponsor:** Empresa parceira do setor de Tecnologia & BI (case real sob confidencialidade).

* **Orientação:** Prof. Guilhermino Gomes (Escola DNC).

## 📬 Contato

**Guilherme Maciel Queiroz**

*Analista de Dados & Business Intelligence*

📧 gmq2000@gmail.com | 🔗 [LinkedIn](#) | 🐙 [GitHub](#)
