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

### 3. Painel Financeiro
* **Filtros:** Fazenda e Estado.
* **KPIs Principais:** Faturamento Esperado, Custo Total, Margem Projetada e Valor do Barter.
* **Visualizações:** Composição de gastos (gráfico de pizza), margem esperada por fazenda com alerta visual para valores negativos, mapa de contribuição financeira, custo/ha vs. receita/ha e gráfico de faixas com **ROI (%)** destacando operações deficitárias.

### 4. Simulador de Cenários (Análise de Sensibilidade)
Construído com **Parâmetros de Intervalo Numérico** no Power BI, permitindo ajustar **6 fatores independentes** via *slicers* (escala de `0,1` a `2,0` ou `3,0`, com padrão `1,0`):
* **Preço da Saca** | **Produtividade** | **Fertilizantes** | **Sementes** | **Defensivos** | **Logística**

> **Exemplo prático:** Ajustar o fator de Preço para `1,10` simula imediatamente um aumento de 10% no preço da saca de soja, recalculando Receita Simulada, Margem Simulada, Break-even e ROI por fazenda em tempo real.

---

## 🧮 Principais Medidas DAX

### Indicadores Financeiros e Produtivos
```dax
Custo Total Original =
SUM('Projeção Financeira'[Custo_Insumos (R$)])
+ SUM('Projeção Financeira'[Custo_logístico(R$)])
+ SUM('Projeção Financeira'[Valor_CPR (R$)])

Custo Total/HA =
DIVIDE(
    [Custo Total Original],
    SUM('Projeção Financeira'[Área (ha)])
)

Receita Original =
SUM('Projeção Financeira'[Receita_Estimada (R$)])

Receita por Hectare =
DIVIDE(
    SUM('Projeção Financeira'[Receita_Estimada (R$)]),
    SUM('Projeção Financeira'[Área (ha)])
)

Margem Original =
[Receita Original] - [Custo Total Original]

Margem (P/HA) =
[Receita por Hectare] - [Custo Total/HA]

Break-Even =
ROUNDUP(AVERAGE('Projeção Financeira'[Break-even (Sc/ha)]), 0)
```

### Parâmetros e Medidas do Simulador
```dax
-- Exemplo de criação de parâmetro de sensibilidade (Preço)
Fator_Preco = GENERATESERIES(0.1, 3, 0.1)
Valor Fator_Preço = SELECTEDVALUE('Fator_Preco'[Fator_Preço], 1)

-- Medidas Dinâmicas Simuladas
Receita Total Ajustada =
SUM('Projeção Financeira'[Receita_Estimada (R$)])
* [Valor Fator_Preço]
* [Valor Fator_Produtividade]

Custo Total Ajustado =
(SUM('Projeção Financeira'[Custo_Insumos (R$)]) * [Valor Fator_Fertilizantes] * [Valor Fator_Sementes])
+ (SUM('Projeção Financeira'[Custo_logístico(R$)]) * [Valor Fator_Logística])
+ SUM('Projeção Financeira'[Valor_CPR (R$)])

Margem Ajustada =
[Receita Total Ajustada] - [Custo Total Ajustado]

Produtividade Simulada =
SUM('Projeção Financeira'[Produtividade_Esperada(sc/ha)]) * [Valor Fator_Produtividade]

Margem (ha) Ajustada =
DIVIDE([Margem Ajustada], SUM('Projeção Financeira'[Área (ha)]))

ROI Ajustado =
DIVIDE(([Margem Ajustada] - [Custo Total Ajustado]), [Custo Total Ajustado]) * 100
```

---

## 📸 Prévia dos Dashboards

> *(Adicione os prints das páginas do Power BI na pasta `imagens/` e descomente as linhas abaixo para exibi-los aqui)*

```markdown
![Visão Geral](imagens/01_visao_geral.png)
![Painel Produtivo](imagens/02_painel_tecnico.png)
![Painel Financeiro](imagens/03_painel_financeiro.png)
![Simulador](imagens/04_simulador.png)
```

---

## 💡 Principais Resultados e Aprendizados

* **Estruturação ponta a ponta:** Modelagem de dados relacionais para operações financeiras complexas do agronegócio (Barter e CPR).
* **Tomada de decisão orientada a cenários:** O simulador permite responder rapidamente a perguntas estratégicas como *"Qual o impacto na margem se o preço da soja cair 5%?"* ou *"Qual o efeito de um aumento nos custos logísticos ou de fertilizantes?"*.
* **Visualização focada no usuário:** Aplicação de boas práticas de storytelling com dados, evitando poluição visual e destacando operações de risco via formatação condicional.

---

## 👤 Autor

**Guilherme Maciel Queiroz**  
Analista de Dados & Business Intelligence  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/SEU-LINKEDIN)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SEU-USUARIO)
