# ORD - Finanças

Painel financeiro pessoal: veja quanto entrou, quanto saiu, o que vence e quanto dá para guardar — no celular e no computador.

### 🔗 [Conheça o projeto](https://painel-financeiro-olive.vercel.app/conheca) · [Ver exemplos](https://painel-financeiro-olive.vercel.app/exemplos)

> Este repositório é a **vitrine** do projeto. O código-fonte é privado.
> O nome "ORD - Finanças" é provisório.

## O que o app faz

- **Resumo** por semana, mês ou ano: "Saldo hoje" e "Sobrou no mês" logo no topo, quadros com ícone (contas pagas, falta pagar, reserva, dívidas), gráfico do saldo, mapa de calor dos gastos e comparação com o período anterior.
- **Diário**: calendário do mês e o que entrou e saiu em cada dia, por período do dia.
- **Contas e vencimentos**: o que foi pago, o que falta e o que está atrasado. Contas fixas podem se repetir todo mês sozinhas. Ao tocar em **"Paguei"**, a conta passa a contar no dia e na hora em que você pagou.
- **Cartões e parcelas**: faturas em aberto e o gráfico **"Faturas por mês"**, com os cartões empilhados na cor de cada banco.
- **Importar extrato do banco** (arquivo OFX ou CSV): dá para enviar extratos de **vários bancos de uma vez**. O app reconhece o banco de cada arquivo, mostra uma prévia antes de lançar, não repete o que já está no app e deixa de fora as transferências entre as suas próprias contas.
- **Categorias**: para onde o dinheiro está indo, com **limite de gasto por categoria**.
- **Reserva de emergência** com meta, e **projeção dos próximos 6 meses**.
- **Assistente**: um chat para lançar e perguntar escrevendo do seu jeito ("gastei 30 no mercado", "qnto gastei hj"). Entende abreviações e erros de digitação, continua a conversa ("e outubro?"), compara com o mês passado, mostra a fatura de um cartão pelo nome e sugere a próxima pergunta. Tudo é calculado dentro do app, sem enviar seus dados para serviços de IA de fora.
- **Tutorial "Como funciona o app"**: um passo a passo rápido de 8 telas.
- **Seu nome e foto** no topo ("Bom dia, ...").
- **Extrato do mês em PDF** e notificações (resumo do mês, gastos fora do padrão, lembretes).
- **Privacidade (LGPD)**: baixar os seus dados, pedir a exclusão da conta, páginas de Privacidade e Termos e aviso de cookies.
- Funciona como aplicativo no celular (PWA), com o mesmo layout do computador, e tem modo claro (com mais contraste) e escuro.

## Exemplos

Recortes de telas do app, com **dados fictícios**.

**Resumo do mês**

![Resumo do mês](imagens/exemplo-resumo.png)

**Contas e vencimentos**

![Contas e vencimentos](imagens/exemplo-contas.png)

**Gastos por categoria**

![Gráfico de categorias](imagens/exemplo-categorias-grafico.png)

![Lista de categorias](imagens/exemplo-categorias-lista.png)

## Tecnologias

Next.js · React · TypeScript · PostgreSQL · Google Sheets API · PWA · Vercel

## Acesso

O app está em pré-lançamento. Conta nova só entra com uma chave de acesso, e o login é feito com a conta Google.
