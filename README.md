# Power BI com IA

IA que analisa o modelo do Power BI, escreve DAX e monta o relatório escrevendo direto nos arquivos do projeto, com o Power BI Desktop recarregando a tela na hora.

> Repositório de apresentação. O código é fechado.

## O que faz

- **Analisa antes de desenhar:** roda DAX contra o modelo, acha o que está fora da curva e só depois monta as páginas.
- **Escreve DAX** e explica, diagnostica e otimiza medidas existentes.
- **Power Query (M), relacionamentos, inteligência de tempo, grupos de cálculo, parâmetros e segurança por linha (RLS)**, cada um com um especialista próprio.
- **Monta o relatório** escrevendo os arquivos do formato PBIP/PBIR: páginas, visuais, títulos e formatação.
- **Ajusta o modelo** (TMDL): nomes em português, formatos e medidas.
- **Confere boas práticas do modelo** com as regras do Best Practice Analyzer.
- **Testes de regressão de medidas DAX:** cada medida tem casos com filtro e resultado esperado.

## Como funciona

```
Power BI Desktop (modo desenvolvedor)
        ▲                     │
        │ recarrega            │ consulta DAX (XMLA)
        │                     ▼
Arquivos PBIP/PBIR  ◄──  Agente de IA (qualquer modelo)
(páginas, visuais,            │
 modelo TMDL)                 ▼
                     Análise ──► Achados ──► Relatório
```

A ponte fala com o Power BI Desktop pelo canal local que ele abre no modo desenvolvedor: lê o estado do arquivo e manda recarregar depois de cada mudança. Visual alterado aparece na hora; página nova pede reabrir o arquivo.

## Exemplo medido

Relatório de 3 páginas com 27 visuais sobre a Financial Sample, a base pública de exemplo da Microsoft. Os achados saíram de consultas DAX, não de olhar gráfico:

- O segmento Enterprise tem 19,6 milhões de receita e margem de -3,1%, negativa nos cinco países.
- Do desconto "None" ao "High", a margem cai de 21,9% para 9,1%, e o volume extra é marginal.
- Os EUA lideram a receita (25,0 milhões) e têm a pior margem (12,0%).
- 2013 tem só 4 meses: comparar direto com 2014 produziria um falso "+249%".
- Outubro e dezembro somam 26% do ano, e novembro é o vale entre os dois picos.

## Régua de acabamento

- Cada página responde uma pergunta e abre com uma frase dizendo o que foi encontrado.
- O título diz o achado, não o conteúdo.
- Rótulo no dado em vez de legenda; sem eixo de valor quando o rótulo já mostra o número.
- Cor com significado: uma cor neutra, vermelho só onde é negativo.
- Antes de publicar qualquer variação, conferir se os períodos são comparáveis.

## Tipos de visual testados

Coluna, barra, linha, pizza, funil, cartão, segmentação, tabela, matriz, combinado de linha e coluna, caixa de texto e forma.

## Tecnologias

Python, Power BI Desktop (PBIP, PBIR, TMDL), DAX, Power Query (M), XMLA. O agente funciona com modelos de vários provedores e com modelos locais.

---

Ivana Cruz · Código fechado · Todos os direitos reservados.
