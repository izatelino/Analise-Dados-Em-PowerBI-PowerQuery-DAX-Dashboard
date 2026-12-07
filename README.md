# Painel Comercial em Power BI

Dashboard interativo de vendas feito em Power BI, com fundo e identidade visual desenhados sob medida. Em uma única tela, o painel mostra a receita, o volume de vendas e o desempenho por mês, categoria, produto, estado e dia da semana.

![Dashboard](Downloads/Imagem_powerbi_analisedados_12-26.jpg)

> Projeto pessoal de estudo. Os dados são fictícios.

## Objetivo

Transformar uma base de vendas em um painel que responda rápido a perguntas de negócio:

- Quanto a empresa faturou e qual é o ticket médio?
- Quais categorias e produtos mais vendem?
- Quais estados mais contribuem para a receita?
- Como a receita evolui ao longo dos meses?
- Em quais dias da semana as vendas se concentram?

## Ferramentas

- **Power BI Desktop**: modelagem e visualização
- **Power Query**: tratamento e conversão dos tipos de dados
- **DAX**: medidas e colunas calculadas
- **SVG e PNG**: fundo da página criado do zero, em 1920 × 1080

## Dados

Base fictícia com **200 vendas**, de 12/12/2024 a 10/06/2025, com 7 estados, 5 categorias e 25 produtos. O arquivo está em [`dados/`](dados/).

| Coluna | Descrição |
|---|---|
| `data_venda` | Data da venda |
| `nome_cliente` | Nome do cliente |
| `estado` | UF da venda |
| `nome_produto` | Produto vendido |
| `categoria` | Categoria do produto |
| `quantidade` | Unidades vendidas |
| `preco_unitario` | Preço por unidade (texto no formato brasileiro, ex.: `1.610,73`) |
| `total_venda` | Valor total da venda (`quantidade × preco_unitario`) |
| `quantidade_estoque` | Quantidade em estoque |
| `localizacao_estoque` | Posição do produto no estoque |
| `ano`, `mes`, `dia` | Partes da data |
| `dia da semana` | De 1 a 7 (1 = domingo, 7 = sábado) |

## Tratamento dos dados (Power Query)

Os valores numéricos vinham em formatos diferentes, o que gerava totais errados na primeira importação. Para corrigir:

- `total_venda` usa **ponto** como separador decimal. Foi convertida com *Alterar Tipo → Usando Localidade → Número Decimal → Inglês (Estados Unidos)*.
- `preco_unitario` usa **vírgula** decimal e ponto de milhar. Foi convertida com a localidade *Português (Brasil)*.
- `data_venda` foi convertida para o tipo Data, e `quantidade` e as colunas de data para Número Inteiro.
- Validação: `quantidade × preco_unitario` coincide com `total_venda` nas 200 linhas, e a receita total conferida contra a fonte é de **R$ 1.682.529,38**.

## Medidas e colunas calculadas (DAX)

```
MesAno = FORMAT(vendas[data_venda], "yyyy-MM")
DiaSemana = SWITCH(vendas[dia da semana], 1,"Dom", 2,"Seg", 3,"Ter", 4,"Qua", 5,"Qui", 6,"Sex", 7,"Sáb")
```

`MesAno` e `DiaSemana` são colunas calculadas usadas nos eixos dos gráficos. `DiaSemana` é ordenada pela coluna `dia da semana`, e `MesAno` mantém os meses em ordem cronológica.

## Estrutura do painel

| Bloco | Visual | Campos |
|---|---|---|
| Receita total | Cartão | Soma de `total_venda` |
| Vendas realizadas | Cartão | Contagem de `data_venda` |
| Unidades vendidas | Cartão | Soma de `quantidade` |
| Ticket médio | Cartão | Média de `total_venda` |
| Receita por mês | Colunas | Eixo X: `MesAno`; Eixo Y: `total_venda` |
| Receita por categoria | Barras | `categoria` × `total_venda` |
| Produtos mais vendidos | Colunas | `nome_produto` × `quantidade` |
| Receita por estado | Pizza | `estado` × `total_venda` |
| Vendas por dia da semana | Colunas | `DiaSemana` × contagem de `data_venda` |
| Filtros | Segmentação (lista suspensa) | período, `estado` e `categoria` |

## Principais resultados

- **Visão geral:** receita total de R$ 1.682.529,38, em 200 vendas e 1.161 unidades, com ticket médio de R$ 8.412,65.
- **Estados:** a Bahia lidera, com R$ 393.873 (23,4% da receita). Minas Gerais tem a menor participação, com R$ 155.064 (9,2%).
- **Categorias:** Alimentos (22,5%) e Vestuário (21,6%) somam 44% da receita. Móveis é a menor, com 17,0%.
- **Produtos:** Jogo de Tabuleiro é o mais vendido em unidades (77) e também em receita (R$ 123.876).
- **Meses:** fevereiro de 2025 teve a maior receita, com R$ 315.849. Dezembro de 2024 e junho de 2025 são meses parciais, pois a base começa no dia 12 e termina no dia 10.
- **Dia da semana:** o domingo tem mais vendas em quantidade (37), mas a sexta-feira gera a maior receita (R$ 372.578). A quarta-feira é o dia mais fraco.

## Design

O fundo foi desenhado em SVG, com paleta azul-marinho, turquesa e violeta, e exportado em PNG. Os visuais ficam transparentes sobre os painéis desenhados, e um tema JSON mantém as cores dos gráficos.

Arquivos em [`design/`](design/):

- `fundo_dashboard_powerbi.png`: fundo da página (1920 × 1080)
- `fundo_dashboard.svg`: versão vetorial editável
- `tema_powerbi.json`: tema com as cores e a formatação dos visuais

## Como abrir

1. Baixe o arquivo `.pbix` da pasta [`dashboard/`](dashboard/).
2. Abra no **Power BI Desktop**.
3. Se pedir para reconectar a fonte, aponte para `dados/dados_venda_empresa1.csv`.
4. Para aplicar o tema, vá em *Exibir → Temas → Procurar temas* e escolha `design/tema_powerbi.json`.

## Estrutura do repositório

```
.
├── README.md
├── dados/
│   └── dados_venda_empresa1.csv
├── dashboard/
│   └── (arquivo .pbix)
├── design/
│   ├── fundo_dashboard_powerbi.png
│   ├── fundo_dashboard.svg
│   └── tema_powerbi.json
└── images/
    └── dashboard.png
```

## Autora

**Izabela Telino Borges**
Estudante de Análise e Desenvolvimento de Sistemas, em busca de estágio em Análise de Dados.
[LinkedIn](https://www.linkedin.com/in/izabelatelino-606b0241b) · izatelino@gmail.com
