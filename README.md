# Desafio 03: O Mistério do Festival Ilha do Som

Trilha 03, Intertrilhas Automação com IA e Dados.

O Festival Ilha do Som 2026, em São Luís (MA), teve prejuízo nos bares e na praça de alimentação nos dias 14/11 e 15/11/2026, mesmo com os ingressos esgotados. O squad cruzou as vendas com os relatos do público para descobrir se a perda veio de filas, falta de estoque ou falhas no pagamento.

## 1. Squad

| Integrante | Trilha |
|---|---|
| Arthur Azevedo | Ciência de Dados |
| João Arthur | Ciência de Dados |
| Thiago Henrique | Ciência de Dados |
| Geovane de Oliveira | Ciência de Dados |
| Carla Bianca | Ciência de Dados |
| Eduarda Isabelly | Automação |

## 2. Ferramenta usada

Google Sheets e Python.

O tratamento, o cruzamento, os mapas de calor e o Resumo foram feitos no Google Sheets. A análise em Python ([analise/analise.ipynb](analise/analise.ipynb)) lê a planilha, refaz os cálculos e chega ao mesmo resultado.

## 3. Planilha do squad

[Planilha do squad, Desafio 03 (Festival Ilha do Som)](https://docs.google.com/spreadsheets/d/1Z35RdEjgYYnfuUWsT--6v8K-rmjNBFmL9rS4e0z-BWU/edit?usp=sharing)

Compartilhada como "Qualquer pessoa com o link: Leitor".

## 4. Como fizemos

- **Tratamento das vendas:** a aba Vendas foi limpa de 134 para 128 registros, com 4 setores e 4 faixas horárias padronizados. O valor vendido, que vinha como texto ("R$ 1.239,64"), foi convertido para número na coluna valor_numero, somando R$ 225.993,47.
- **Preparação dos relatos:** os 49 relatos coletados do site pela automação receberam a hora, tirada de data_hora, e a faixa horária correspondente, escrita igual à da aba Vendas.
- **Cruzamento:** as 16 combinações de setor e faixa horária, com valor vendido, transações recusadas, relatos de problema (Fila, Estoque ou Pagamento), relatos de estoque, média de estrelas e variação de vendas em relação à faixa anterior.
- **Mapas de calor:** um do valor vendido e outro dos relatos de problema, por setor e faixa horária, para achar onde as reclamações coincidem com a queda nas vendas.

Os números conferem com os de conferência da aba LEIA-ME.

## 5. Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos de problema](imagens/mapa_relatos.png)

## 6. Respostas às 3 perguntas

**1. Em qual horário e setor houve mais reclamação?**
Na Praça de Alimentação, das 20h às 22h, com 10 relatos de problema, o dobro do segundo colocado (5). A faixa das 20h às 22h concentrou 22 dos 39 relatos de problema do festival.

**2. Qual foi o principal motivo das reclamações em cada local?**
- Praça de Alimentação: Estoque (5 de 11 relatos de problema).
- Bar Central: Fila (5 de 12).
- Bar Lagoa: Fila e Pagamento empatados (3 de 7 cada).
- Bar Palco Principal: Pagamento (4 de 9).

No ponto crítico, das 20h às 22h na Praça, foram 4 relatos de Estoque, 3 de Fila e 3 de Pagamento.

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**
Na Praça de Alimentação, das 20h às 22h. As vendas caíram 18,5% (de R$ 33.803,26 para R$ 27.538,66) justamente no horário de pico, enquanto os três bares cresceram entre 66,8% e 91,8%. Na mesma faixa, o estoque ficou zerado em 8 de 8 horários e houve 58 transações recusadas.

## 7. Resumo (contrato de saída)

| Campo | Valor |
|---|---|
| ponto_critico | Praça de Alimentação, 20h - 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 10 |
| variacao_vendas | -18,5% |
| recomendacoes | As 3 recomendações abaixo |

## 8. Recomendações para a diretoria

1. Reforçar o estoque de insumos críticos e pratos típicos (como camarão, arroz de cuxá, peixe e caranguejo) com reposição programada às 19h30 na Praça de Alimentação na faixa 20h - 22h, eliminando o estoque zerado registrado nos 8 horários de pico (4 relatos de estoque e queda de -18,5% nas vendas).

2. Instalar link de internet dedicado/redundante e contingência offline para o sistema de fichas e pulseiras cashless na Praça de Alimentação entre 20h e 22h, reduzindo as 58 transações recusadas no período (pico de 26 recusas às 21h no dia 14/11 e 25 às 21h no dia 15/11).

3. Manter os 6 caixas operando integralmente durante toda a faixa 20h - 22h e separar as filas de pagamento e retirada de pedidos na Praça de Alimentação, evitando a redução para 4 caixas ocorrida no dia 14/11 e os tempos de espera de 50 a 60 minutos relatados pelo público.

## Arquivos do repositório

```
analise/
  analise.ipynb          análise em Python, já executada
  requirements.txt       bibliotecas usadas
dados/
  relatos.csv            49 relatos com hora e faixa horária
  vendas_original.csv    134 registros, como vieram
  vendas_tratadas.csv    128 registros limpos, com valor_numero
  cruzamento.csv         16 combinações de setor e faixa horária
imagens/                 mapas de calor e gráficos
relatorio/               relatório executivo em PDF
```

Relatório executivo completo: [relatorio/DESAFIO03_O_Misterio_do_Festival_Ilha_do_Som.pdf](relatorio/DESAFIO03_O_Misterio_do_Festival_Ilha_do_Som.pdf)

Para rodar a análise sem instalar nada: [abrir no Google Colab](https://colab.research.google.com/github/Geovaneoliveirama/desafio03-festival-ilha-do-som/blob/main/analise/analise.ipynb).
