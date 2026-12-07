# Medidas DAX — Funil e conversão de orçamentos

Medidas que escrevi na **Fase 2** do Bootcamp Educadados (Power BI), em squad de 4 pessoas. Base: tabela `orcamentos` (importada de `orcamentos.xlsx`), relacionada à tabela `filiais`.

Os valores citados abaixo vêm do relatório publicado (setembro/2026, todas as filiais).

---

## 1. Contagens do funil

### Orçamentos Criados
**O que mede:** total de orçamentos gerados no período filtrado. É a base das demais medidas do funil (3.976 no mês).

```dax
Orcamentos Criados = COUNTROWS(orcamentos)
```

### Orçamentos Aprovados
**O que mede:** orçamentos com status "Aprovado" (1.344).

```dax
Orcamentos Aprovados =
CALCULATE([Orcamentos Criados], orcamentos[status] = "Aprovado")
```

### Orçamentos Perdidos
**O que mede:** orçamentos com status "Perdido" (400).

```dax
Orcamentos Perdidos =
CALCULATE([Orcamentos Criados], orcamentos[status] = "Perdido")
```

### Orçamentos Pendentes
**O que mede:** orçamentos que ainda não foram aprovados nem perdidos (2.232).
**Atenção:** a medida assume que só existem três situações. Confirmei na coluna `status` que [escreva aqui os valores distintos que você encontrou].

```dax
Orcamentos Pendentes =
[Orcamentos Criados] - [Orcamentos Aprovados] - [Orcamentos Perdidos]
```

---

## 2. Taxa de conversão

### % Taxa de Conversao
**O que mede:** aprovados ÷ criados, pela data do orçamento (33,8% no mês).
**Por que `DIVIDE`:** [escreva: o que a função faz que a divisão com `/` não faz?]
**Limitação:** o denominador inclui os orçamentos pendentes. [escreva: o que isso significa para a leitura de 33,8%?]

```dax
% Taxa de Conversao =
DIVIDE([Orcamentos Aprovados], [Orcamentos Criados])
```

### % Media da Rede
**O que mede:** a taxa de conversão de toda a rede, ignorando o filtro de filial, mas respeitando ano e mês. Serve de referência para comparar cada filial.
**Por que `REMOVEFILTERS`:** [escreva com suas palavras o que acontece sem ele quando você filtra uma filial].

```dax
% Media da Rede =
CALCULATE([% Taxa de Conversao], REMOVEFILTERS(filiais))
```

### Meta Batida e Conversao Abaixo da Media
**O que mede:** marca "Sim" para filiais que atingiram a meta de valor, mas têm conversão abaixo da média da rede. É um alerta: a meta foi batida, mas há espaço para converter mais orçamentos.
**Por que a condição `NOT ISBLANK(Conv)`:** numa comparação, o DAX trata vazio como zero. Sem a condição, uma filial que bateu a meta mas não teve orçamentos no período seria marcada como "Sim", porque 0 < Media é verdadeiro. Com ela, filiais sem conversão calculada ficam como "Não".

```dax
Meta Batida e Conversao Abaixo da Media =
VAR Conv  = [% Taxa de Conversao]
VAR Media = [% Media da Rede]
VAR Ating = [% Ating Valor]
RETURN
IF(
    NOT ISBLANK(Conv) && Ating >= 1 && Conv < Media,
    "Sim",
    "Não"
)
```

---

## 3. Desconto e perdas

### Desconto Medio Ponderado
**O que mede:** desconto médio concedido, ponderado pelo valor (8,46% no mês).
**Por que ponderado e não a média simples dos percentuais:** [escreva com suas palavras, de preferência com um exemplo numérico: um orçamento de R$ 100 com 50% de desconto e um de R$ 10.000 com 5%. Qual número cada método dá, e qual representa melhor o desconto real da rede?]

```dax
Desconto Medio Ponderado =
DIVIDE(SUM(orcamentos[valor_desconto]), SUM(orcamentos[valor_bruto]))
```

### Valor Liquido Perdido
**O que mede:** valor líquido dos orçamentos perdidos (R$ 2.164.468 no mês).

```dax
Valor Liquido Perdido =
CALCULATE(SUM(orcamentos[valor_liquido]), orcamentos[status] = "Perdido")
```

### Pergunta 3
**O que mede:** percentual do valor perdido em relação ao valor líquido vendido (22,18% no mês). O nome vem da "pergunta 3" do enunciado do bootcamp.

```dax
Pergunta 3 =
DIVIDE([Valor Liquido Perdido], [Valor Líquido])
```

---

## Insights

[Escreva 2 ou 3 conclusões que esses números permitem, com suas palavras. Algumas perguntas para guiar:
- Se considerar só os orçamentos que já foram decididos (aprovados + perdidos), como fica a conversão?
- Qual filial concentra a maior perda de valor?
- A conversão varia de cerca de 14% a 54% entre filiais. Onde você agiria primeiro?]
