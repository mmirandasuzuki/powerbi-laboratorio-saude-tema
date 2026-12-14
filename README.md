# Laboratório Saúde + 

Tema JSON personalizado para o dashboard **Desempenho de Atendimento - Laboratório Saúde +**, um projeto de estudo em Power BI sobre metas de faturamento e de atendimentos de um laboratório fictício.

![Prévia do dashboard](docs/dashboard.png)

## O que tem aqui

| Arquivo | Descrição |
| --- | --- |
| `Tema.json` | Tema do Power BI: paleta em azul pastel, tipografia DIN e cores de status |
| `docs/dashboard.png` | Print do dashboard com o tema aplicado |

> O arquivo `.pbix` e os dados não fazem parte deste repositório. O projeto foi feito para estudo, com dados fictícios.

## Como aplicar o tema

1. Abra o Power BI Desktop.
2. Vá em **Exibição → Temas → Procurar temas**.
3. Selecione o arquivo `Tema.json` e confirme.

> Visuais com cor ou fonte formatadas manualmente ignoram o tema. Nesses casos, use **Redefinir para padrão** no visual.

## Paleta

| Uso | Cor |
| --- | --- |
| Série principal | `#8DB3E2` |
| Destaque (ex.: acima da meta) | `#2F5D8C` |
| Alerta (ex.: abaixo da meta) | `#E58F7A` |
| Positivo | `#7CC4B8` |
| Atenção | `#F2C879` |
| Neutro | `#B7C6D4` |

O mapa de calor usa um degradê de `#E9EEF5` (menor valor) a `#2F5D8C` (maior valor), passando por `#8DB3E2`.

## Tipografia

- **DIN**: títulos e rótulos.
- **DIN Light**: números grandes dos cartões.

São fontes disponíveis no Power BI. Se uma fonte não existir no computador de quem abrir, o Power BI usa uma fonte reserva.

## Sobre o projeto

O dashboard mostra:

- faturamento e atendimentos contra as metas mensais, com meta que escala conforme o período filtrado;
- colunas "até a meta" e "acima da meta", que evidenciam o excedente;
- fluxo de atendimento por dia da semana e hora, em mapa de calor;
- caixa de insight dinâmica com o horário de pico.

Case completo no portfólio: [[link do Notion]](https://app.notion.com/p/Case-5-Desempenho-de-Atendimento-Metas-e-insights-CSV-BI-4365a7e8bd73803eab7cffd6a17c6645?source=copy_link)

## Autoria

Marina Suzuki
