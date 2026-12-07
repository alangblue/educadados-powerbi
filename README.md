# Relatório Comercial — Rede Aurora Odontologia (Power BI)

Projeto do **Bootcamp Educadados** (Power BI), desenvolvido em **squad de 4 pessoas**. Os dados são fictícios, fornecidos pelo bootcamp, e os números do relatório se referem a setembro/2026.

**Ferramentas:** Power BI, DAX, Power Query, Excel

**Status:** Fases 1 e 2 concluídas; as demais fases (3 a 5) estão em andamento.

## O problema

A Rede Aurora Odontologia tem várias filiais e precisa acompanhar vendas, metas e orçamentos. O relatório precisa responder às seguintes perguntas:

### Vendas e metas (Fase 1)

- Qual foi o valor líquido vendido pela rede e qual percentual da meta de valor ele representa?
- Qual filial vendeu mais em valor líquido e qual o percentual de atingimento da meta de valor dela?
- Qual cidade teve mais vendas em quantidade (número de vendas)? Ela também é a primeira em valor líquido?
- Entre os vendedores com meta de valor, qual está mais distante da própria meta, em percentual de atingimento?
- Qual grupo de serviço mais vendeu em valor e qual a sua participação no total da rede?

### Funil de orçamentos (Fase 2)

- Qual filial teve a maior taxa de conversão de orçamentos e ela bateu a meta de valor?
- Qual foi o valor líquido de orçamentos perdidos da rede em setembro/2026 e quanto ele representa do valor líquido vendido no mês?
- Quais filiais bateram a meta de valor com taxa de conversão abaixo da média da rede?

## O que eu fiz

| Fase | Minha responsabilidade |
|---|---|
| **Fase 1 — Visuais** | Identidade visual e layout; gráficos por filial, por grupo de serviço e das 10 maiores cidades; matrizes por profissional e por vendedor; tabela por serviço; cartões de indicadores gerais; filtro de mês e ano; navegação entre as páginas; formatação condicional e acabamento. |
| **Fase 2 — DAX** | Medidas do funil de orçamentos: criados, aprovados, perdidos e pendentes; taxa de conversão por filial e média da rede; desconto médio ponderado pelo valor; valor líquido perdido. |

As demais páginas do relatório (Grupos de serviço, Atingimento por filial e Alertas de Metas) foram feitas por outros integrantes do squad.

## Visão geral

![Visão geral](prints/visao-geral.png)

Indicadores de vendas contra a meta, valor líquido por filial e por cidade, e valor bruto contra meta por grupo de serviço.

## Detalhamento

![Detalhamento](prints/detalhamento.png)

Valor líquido contra a meta por vendedor e por profissional, com formatação condicional no percentual atingido, e valor bruto por serviço.

## Funil de orçamentos

![Funil de orçamentos](prints/funil-orcamentos.png)

Funil de gerados, aprovados e perdidos, com a taxa de conversão por filial comparada à média da rede.

As fórmulas estão em [`medidas-dax.md`](medidas-dax.md).

## Principais insights

### Vendas e metas (Fase 1)

A rede vendeu R$ 9,76 milhões (101,7% da meta de valor), mas apenas 98,2% da meta total de quantidade. O valor médio por venda foi de R$ 5.594, cerca de 3,6% acima dos R$ 5.401 planejados. Com isso, o ticket médio compensou o volume menor de vendas. Um próximo passo seria usar a página de Detalhamento para analisar em quais serviços, vendedores ou profissionais a quantidade ficou abaixo da meta.

### Funil de orçamentos (Fase 2)

Dos 3.976 orçamentos gerados em setembro, 1.344 foram aprovados (33,8%) e 400 perdidos (10,06%). Os outros 2.232 (56,14%) ainda estão pendentes, e isso puxa a taxa para baixo. Entre os orçamentos que já tiveram resposta, 77,1% foram aprovados (cálculo feito a partir do funil). Ou seja, a conversão entre os decididos é alta, e o principal ponto de atenção é a fila de orçamentos sem resposta.

## Decisões de cálculo

- **Desconto médio ponderado:** a medida divide o total de desconto em reais pelo total do valor bruto, e não tira a média dos percentuais de cada orçamento. Assim, um orçamento de R$ 10.000 pesa mais do que um de R$ 100, e o resultado representa o desconto real concedido pela rede. Na média simples, um desconto alto em um orçamento pequeno distorceria o número.
- **Taxa de conversão:** o denominador é o total de orçamentos gerados, e isso inclui os pendentes, que ainda não foram respondidos (56% do funil em setembro). Por isso os 33,8% de conversão não significam que a maioria dos clientes recusou: entre os orçamentos já decididos, 77,1% foram aprovados.

## Validação

Conferi que os números fecham entre as páginas: criados − aprovados − perdidos = pendentes, e os indicadores da visão geral batem com as metas.

## Autor

**Alan Gonzaga de Souza** — [LinkedIn](https://linkedin.com/in/alangonz) | [GitHub](https://github.com/alangblue)
