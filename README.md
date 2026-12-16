<div align="center">

<img src="assets/banner.svg" alt="Iury Ravanello — ondas vermelhas e azuis se encontram e formam um infinito roxo" width="100%">

<br>

**Prazer, Iury Ravanello.**
Eu crio sistemas web que resolvem problemas de gente de verdade — um studio de beleza,
uma estudante de publicidade, as contas de uma casa — do banco de dados até o app
instalado na tela do celular.

</div>

---

## ✦ Sobre mim

- 🛠️ **Full-stack com foco em produto.** Gosto de entender a rotina de quem vai usar antes de escrever a primeira linha.
- 📱 **Mobile primeiro.** A maior parte do que eu faço é usada no celular, no meio do dia a dia — então precisa ser rápido, claro e funcionar até sem sinal.
- 🤖 **IA aplicada com limites claros.** Modelos que ajudam, sugerem e operam o sistema por conversa, mas nunca apagam nada sem confirmação.
- 🧪 **Regra de negócio tem teste.** Dinheiro em centavos inteiros, fuso horário tratado de propósito, dados pessoais tratados conforme a LGPD.

---

## ✦ Projetos em destaque

<a href="https://github.com/ravanello1/dell-app"><img src="assets/dell-app.svg" alt="Dell App — gestão de studio de beleza" width="100%"></a>

O sistema de gestão do **Dell Beauty Studio**, em Curitiba. Junta agenda, ficha de clientes e controle de estoque num só lugar e instala como aplicativo no celular e no computador, sem loja de apps.

- 📅 **Agenda feita à mão**, pensada para o toque: sem sobreposição de horários e com aviso de *com quem* o horário bate.
- 📦 **Estoque com razão contábil**: cada entrada e saída vira movimento, e o saldo sempre pode ser reconstruído.
- 🔐 **Papéis e LGPD**: proprietária, profissional e recepção enxergam coisas diferentes; notas de saúde ficam restritas, com exportação e exclusão de dados da cliente.
- 📶 **PWA com service worker próprio**: a agenda do dia continua legível sem internet e nunca fica presa numa versão antiga.
- 🧱 Monolito modular (`modules/` em fatias verticais), testes com Vitest e Playwright, deploy na Vercel com banco no Turso.

<p align="right"><a href="https://github.com/ravanello1/dell-app"><b>Ver repositório →</b></a></p>

<img src="assets/dell-ai.svg" alt="Dell AI — centro de operações com IA" width="100%">

Um **centro de operações pessoal** para uma estudante de Publicidade e Propaganda: de um lado, o painel do semestre (disciplinas, notas, faltas e entregas importadas do portal da faculdade); do outro, um estúdio de criação com a **IArinha**, uma assistente que escreve no estilo dela.

- 🧠 **Aprende o jeito de escrever** com perfil de estilo aprovado pela usuária e memória vetorial dos textos finalizados (embeddings locais).
- 🌐 **Pesquisa na web** sozinha quando precisa e cita a fonte.
- 💬 **Opera o sistema por conversa** ("cadastra a prova dia 15", "marca a resenha como entregue"), sempre por um cartão editável de confirmação. Ela nunca apaga nada e nunca altera os dados oficiais da faculdade.
- ☁️ **Nuvem com reserva local**: usa o Qwen na nuvem e cai automaticamente para um modelo local (Ollama/gemma3) se a rede falhar.
- 🛡️ Roda numa VPS própria com Docker, e o único acesso é pela tailnet do Tailscale, sem tela de senha nem porta aberta para o mundo.

<p align="right"><sub>🔒 repositório privado</sub></p>

<img src="assets/financas.svg" alt="Finanças da Casa — finanças domésticas" width="100%">

Uma aplicação de **finanças domésticas** para a família, com login Google e acesso por convite. A ideia é ver o mês do jeito que ele realmente acontece: do salário até o próximo salário.

- 🗓️ **Mês financeiro ajustável ao dia do pagamento**, com fechamento e reabertura, e mês fechado não aceita alterações.
- 💳 **Cartões de crédito de verdade**: fechamento, vencimento, limite usado e compras parceladas em até 120 vezes, separando compra, fatura paga e fluxo de caixa.
- 🏦 **Importação Open Finance** com prévia e sem lançamentos duplicados.
- 🧾 **Auditoria e exclusão lógica** de tudo; valores sempre calculados em centavos inteiros.
- 🎨 **Dois visuais sobre os mesmos dados**, trocados em Ajustes sem recarregar a página; gráficos interativos, calendário e linha do tempo.
- ⚙️ Next.js 16, React 19, PostgreSQL com Prisma, Auth.js e testes de integração e navegador.

<p align="right"><sub>🔒 repositório privado</sub></p>

---

## ✦ Outros trabalhos

| Projeto | O que é |
|---|---|
| [**Dell Beauty Studio**](https://github.com/ravanello1/dellbeauty) | Site do studio: procedimentos (cílios, brow lamination, lash lifting) e contato. |
| [**IARA — Media Kit**](https://github.com/ravanello1/IARA-media-kit) | Media kit de uma comunicadora estratégica e desenvolvedora de marcas. |
| [**Template Odonto**](https://github.com/ravanello1/template-odonto) | Modelo de site para clínicas odontológicas. |
| [**Controle de Jornada**](https://github.com/ravanello1/jornada-amancio) | Calculadora de horários: a partir da entrada e do intervalo, diz a hora de saída do expediente. |
| [**Screenmatch**](https://github.com/ravanello1/spring-screenmatch-w-web) | Estudo de Java com Spring Boot que consome a API do OMDb para buscar séries. |
| [**Alura IaC**](https://github.com/ravanello1/alura-IaC) · [**Bikcraft**](https://github.com/ravanello1/bikcraft) · [**Portfólio Origamid**](https://github.com/ravanello1/portfolio-origamid) | Estudos de infraestrutura como código, HTML/CSS e front-end. |

---

## ✦ Com o que eu trabalho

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
<img src="https://img.shields.io/badge/Embeddings_%26_RAG-1a0b2e?style=for-the-badge" alt="Embeddings e RAG">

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

## ✦ Como eu gosto de construir

> **Simples por fora, cuidadoso por dentro.**

1. **Entender a rotina primeiro.** O calendário do Dell App é feito à mão porque as bibliotecas prontas foram pensadas para mouse, e o app é usado no celular, no meio de um atendimento.
2. **A fonte da verdade é explícita.** Estoque vem do histórico de movimentos; finanças, de lançamentos auditados; notas da faculdade, do portal oficial.
3. **A IA propõe, a pessoa decide.** Toda ação feita por conversa passa por confirmação, e as regras de segurança estão no código, não na boa vontade do modelo.
4. **Documentar para quem vem depois**, sejam pessoas ou agentes de IA trabalhando junto no mesmo projeto.

<br>

<div align="center">
  <img src="assets/footer.svg" alt="Obrigado pela visita" width="100%">
</div>
