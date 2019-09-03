# Referências
[Perguntas e Respostas da IRPF 2017](https://idg.receita.fazenda.gov.br/interface/cidadao/irpf/2017/perguntao/pir-pf-2017-perguntas-e-respostas-versao-1-1-03032017.pdf)

[LEI Nº 13.043, DE 13 DE NOVEMBRO DE 2014](http://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/lei/L13043.htm)

# Considerações

## Contas em múltiplas corretoras

Todos os cálculos estão sendo feitos sobre a carteira global de ativos e não sobre carteiras locais (por corretora). Por exemplo, o preço médio de aquisição de uma ação representa o preço médio entre todas as ações compradas em sua carteira, mesmo que você tenha comprado a mesma ação em diferentes contas de corretoras.

## Isenção de IR

Suportamos regra de isenção no mercado de ações em operações normais (não day trades) desde que o total de vendas no mês seja inferior a R$ 20.000,00.

Suportamos regra de isenção para operações com ações de pequenas e médias empresas, pela LEI Nº 13.043, DE 13 DE NOVEMBRO DE 2014.

Mais detalhes abaixo:

![Todas as operações em bolsas estão sujeitas ao IR?](http://i.imgur.com/0U9wMih.png)

## Data de operação vs. Data de liquidação

Para evitar dúvidas sobre esse assunto, vamos ignorar a data de liquidação para fins de cálculo de IR.

Desta forma, **qualquer operação executada no pregão de um determinado mês que gere recolhimento de IR terá seu valor recolhido no DARF do mês posterior.**

A vantagem de considerar a data de liquidação seria, em alguns casos, poder postergar o pagamento do IR da operação referida para 2 meses após a data de operação. Estamos confortáveis em perder essa possibilidade e sempre recolher os impostos no mês seguinte após a data de operação.

Mais detalhes abaixo:

![Decreto nº 3.000, de 26 de março de 1999 – Regulamento do Imposto sobre a Renda – RIR/1999,
arts. 117, § 4º, 140, 760 e 770; Lei nº 11.033, de 21 de dezembro de 2004, art. 3º, inciso I](http://i.imgur.com/kVo4Q1m.png)

## Imposto com IPOs, ações recebidas como bonificação ou subscrições

Para cadastrar uma ação adquirida sem custos, basta cadastrar uma compra dessa ação com preço R$ 0,00 e sem custos de corretagem.

Para cadastrar uma ação adquirida via IPO, basta cadastrar uma compra dessa ação com o preço de negociação estabelecido e sem custos de corretagem. Por enquanto, o sistema vai calcular taxas e emolumentos da B3 nessa operação e descontá-los do preço médio de aquisição. É um erro que pode gerar pequenas reduções nos valores de DARFs e estamos cientes que ele existe.

## Operações isentas de IR devem ser consideradas para calcular prejuízo acumulado?

Ainda não encontramos uma resposta clara para esta pergunta. Para deixar a questão clara, vamos exemplificar:

_Em março de 2017, João teve um prejuízo com operações normais de __R$ 5.000,00__. Em abril de 2017, João negociou apenas ações e teve um lucro de __R$ 2.000,00__. Se João tivesse vendido mais de R$ 20.000,00 em ações no mês de abril, o prejuízo acumulado para o mês de maio de 2017 seria __R$ 3.000,00__. Porém, João vendeu menos de R$ 20.000,00 em ações e por isso ficou isento de imposto de renda. Qual deve ser o prejuízo acumulado a ser considerado em maio?_

Uma interpretação é que João estava isento de imposto de renda em abril, e por isso não haveria motivo para compensar o prejuízo acumulado. Desta forma, para maio o prejuízo acumulado com operações normais permanece __R$ 5.000,00__.

A outra interpretação é que o cálculo dos lucros e prejuízos acumulados de João com operações normais até o mês de abril deve levar em consideração todas as suas operações, incluindo as isentas de imposto de renda. Desta forma, para maio o prejuízo acumulado com operações normais seria __R$ 3.000,00__.

Optamos por considerar que o prejuízo acumulado para maio será __R$ 5.000,00__, uma vez que parece ser desta forma que o sistema de declaração de imposto de renda da Receita Federal funciona, e também é desta forma que a maioria das calculadoras de impostos funcionam.

Aproveitando a discussão, supondo que o prejuízo acumulado de João em abril fosse __R$ 0,00__ e as operações isentas de IR representaram prejuízo de __R$ 1.000,00__, o prejuízo acumulado para maio seria de __R$ 1.000,00__. Ou seja, apesar das operações menores de 20 mil reais no período serem isentas, como elas tiveram prejuízo, esse prejuízo é acumulado para ser descontado em operações futuras.
