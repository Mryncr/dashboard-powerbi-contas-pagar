# 📊 Dashboard Financeiro - Contas a Pagar

Dashboard interativo em Power BI para análise de contas a pagar, permitindo visualização rápida de indicadores financeiros e identificação de oportunidades de otimização.

---

## 🎯 Objetivo

Criar um dashboard visual e interativo que permita:
- Acompanhar o total pago no período
- Monitorar quantidade de contas
- Identificar principais fornecedores
- Visualizar distribuição por status
- Analisar evolução temporal dos pagamentos
- Identificar categorias com maior gasto

---

## 📈 Visuais do Dashboard

### **1. Total Pago**
Cartão mostrando o valor total de pagamentos realizados no período analisado.

**Métrica:** R$ 79.700 (jul/2024 - dez/2024)

---

### **2. Quantidade de Contas**
Cartão exibindo o total de contas cadastradas no sistema.

**Métrica:** 50 contas

---

### **3. Status das Contas**
Gráfico de pizza mostrando a distribuição das contas por situação.

**Resultado:**
- **Pago:** 26 contas (52%)
- **Pendente:** 15 contas (30%)
- **Atrasado:** 7 contas (14%)
- **Cancelado:** 2 contas (4%)

**Insight:** 52% das contas já foram pagas, demonstrando boa gestão financeira.

---

### **4. Top Fornecedores**
Gráfico de barras horizontal mostrando os fornecedores com maior volume de transações.

**Top 6:**
1. Energia Distribuidora
2. Telecom Brasil
3. Transporte Rápido
4. Manutenção Predial
5. Café & Suprimentos
6. Papelaria Central

**Insight:** Fornecedores de utilidades (energia, telecom) concentram maior número de transações devido à recorrência mensal.

---

### **5. Categoria das Despesas**
Gráfico de barras mostrando a distribuição dos gastos por categoria de fornecedor.

**Principais categorias:**
- **Tecnologia:** R$ 680 mil (maior gasto)
- **Mobiliário:** R$ 680 mil
- **Consultoria:** R$ 420 mil
- **Marketing:** R$ 420 mil
- **Serviços:** R$ 245 mil

**Insight:** Tecnologia e Mobiliário representam os maiores investimentos da empresa.

---

### **6. Evolução Mensal**
Gráfico de linha mostrando a tendência de pagamentos ao longo do tempo.

**Período:** Julho/2024 a Dezembro/2024

**Insight:** Crescimento constante de julho a novembro, com queda em dezembro (típico de final de ano).

---

## 💡 Principais Insights

1. **Gestão eficiente:** 52% das contas já foram pagas, mostrando organização financeira.

2. **Atenção aos atrasos:** 14% das contas estão atrasadas (7 contas), representando risco de multas e juros.

3. **Concentração em tecnologia:** Categoria de tecnologia lidera os gastos, refletindo investimento em infraestrutura digital.

4. **Sazonalidade:** Crescimento de pagamentos até novembro, com queda em dezembro (período de férias/fim de ano).

5. **Fornecedores operacionais:** Energia, telecom e transporte aparecem no top 6, mostrando custos fixos operacionais significativos.

---

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop** - Criação do dashboard
- **Power Query** - Transformação e limpeza de dados
- **DAX** - Medidas e cálculos (básicos)

---

## 📊 Fonte dos Dados

Dados fictícios criados em CSV a partir do projeto SQL de Contas a Pagar:
- `fornecedores.csv` - 15 fornecedores
- `contas_a_pagar.csv` - 50 contas
- `pagamentos.csv` - 26 pagamentos

**Relacionamentos:**
- fornecedores (1) → (*) contas_a_pagar
- contas_a_pagar (1) → (*) pagamentos

---

## 🚀 Como Reproduzir

### **Opção 1: Abrir o arquivo pronto**
1. Baixe o arquivo `Dashboard_Contas_Pagar.pbix`
2. Abra no Power BI Desktop
3. Explore os visuais e interaja com os filtros

### **Opção 2: Criar do zero**
1. Baixe os 3 arquivos CSV (fornecedores, contas_a_pagar, pagamentos)
2. Abra o Power BI Desktop
3. Importe os CSVs via "Obter Dados" → "Texto/CSV"
4. Crie os relacionamentos no modelo de dados
5. Recrie os visuais seguindo as especificações acima

---

## 📂 Estrutura do Projeto

```
dashboard-powerbi-contas-pagar/
├── Dashboard_Contas_Pagar.pbix    # Arquivo Power BI
├── fornecedores.csv               # Dados dos fornecedores
├── contas_a_pagar.csv             # Dados das contas
├── pagamentos.csv                 # Dados dos pagamentos
├── dashboard_preview.png          # Print do dashboard
└── README.md                      # Este arquivo
```

---

## 📚 Aprendizados

Este projeto me permitiu praticar:
- Importação e transformação de dados no Power BI
- Criação de relacionamentos entre tabelas
- Desenvolvimento de visualizações interativas
- Formatação e organização de dashboards
- Extração de insights a partir de dados financeiros
- Comunicação visual de informações complexas

---

## 📧 Contato

Maryana Crisostomo 
LinkedIn: https://www.linkedin.com/in/maryana-c-7b6862112/ 
E-mail: Maryanaalmeida42@gmail.com

---

*Projeto desenvolvido como parte do portfólio para vaga de Analista de Dados Júnior*