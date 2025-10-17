# 📊 Dashboard OLIST - Análise de Dados E-commerce

## 📋 Visão Geral

Este projeto consiste em um dashboard interativo desenvolvido em **Power BI** para análise de dados do e-commerce OLIST. O dashboard oferece insights abrangentes sobre vendas, clientes, produtos, vendedores e funil de vendas, proporcionando uma visão estratégica do negócio.

## 🎯 Objetivos do Projeto

- **Análise Financeira**: Monitoramento de receita, ticket médio e performance financeira
- **Gestão de Vendas**: Acompanhamento do funil de vendas e conversões
- **Análise de Clientes**: Comportamento, recompra e lifetime value
- **Performance de Vendedores**: Avaliação e produtividade dos sellers
- **Análise Geográfica**: Distribuição de vendas por região

## 🏗️ Arquitetura do Projeto

### Estrutura de Arquivos

```
OLIST - 16.10.2025/
├── 📊 OLIST - 16.10.2025.pbip          # Arquivo principal do projeto
├── 📈 OLIST - 16.10.2025.Report/        # Relatórios e visualizações
│   ├── definition/
│   │   ├── pages/                       # Páginas do dashboard
│   │   │   ├── 🏠 Home Page
│   │   │   ├── 💰 Financeiro
│   │   │   ├── 👥 Sellers
│   │   │   ├── 👨‍👩‍👧‍👦 Customers
│   │   │   ├── 📖 Guia de Usuário
│   │   │   └── Status_Tooltip (oculta)
│   │   └── report.json
│   └── StaticResources/                # Recursos estáticos
├── 🗄️ OLIST - 16.10.2025.SemanticModel/ # Modelo de dados
│   └── definition/
│       ├── tables/                     # Tabelas do modelo
│       ├── relationships.tmdl          # Relacionamentos
│       └── model.tmdl                 # Definição do modelo
├── 📄 guia_usuario_olist.html           # Guia do usuário em HTML
└── .gitignore
```

## 📊 Modelo de Dados

### Tabelas Principais

#### 🛒 **Fato de Pedidos (f_vw_orders)**
- **Chave**: `order_id`
- **Campos Principais**:
  - `customer_id`: ID do cliente
  - `order_status`: Status do pedido (Aprovado, Entregue, Cancelado, etc.)
  - `dt_pedido`: Data do pedido
  - `dt_aprovacao_pagamento`: Data de aprovação do pagamento
  - `dt_entrega_cliente`: Data de entrega
  - `payment_type`: Tipo de pagamento
  - `vlr_total_pago`: Valor total pago
  - `price`: Preço do produto
  - `freight_value`: Valor do frete
  - `review_score_medio`: Nota média de avaliação

#### 👥 **Dimensão Clientes (d_customers)**
- **Chave**: `customer_id`
- **Campos**:
  - `customer_unique_id`: ID único do cliente
  - `customer_zip_code_prefix`: CEP
  - `customer_city`: Cidade
  - `customer_state`: Estado

#### 🏪 **Dimensão Vendedores (d_sellers)**
- **Chave**: `seller_id`
- **Campos**: Informações dos vendedores

#### 📦 **Dimensão Produtos (d_vw_products)**
- **Chave**: `product_id`
- **Campos**: Informações dos produtos

#### 🗺️ **Dimensão Geografia (d_geolocation)**
- **Campos**: Dados geográficos para análise regional

#### 🎯 **Fato de Leads (f_vw_leads)**
- **Chave**: `mql_id`
- **Campos Principais**:
  - `first_contact_date`: Data do primeiro contato
  - `landing_page_id`: ID da página de destino
  - `origin`: Origem do lead
  - `lead_type`: Tipo do lead
  - `business_segment`: Segmento de negócio
  - `won_date`: Data de fechamento

#### 📅 **Calendário (dCalendar)**
- **Campos**: Estrutura de datas para análise temporal

## 📈 Páginas do Dashboard

### 🏠 **Home Page**
- Página inicial com visão geral do negócio
- Métricas principais e KPIs
- Navegação para outras páginas

### 💰 **Financeiro**
- **Receita Total**: Análise de faturamento
- **Ticket Médio**: Valor médio por pedido
- **Análise de Cancelamentos**: Impacto financeiro
- **Comparativo Mensal**: Variações período a período
- **Análise por Vendedor**: Performance individual

### 👥 **Sellers**
- **Performance Individual**: Análise de vendedores
- **Receita por Vendedor**: Faturamento gerado
- **Avaliações Médias**: Satisfação dos clientes
- **Clientes Únicos**: Alcance de cada vendedor
- **Ranking de Vendedores**: Top performers

### 👨‍👩‍👧‍👦 **Customers**
- **Segmentação de Clientes**: Análise comportamental
- **Taxa de Recompra**: Fidelização
- **Lifetime Value (LTV)**: Valor do cliente
- **Distribuição Geográfica**: Análise regional
- **Clientes Recorrentes**: Identificação de padrões

### 📖 **Guia de Usuário**
- **Navegação**: Como usar o dashboard
- **Funcionalidades**: Explicação de cada recurso
- **Métricas**: Definição dos KPIs
- **Interações**: Como interagir com os visuais
- **Filtros**: Como aplicar segmentações

### 📊 **Análise Desejada**
- Dashboards customizáveis
- Análises específicas por demanda
- Filtros avançados

### 📈 **Funil de Vendas**
- **Leads Gerados**: Total de leads capturados
- **Leads Convertidos**: Taxa de conversão
- **Negócios Fechados**: Fechamentos efetivos
- **Taxas de Conversão**: Métricas de performance

## 🔢 Medidas Principais

### 📊 **Métricas Quantitativas**
- `#Total pedidos`: Contagem total de pedidos
- `#Pedidos cancelados`: Pedidos cancelados
- `#Pedidos aprovados`: Pedidos aprovados
- `#Pedidos entregues`: Pedidos entregues
- `#Clientes únicos`: Clientes distintos
- `#Vendedores únicos`: Vendedores ativos

### 💰 **Métricas Financeiras**
- `$Valor Frete`: Soma do valor do frete
- `$Valor Produto`: Soma do valor dos produtos
- `$Valor Total (Fat. Bruto)`: Faturamento bruto
- `$Receita (Fat. Líquido)`: Receita líquida
- `$Ticket Médio`: Ticket médio por pedido
- `$LTV Médio`: Lifetime Value médio

### 📈 **Métricas de Performance**
- `% Pedidos Cancelados`: Taxa de cancelamento
- `% Conversão Leads → Oportunidades`: Taxa de conversão
- `% Conversão Oportunidades → Clientes`: Taxa de fechamento
- `Taxa Recompra %`: Taxa de recompra de clientes

### 📊 **Análises Temporais**
- Comparativos mês anterior vs atual
- Variações percentuais
- Tendências e sazonalidade

## 🎨 Recursos Visuais

### 🖼️ **Recursos Estáticos**
- **Capa (3).svg**: Imagem de capa do dashboard
- **Pg_01_(2).svg**: Imagens de fundo das páginas
- **icon.png**: Ícones personalizados

### 🎨 **Tema Visual**
- **Base Theme**: CY24SU10
- **Cores**: Paleta personalizada para e-commerce
- **Layout**: Responsivo e moderno

## 🔧 Configurações Técnicas

### 📊 **Power BI Features**
- **Auto Recovery**: Habilitado
- **Enhanced Tooltips**: Ativado
- **Export Data Mode**: AllowSummarized
- **Drill Filter**: Habilitado

### 🗄️ **Fonte de Dados**
- **Tipo**: ODBC DataSource
- **Parâmetro**: CaminhoConexaoOlist
- **Modo**: Import
- **Cultura**: pt-BR

### 🔗 **Relacionamentos**
- Relacionamentos automáticos entre tabelas
- Hierarquias de data configuradas
- Filtros cross-filtering ativos

## 📋 Funcionalidades Principais

### 🔍 **Filtros e Segmentação**
- Filtros por período
- Segmentação por região
- Filtros por status de pedido
- Análise por vendedor

### 📊 **Visualizações Interativas**
- Gráficos de linha para tendências
- Gráficos de barras para comparações
- Mapas para análise geográfica
- Cards para métricas principais

### 📈 **Análises Avançadas**
- Análise de cohort
- Funil de vendas
- Análise de sazonalidade
- Comparativos período a período

## 🚀 Como Usar

### 📖 **Navegação**
1. **Home Page**: Visão geral e navegação
2. **Financeiro**: Análise de receita e custos
3. **Sellers**: Performance de vendedores
4. **Customers**: Análise de clientes
5. **Guia de Usuário**: Instruções de uso
6. **Análise Desejada**: Dashboards customizáveis
7. **Funil de Vendas**: Análise de conversões

### 🎯 **Filtros Principais**
- **Período**: Selecione o intervalo de datas
- **Região**: Filtre por estado/cidade
- **Status**: Filtre por status do pedido
- **Vendedor**: Análise individual

### 📊 **Métricas de Acompanhamento**
- Receita mensal e variação
- Taxa de cancelamento
- Performance de vendedores
- Conversão de leads

## 🔄 Atualizações e Manutenção

### 📅 **Frequência de Atualização**
- **Dados**: Atualização diária recomendada
- **Relatórios**: Revisão semanal
- **Métricas**: Acompanhamento contínuo

### 🛠️ **Manutenção**
- Verificação de conectividade com fonte de dados
- Validação de medidas e cálculos
- Atualização de filtros e segmentações
- Revisão de performance do dashboard

## 📊 Tratamento e Análise de Dados em SQL

### 🎯 **Metodologia de Documentação de Queries**

Cada consulta SQL desenvolvida segue um padrão estruturado de documentação que inclui:

- **📝 Código SQL**: Implementação técnica da consulta
- **🎯 Objetivo**: Pergunta de negócio que a consulta busca responder
- **💡 Racional**: Justificativa para criação da consulta
- **🔍 Insight Esperado**: O que a consulta pode revelar sobre a operação

### 📋 **Exemplo de Documentação**

```sql
-- Objetivo: Descobrir os clientes mais recorrentes
-- Racional: entender quem são os clientes que mais
-- compram, para identificar oportunidades de retenção

SELECT customer_unique_id,
       COUNT(order_id) AS total_pedidos
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_status = 'delivered'
GROUP BY customer_unique_id
ORDER BY total_pedidos DESC;
```

**📊 Insight Esperado**: Identificar clientes com maior frequência de compra para estratégias de retenção e programas de fidelidade.

### 🗃️ **Queries Principais do Projeto**

#### 1. **Análise de Clientes Recorrentes**

```sql
-- Objetivo: Identificar clientes com maior valor de lifetime
-- Racional: Segmentar clientes por valor total gasto para estratégias de upselling
-- Insight: Clientes de alto valor para programas VIP

SELECT 
    c.customer_unique_id,
    c.customer_city,
    c.customer_state,
    COUNT(DISTINCT o.order_id) as total_pedidos,
    SUM(o.vlr_total_pago) as valor_total_gasto,
    AVG(o.vlr_total_pago) as ticket_medio
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_status = 'delivered'
GROUP BY c.customer_unique_id, c.customer_city, c.customer_state
HAVING COUNT(DISTINCT o.order_id) > 1
ORDER BY valor_total_gasto DESC;
```

#### 2. **Performance de Vendedores**

```sql
-- Objetivo: Avaliar performance individual dos vendedores
-- Racional: Identificar top performers e oportunidades de melhoria
-- Insight: Ranking de vendedores para reconhecimento e treinamento

SELECT 
    s.seller_id,
    COUNT(DISTINCT o.order_id) as total_vendas,
    SUM(o.vlr_total_pago) as receita_gerada,
    AVG(o.review_score_medio) as avaliacao_media,
    COUNT(DISTINCT o.customer_id) as clientes_unicos
FROM orders o
JOIN sellers s ON o.seller_id = s.seller_id
WHERE o.order_status = 'delivered'
GROUP BY s.seller_id
ORDER BY receita_gerada DESC;
```

#### 3. **Análise Geográfica de Vendas**

```sql
-- Objetivo: Mapear distribuição geográfica das vendas
-- Racional: Identificar regiões de maior potencial e oportunidades de expansão
-- Insight: Concentração de vendas por estado para estratégias regionais

SELECT 
    c.customer_state,
    COUNT(DISTINCT o.order_id) as total_pedidos,
    SUM(o.vlr_total_pago) as receita_estado,
    COUNT(DISTINCT c.customer_id) as clientes_unicos,
    AVG(o.vlr_total_pago) as ticket_medio_estado
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_status = 'delivered'
GROUP BY c.customer_state
ORDER BY receita_estado DESC;
```

#### 4. **Análise de Sazonalidade**

```sql
-- Objetivo: Identificar padrões sazonais nas vendas
-- Racional: Planejamento de estoque e campanhas baseado em tendências temporais
-- Insight: Períodos de maior/menor demanda para otimização operacional

SELECT 
    EXTRACT(YEAR FROM o.dt_pedido) as ano,
    EXTRACT(MONTH FROM o.dt_pedido) as mes,
    COUNT(DISTINCT o.order_id) as total_pedidos,
    SUM(o.vlr_total_pago) as receita_mensal,
    AVG(o.vlr_total_pago) as ticket_medio_mensal
FROM orders o
WHERE o.order_status = 'delivered'
GROUP BY EXTRACT(YEAR FROM o.dt_pedido), EXTRACT(MONTH FROM o.dt_pedido)
ORDER BY ano, mes;
```

#### 5. **Análise de Cancelamentos**

```sql
-- Objetivo: Investigar causas de cancelamentos
-- Racional: Reduzir taxa de cancelamento para aumentar receita
-- Insight: Padrões de cancelamento por região, vendedor ou período

SELECT 
    c.customer_state,
    s.seller_id,
    COUNT(CASE WHEN o.order_status = 'canceled' THEN 1 END) as pedidos_cancelados,
    COUNT(o.order_id) as total_pedidos,
    ROUND(
        COUNT(CASE WHEN o.order_status = 'canceled' THEN 1 END) * 100.0 / COUNT(o.order_id), 2
    ) as taxa_cancelamento
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN sellers s ON o.seller_id = s.seller_id
GROUP BY c.customer_state, s.seller_id
HAVING COUNT(o.order_id) > 10
ORDER BY taxa_cancelamento DESC;
```

#### 6. **Análise de Produtos Mais Vendidos**

```sql
-- Objetivo: Identificar produtos com maior performance
-- Racional: Otimizar mix de produtos e estratégias de marketing
-- Insight: Produtos de maior demanda para gestão de estoque

SELECT 
    p.product_category_name,
    COUNT(DISTINCT o.order_id) as total_vendas,
    SUM(o.price) as receita_categoria,
    COUNT(DISTINCT o.customer_id) as clientes_unicos,
    AVG(o.review_score_medio) as avaliacao_media
FROM orders o
JOIN products p ON o.product_id = p.product_id
WHERE o.order_status = 'delivered'
GROUP BY p.product_category_name
ORDER BY receita_categoria DESC;
```

### 📈 **Entregas Esperadas do Desafio**

#### 🎯 **Objetivos de Negócio**
- **Análise de Performance**: Identificar métricas-chave de performance
- **Segmentação de Clientes**: Criar personas baseadas em comportamento
- **Otimização de Vendas**: Melhorar conversão e retenção
- **Análise Geográfica**: Expandir para novos mercados
- **Gestão de Produtos**: Otimizar mix e estoque

#### 📊 **Dashboards Desenvolvidos**
- **Dashboard Executivo**: Visão geral para C-level
- **Dashboard Comercial**: Análise de vendas e funil
- **Dashboard Operacional**: Métricas operacionais
- **Dashboard Financeiro**: Análise de receita e custos

#### 🔍 **Insights Gerados**
- **Padrões de Comportamento**: Identificação de tendências
- **Oportunidades de Crescimento**: Áreas de expansão
- **Alertas de Performance**: Indicadores de atenção
- **Recomendações Estratégicas**: Ações baseadas em dados

#### 📋 **Documentação Técnica**
- **Modelo de Dados**: Estrutura e relacionamentos
- **Queries SQL**: Consultas documentadas
- **Medidas DAX**: Cálculos e métricas
- **Visualizações**: Tipos de gráficos e filtros

## 📖 Guia do Usuário

### 🎯 **Acesso ao Guia**
- **Página Dedicada**: Acesse a página "📖 Guia de Usuário" no dashboard
- **Arquivo HTML**: Disponível em `guia_usuario_olist.html`
- **Funcionalidades Explicadas**: Todas as interações e recursos documentados

### 📋 **Conteúdo do Guia**
- **Navegação**: Como usar cada página do dashboard
- **Funcionalidades**: Explicação detalhada de cada recurso
- **Métricas**: Definição e interpretação dos KPIs
- **Interações**: Como usar filtros, drill-down e outras funcionalidades
- **Visualizações**: Tipos de gráficos e suas aplicações

### 🔧 **Recursos Documentados**
- **Filtros e Segmentação**: Como aplicar e remover filtros
- **Drill Down/Up**: Navegação hierárquica nos dados
- **Modo Foco**: Destaque de áreas específicas
- **Exportação**: Como exportar dados e relatórios
- **Interações**: Personalização de visualizações

## 📞 Suporte e Contato

Para dúvidas ou suporte técnico relacionado ao dashboard, entre em contato com a equipe de Business Intelligence.

---

**Desenvolvido com ❤️ para análise de dados do e-commerce OLIST**

*Última atualização: Outubro 2025*
