<div align="center">

<img src="assets/banner.svg" alt="Iury Ravanello" width="100%">

</div>

<br>

Oi, aqui é Iury. Faço sistemas web do começo ao fim: modelo o banco, escrevo a API, desenho as telas e coloco no ar. A maior parte do que construí até agora nasceu de um problema concreto de alguém próximo, como a agenda de um studio de beleza, a rotina de faculdade de uma estudante de publicidade e as contas aqui de casa.

Costumo trabalhar com Next.js e TypeScript, pensando primeiro no celular, porque é nele que essas pessoas usam o que eu faço. Quando faz sentido, coloco IA no meio, mas com limites bem definidos no código.

## Projetos

<a href="https://github.com/ravanello1/dell-app"><img src="assets/dell-app.svg" alt="Dell App" width="100%"></a>

Sistema de gestão do Dell Beauty Studio, em Curitiba. Reúne agenda, fichas de clientes e estoque, e funciona como PWA: instala no celular e no computador direto pelo navegador.

A agenda foi feita do zero, sem biblioteca de calendário, porque as opções prontas são pensadas para mouse e o app é usado no celular, entre um atendimento e outro. O sistema impede dois atendimentos no mesmo horário e diz com qual cliente o horário conflita. O estoque é calculado a partir do histórico de entradas e saídas, então o saldo sempre pode ser refeito. Como guarda dados pessoais e anotações de saúde, segue a LGPD: cada papel (proprietária, profissional, recepção) vê só o que precisa, e dá para exportar ou apagar os dados de uma cliente.

Por dentro é um monolito dividido em módulos, com testes em Vitest e Playwright, hospedado na Vercel com banco no Turso. [Ver repositório](https://github.com/ravanello1/dell-app)

<br>

<img src="assets/dell-ai.svg" alt="Dell AI" width="100%">

Um painel pessoal para uma estudante de Publicidade e Propaganda. Uma parte mostra o semestre (disciplinas, notas, faltas e entregas, importadas do portal da faculdade). A outra é um espaço de criação com a IArinha, uma assistente que aprende o jeito dela de escrever.

O aprendizado vem de um perfil de estilo que ela mesma aprova e de uma memória dos textos que já finalizou, buscada por similaridade. A IArinha também pesquisa na web e cadastra coisas no sistema a partir da conversa ("marca a resenha como entregue"), sempre mostrando um cartão para confirmar antes de gravar. Ela não consegue apagar nada nem mexer nos dados oficiais da faculdade, e isso é garantido pelo código, não pelo modelo.

A conversa usa o Qwen na nuvem e, se a conexão cair, passa para um modelo local no Ollama. Tudo roda numa VPS com Docker, acessível só pela rede privada do Tailscale. (repositório privado)

<br>

<img src="assets/financas.svg" alt="Finanças da Casa" width="100%">

O controle financeiro da família. O mês vai de um salário ao outro em vez de seguir o calendário, e cada mês pode ser fechado para não ser mais alterado.

Os cartões de crédito têm fechamento, vencimento e limite, e as compras podem ser parceladas em até 120 vezes, mantendo separados a compra, a fatura paga e o dinheiro que de fato saiu da conta. Extratos do banco entram por Open Finance, com prévia e sem duplicar lançamentos. Todos os valores são calculados em centavos inteiros e toda alteração fica registrada.

Feito com Next.js 16, PostgreSQL, Prisma e login Google por convite, com testes de integração e de navegador. (repositório privado)

## Outros trabalhos

| Projeto | Sobre |
|---|---|
| [Dell Beauty Studio](https://github.com/ravanello1/dellbeauty) | Site do studio, com os procedimentos e o contato. |
| [IARA Media Kit](https://github.com/ravanello1/IARA-media-kit) | Media kit de uma comunicadora e desenvolvedora de marcas. |
| [Template Odonto](https://github.com/ravanello1/template-odonto) | Modelo de site para clínicas odontológicas. |
| [Controle de Jornada](https://github.com/ravanello1/jornada-amancio) | Calcula a hora de saída a partir da entrada e do intervalo. |
| [Screenmatch](https://github.com/ravanello1/spring-screenmatch-w-web) | Estudo de Java e Spring Boot consumindo a API do OMDb. |
| [Alura IaC](https://github.com/ravanello1/alura-IaC), [Bikcraft](https://github.com/ravanello1/bikcraft), [Portfólio Origamid](https://github.com/ravanello1/portfolio-origamid) | Estudos de infraestrutura como código e front-end. |

## Stack

<div align="center">

**Front-end**<br>
<img src="https://img.shields.io/badge/Next.js-0b0614?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/React-0b0614?style=for-the-badge&logo=react&logoColor=ff5a6e" alt="React">
<img src="https://img.shields.io/badge/TypeScript-0b0614?style=for-the-badge&logo=typescript&logoColor=ff5a6e" alt="TypeScript">
<img src="https://img.shields.io/badge/Tailwind_CSS-0b0614?style=for-the-badge&logo=tailwindcss&logoColor=ff5a6e" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/PWA-0b0614?style=for-the-badge&logo=pwa&logoColor=ff5a6e" alt="PWA">

**IA**<br>
<img src="https://img.shields.io/badge/Ollama-1a0b2e?style=for-the-badge&logo=ollama&logoColor=c4a1ff" alt="Ollama">
<img src="https://img.shields.io/badge/Qwen-1a0b2e?style=for-the-badge&logo=alibabacloud&logoColor=c4a1ff" alt="Qwen">
<img src="https://img.shields.io/badge/Embeddings-1a0b2e?style=for-the-badge" alt="Embeddings">

**Back-end, dados e infraestrutura**<br>
<img src="https://img.shields.io/badge/Node.js-06102b?style=for-the-badge&logo=nodedotjs&logoColor=5b9bff" alt="Node.js">
<img src="https://img.shields.io/badge/PostgreSQL-06102b?style=for-the-badge&logo=postgresql&logoColor=5b9bff" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Prisma-06102b?style=for-the-badge&logo=prisma&logoColor=5b9bff" alt="Prisma">
<img src="https://img.shields.io/badge/Drizzle-06102b?style=for-the-badge&logo=drizzle&logoColor=5b9bff" alt="Drizzle">
<img src="https://img.shields.io/badge/SQLite-06102b?style=for-the-badge&logo=sqlite&logoColor=5b9bff" alt="SQLite">
<img src="https://img.shields.io/badge/Docker-06102b?style=for-the-badge&logo=docker&logoColor=5b9bff" alt="Docker">
<img src="https://img.shields.io/badge/Vercel-06102b?style=for-the-badge&logo=vercel&logoColor=5b9bff" alt="Vercel">
<img src="https://img.shields.io/badge/Tailscale-06102b?style=for-the-badge&logo=tailscale&logoColor=5b9bff" alt="Tailscale">

**Qualidade**<br>
<img src="https://img.shields.io/badge/Vitest-1a0b2e?style=for-the-badge&logo=vitest&logoColor=c4a1ff" alt="Vitest">
<img src="https://img.shields.io/badge/Playwright-1a0b2e?style=for-the-badge&logo=playwright&logoColor=c4a1ff" alt="Playwright">
<img src="https://img.shields.io/badge/Zod-1a0b2e?style=for-the-badge&logo=zod&logoColor=c4a1ff" alt="Zod">

</div>

---

<br>

<div align="center">
  <img src="assets/footer.svg" alt="" width="100%">
</div>
