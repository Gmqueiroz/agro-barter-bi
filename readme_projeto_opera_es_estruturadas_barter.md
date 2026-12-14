# 🌾 Operações Estruturadas via Barter no Agronegócio — Business Intelligence (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-blue?style=for-the-badge)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

> **Nota sobre confidencialidade:** Este projeto foi desenvolvido como um **case real de Business Intelligence para uma empresa parceira** do setor de tecnologia e BI, com o objetivo de expandir seu portfólio de dashboards analíticos para o agronegócio. Por questões de confidencialidade, o nome da empresa cliente foi omitido e parte dos dados operacionais foi anonimizada e adaptada para o cenário da cooperativa fictícia **SoyCoop**.

---

## 📌 Contexto de Negócio

No agronegócio brasileiro, o **Barter** é uma operação estruturada de troca direta sem intermediação monetária imediata: o produtor rural recebe insumos agrícolas (sementes, fertilizantes e defensivos) e, em contrapartida, compromete-se a entregar parte da produção futura (geralmente soja ou milho) formalizada por meio de uma **CPR (Cédula de Produto Rural)**.

Apesar de reduzir a necessidade de capital inicial e mitigar riscos cambiais, o Barter exige controle rigoroso sobre custos por hectare, produtividade esperada, preço fixado da saca e exposição a oscilações de mercado.

### 🎯 Objetivo do Projeto
Desenvolver uma solução analítica e dinâmica no **Power BI** que permita a gestores e produtores da cooperativa **SoyCoop**:
* Monitorar a viabilidade técnica e financeira de **12 operações distintas de Barter** na cultura da soja (fase de plantio e planejamento);
* Comparar receitas estimadas, custos operacionais, margens e níveis de comprometimento da safra;
* **Simular cenários em tempo real** alterando variáveis críticas (preço da saca, produtividade, logística e custos de insumos) para antecipar impactos no ROI e no *break-even*.

---

## 📂 Estrutura do Repositório

```text
agro-barter-bi/
├── dashboards/
│   └── operacoes_barter_soycoop.pbix     # Arquivo do relatório Power BI
├── dados/
│   └── base_operacoes_barter.xlsx        # Base estruturada (dados anonimizados/simulados)
├── documentacao/
│   ├── dicionario_de_dados.md            # Detalhamento das tabelas e colunas
│   └── medidas_dax.md                    # Documentação completa das fórmulas DAX
├── imagens/
│   ├── 01_visao_geral.png                # Captura da página Visão Geral
│   ├── 02_painel_tecnico.png             # Captura do Painel Produtivo/Técnico
│   ├── 03_painel_financeiro.png          # Captura do Painel Financeiro
│   └── 04_simulador.png                  # Captura da página Simulador
└── README.md
```

---

## 🗄️ Arquitetura e Modelagem de Dados

A base de dados foi estruturada em **5 tabelas integradas** (originalmente modeladas no Google Sheets com uso de fórmulas `VLOOKUP` para cruzamento automatizado de dosagens, preços unitários e custos por fazenda):

| Tabela | Descrição | Principais Campos |
| :--- | :--- | :--- |
| **1. Dados das Operações** | Cadastro das 12 fazendas e contratos de Barter | Fazenda, Estado, Município, Área (ha), Fornecedor, CPR, Datas de Emissão/Vencimento, Sacas Comprometidas, Preço Fixado |
| **2. Lista de Insumos** | Catálogo técnico de insumos agrícolas | Categoria (Sementes, Fertilizantes, Defensivos), Subtipo, Ingrediente Ativo, Dose/ha, Preço Unitário, Empresa, Fonte/Bula |
| **3. Insumos Aplicados** | Consumo e custo calculado por operação | Quantidade (kg/unidade) por fazenda conforme área e dosagem, Custo total por produto |
| **4. Projeção Financeira** | Consolidação de resultados esperados | Receita Estimada (R$), Custo Insumos (R$), Custo Logístico (R$), Custo Total (R$), Break-even (sc/ha), Margem Projetada (R$), ROI (%) |
| **5. Compromisso (CPR)** | Resumo contratual da operação de troca | Valor CPR (R$), Qtd. Sacas Comprometidas (sc), Preço da Saca Fixado (R$/sc) |

### Referências Técnicas Utilizadas na Base
* **Agrofit (MAPA):** Referência oficial de defensivos e bulas agrícolas.
* **Caderno CADE — Mercado de Insumos Agrícolas:** Estruturação das categorias de sementes, fertilizantes e defensivos.
* **Balança Comercial (MDIC) & Conteúdos Técnicos de Barter:** Premissas de mercado e precificação de commodities.

---

## 📊 Estrutura do Dashboard (Power BI)

O relatório foi projetado seguindo diretrizes de **usabilidade e clareza decisória** (regra dos 15 segundos de leitura, hierarquia visual limpa, filtros intuitivos e alertas por formatação condicional), dividido em **4 páginas**:

### 1. Visão Geral
* **KPIs Principais:** Faturamento Esperado, Custo Total, Margem Projetada, Sacas Projetadas e Sacas Comprometidas.
* **Visualizações:** Comparativos agrupados por Estado (produtividade média/ha, proporção do Barter sobre o custo total e faturamento médio/ha vs. custo médio/ha) + tabela executiva detalhada por fazenda.

### 2. Painel Produtivo / Técnico
* **Filtros:** Fazenda e Estado.
* **KPIs Principais:** Média de Hectares, Média de Sacas Produzidas, Média de Sacas/ha, Média de Sacas Comprometidas/ha e Média de Break-even/ha.
* **Visualizações:** Barras 100% empilhadas (sacas comprometidas vs. esperadas), *Treemap* dos insumos mais utilizados por categoria, mapa geográfico de contribuição produtiva e gráfico de linhas comparando produção/ha vs. *break-even*/ha.

### 3. Pain
