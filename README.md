# Orbia

**Quanto vai sobrar até o próximo pagamento?** Criei o Orbia para responder a essa pergunta sem precisar somar mentalmente aluguel, faturas e parcelas toda vez que abro o aplicativo do banco.

![Projeção de saldo de dois mil para mil reais após aluguel e fatura](fluxo.svg)

*Exemplo fictício de projeção diária. Os diagramas ilustram as regras do sistema.*

## Quando uma compra afeta o saldo?

Uma compra de R$ 300 feita em dezembro pode vencer só em janeiro. O Orbia mostra a compra no detalhamento do cartão e desconta o valor na projeção pelo vencimento da fatura. Assim, a mesma compra não reduz o saldo duas vezes.

No exemplo acima, o aluguel já está previsto para o dia 8. Marcá-lo como pago atualiza a lista de pendências e mantém a projeção em R$ 1.300 naquele dia.

## Contas compartilhadas

![Compra de 180 reais dividida em duas partes de 90 reais](detalhe.svg)

Quem paga a compra inteira pode dividir a despesa igualmente ou definir valores individuais. O sistema acompanha o acerto entre as pessoas. Quem recebe confirma o repasse, sem criar outro lançamento sobre o valor já previsto.

## Por dentro do projeto

| Camada | Escolha técnica |
| --- | --- |
| Interface | React, TypeScript e Vite para navegar entre extrato, cartões e planejamento |
| Servidor | Node.js e Express com validação de entradas em Zod |
| Persistência | SQLite local para manter contas e lançamentos no computador |
| Integração | API e MCP para consultar dados e revisar uma prévia antes de aprovar lançamentos |
| Testes | Vitest para conferir regras de negócio |

O projeto tem uso pessoal. Este repositório documenta o funcionamento e preserva o código-fonte e a base financeira em ambiente privado.

---

[Nicholas Leal](https://github.com/nicholasgdml) · [Speak Yourself](https://github.com/nicholasgdml/speak-yourself) · [Dev Studio](https://github.com/nicholasgdml/dev-studio)
