![Lucas Gomes Labs — Automação de dados e processos](./assets/lgl-dados.svg)

# Lucas de Oliveira

**Automatizo tarefas repetitivas e libero seu tempo para crescer e lucrar mais.**

Você me envia uma planilha de vendas, um catálogo de produtos ou uma base de contatos. Eu devolvo os dados no formato combinado, com os totais conferidos e uma lista das linhas que precisam da sua decisão.

[**Ver portfólio**](https://euolucasgomes.github.io/lgl-automacoes-portfolio/)　·　[**Testar as 7 demonstrações**](https://euolucasgomes.github.io/lgl-automacoes-portfolio/#lab)　·　[**Avaliar meu lote pelo WhatsApp ↗**](https://wa.me/5561996786640?text=Ol%C3%A1%2C%20Lucas%21%20Quero%20avaliar%20um%20lote.%20Sistema%3A%20__%20%7C%20Volume%3A%20__%20%7C%20Prazo%3A%20__)　·　[LinkedIn](https://www.linkedin.com/in/lucas-gomes-de-oliveira-75b234107/)　·　[E-mail](mailto:lucasgomescomp@hotmail.com)

## O que posso preparar para sua equipe

| Você envia | Eu entrego |
| --- | --- |
| Catálogo do fornecedor para Bling ou TikTok Shop | Tabela com códigos, descrições e preços padronizados. Itens repetidos e atributos ausentes ficam sinalizados. |
| Contatos para RD Station Marketing ou CRM | CSV com a origem dos leads ou a organização de cada contato, conforme o destino. Telefones divergentes ficam separados para conferência. |
| Extrato, documentos e plano de contas para Domínio | Relação de pendências e, após a revisão do lote e do layout, TXT com débitos, créditos e históricos. |
| Vendas em Excel ou CSV | Base organizada e painel com vendas por canal, quantidade de pedidos e ticket médio. |

## Laboratório de Automações

Abra os exemplos para conferir como trato cada situação. Os dados são fictícios.

<details>
<summary><strong>Produtos · Por que só 4 de 6 linhas entraram no CSV?</strong></summary>

| Entrada | Conferência | Destino |
| --- | --- | --- |
| ` ac-01` · Caneca verde · 29,9 | Código e preço padronizados | `AC-01` · Caneca verde · R$ 29,90 |
| `Ac-01` · Caneca verde · 29,90 | Mesmo código após a limpeza | Revisar duplicidade |
| `LT-03` · Luminária · sem preço | Falta confirmar o valor com o fornecedor | Revisar preço |

As outras três linhas passaram na conferência. O relatório explica o motivo de cada exclusão.

</details>

<details>
<summary><strong>CRM · Mesmo e-mail, dois telefones. Qual fica?</strong></summary>

A primeira ficha traz `ANA@EXAMPLE.TEST` e telefone final 0011. A segunda traz `ana@example.test` e final 0033. Depois de padronizar o e-mail, preservo a primeira ficha e sinalizo a divergência. A equipe escolhe o telefone correto antes de substituir o cadastro.

</details>

<details>
<summary><strong>Domínio · Como uma despesa pode aparecer duas vezes?</strong></summary>

Uma transferência de R$ 200 em abril quitou uma duplicata já registrada em março. Depois de conferir o documento, o lançamento baixa a obrigação com o fornecedor e registra a saída do banco. A despesa continua em março.

Neste exemplo, o TXT completo só é liberado depois de conferir a duplicata e vincular a nota de outra compra. São seis movimentos, com R$ 1.797,40 em débitos e o mesmo total em créditos.

</details>

<details>
<summary><strong>Vendas · Quanto veio de cada canal?</strong></summary>

Oito pedidos somam **R$ 1.890,00**. A loja responde por R$ 930,00 e o site por R$ 960,00. O ticket médio geral é R$ 236,25.

Se as vendas do site crescerem 10%, o canal chegaria a R$ 1.056,00. Essa simulação fica separada dos valores calculados sobre os pedidos.

</details>

A compatibilidade de cada importação depende do modelo vigente e de um teste no sistema de destino.

## Sobre mim

Trabalho com contabilidade, análise de dados e tecnologia em Brasília. A experiência com conciliações e fechamentos orienta meu trabalho de automação. Quero que sua equipe consiga rastrear cada valor até a origem e entender o que ficou pendente.

**Ferramentas que utilizo** · Python, JavaScript, SQL, Excel e APIs REST.

## Quer avaliar uma rotina?

[**Fale comigo pelo WhatsApp**](https://wa.me/5561996786640?text=Ol%C3%A1%2C%20Lucas%21%20Quero%20avaliar%20uma%20amostra%20fict%C3%ADcia.) e informe o sistema, o volume e o prazo. Avalio gratuitamente até 10 linhas fictícias de uma aba e aponto até três problemas. Não envie dados pessoais, documentos reais ou senhas nessa etapa.
