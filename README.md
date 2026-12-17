<div align="center">

<img src="assets/banner.svg" alt="Iury Ravanello" width="100%">

</div>

<br>

Oi, aqui é Iury. Faço sistemas web do banco de dados à tela do celular, em projetos pessoais e em sistemas corporativos. No trabalho, automatizo processos que dependiam de alguém fazer à mão e deixo sistemas internos mais rápidos.

## Automação e performance no trabalho

Trabalho num portal interno de gestão de obras de uma grande empresa do setor elétrico, com mais de dez aplicações e mais de 330 merge requests integrados desde outubro de 2026.

**Planilhas que chegam sozinhas ao banco.** Antes, alguém rodava um script no próprio computador. Agora, quando a planilha muda, ela chega ao banco sem ninguém tocar em nada, validada e comparada com o que já estava lá.

```mermaid
flowchart LR
  A[SharePoint] --> B[Power Automate] --> C[Google Drive] --> D[Apps Script] --> E[Cloud Storage] --> F[Cloud Run Job] --> G[(PostgreSQL)]
  classDef red fill:#e11d48,stroke:#ff5a6e,color:#fff
  classDef purple fill:#7c3aed,stroke:#a855f7,color:#fff
  classDef blue fill:#2563eb,stroke:#5b9bff,color:#fff
  class A,B red
  class C,D,E purple
  class F,G blue
```

**Medir primeiro, otimizar depois.** Antes de mudar qualquer coisa, analisei 48 mil requisições nos logs para achar as telas mais lentas e as mais usadas. Depois ataquei duas frentes:

- **o navegador baixar menos:** compressão e cache no nginx e carregamento sob demanda, para cada tela baixar só o código de que precisa;
- **o banco responder mais rápido:** índices parciais no PostgreSQL, paginação em duas etapas, cache recalculado em segundo plano e uma chamada em lote no lugar de uma chamada por cartão.

| O que foi medido | Antes | Depois | Ganho | Onde foi medido |
|---|---:|---:|---:|---|
| Dados baixados ao abrir o kanban principal | 2,5&nbsp;MB | 232&nbsp;KB | 11x&nbsp;menos | build do front-end |
| Dados baixados na tela de login | 2,7&nbsp;MB | 116&nbsp;KB | 23x&nbsp;menos | build do front-end |
| Tempo para abrir o quadro mais lento, num acesso típico (mediana) | 1,89&nbsp;s | 0,61&nbsp;s | 3x&nbsp;mais&nbsp;rápido | ambiente de desenvolvimento |
| O mesmo quadro, nos 5% de acessos mais demorados (p95) | 8,8&nbsp;s | 2,5&nbsp;s | 3,5x&nbsp;mais&nbsp;rápido | ambiente de desenvolvimento |
| Gráficos filtrados por região | 6,8&nbsp;s | 0,75&nbsp;s | 9x&nbsp;mais&nbsp;rápido | teste local |
| Opções de filtro calculadas sobre 170 mil registros | 17&nbsp;s | 0,3&nbsp;s | 57x&nbsp;mais&nbsp;rápido | teste local, base sintética |

<details>
<summary>Mais detalhes</summary>

<br>

Na primeira carga real, a planilha salva às 7h41 estava no banco logo depois das 8h. Hoje o job roda a cada 10 minutos. Arquivo incompleto é recusado, mudança fora do normal fica retida para revisão e planilha sem novidade não altera nada. O mesmo caminho já atende uma segunda planilha.

Também fiz:

- um cliente em Python para a API do Apigee, com OAuth2, feito para substituir a carga por CSV (conferido com dados reais, carga definitiva em implantação);
- cargas diárias em Cloud Run Jobs, descritas em Terraform, publicadas pelo GitLab CI e com o banco versionado no Liquibase;
- um kanban de obras com regras de movimentação e acesso pela hierarquia das equipes;
- a migração de um painel de indicadores em HTML único para React e FastAPI.

Uso agentes de IA (Claude Code) para investigar, programar e testar. Tudo passa por testes e revisão, e nada é integrado sem a minha aprovação.

</details>

## Projetos pessoais

<a href="https://github.com/ravanello1/dell-app"><img src="assets/dell-app.svg" alt="Dell App" width="100%"></a>

Gestão do Dell Beauty Studio, em Curitiba: agenda sem conflito de horários, fichas de clientes com regras da LGPD e estoque calculado pelo histórico de movimentos. Instala como app no celular. [Ver repositório](https://github.com/ravanello1/dell-app)

<img src="assets/dell-ai.svg" alt="Dell AI" width="100%">

Painel do semestre de uma estudante de publicidade, com a IArinha: uma assistente que aprende o estilo dela, pesquisa na web e cadastra coisas por conversa, sempre pedindo confirmação. Roda numa VPS própria, com modelo local de reserva. (repositório privado)

<a href="https://github.com/ravanello1/financas-da-casa-publico"><img src="assets/financas.svg" alt="Finanças da Casa" width="100%"></a>

As finanças da família, com o mês indo de um salário ao outro, cartões e parcelas, importação Open Finance e todos os valores em centavos inteiros. [Ver repositório](https://github.com/ravanello1/financas-da-casa-publico)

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
<img src="https://img.shields.io/badge/Leaflet-0b0614?style=for-the-badge&logo=leaflet&logoColor=ff5a6e" alt="Leaflet">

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
<img src="https://img.shields.io/badge/Python-06102b?style=for-the-badge&logo=python&logoColor=5b9bff" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-06102b?style=for-the-badge&logo=fastapi&logoColor=5b9bff" alt="FastAPI">
<img src="https://img.shields.io/badge/SQLAlchemy-06102b?style=for-the-badge&logo=sqlalchemy&logoColor=5b9bff" alt="SQLAlchemy">
<img src="https://img.shields.io/badge/pandas-06102b?style=for-the-badge&logo=pandas&logoColor=5b9bff" alt="pandas">
<img src="https://img.shields.io/badge/Keycloak-06102b?style=for-the-badge&logo=keycloak&logoColor=5b9bff" alt="Keycloak">
<img src="https://img.shields.io/badge/Nginx-06102b?style=for-the-badge&logo=nginx&logoColor=5b9bff" alt="Nginx">

**Nuvem e automação**<br>
<img src="https://img.shields.io/badge/Google_Cloud-1a0b2e?style=for-the-badge&logo=googlecloud&logoColor=c4a1ff" alt="Google Cloud">
<img src="https://img.shields.io/badge/Cloud_Run-1a0b2e?style=for-the-badge&logo=googlecloud&logoColor=c4a1ff" alt="Cloud Run">
<img src="https://img.shields.io/badge/Terraform-1a0b2e?style=for-the-badge&logo=terraform&logoColor=c4a1ff" alt="Terraform">
<img src="https://img.shields.io/badge/GitLab_CI-1a0b2e?style=for-the-badge&logo=gitlab&logoColor=c4a1ff" alt="GitLab CI">
<img src="https://img.shields.io/badge/Liquibase-1a0b2e?style=for-the-badge&logo=liquibase&logoColor=c4a1ff" alt="Liquibase">
<img src="https://img.shields.io/badge/Apigee-1a0b2e?style=for-the-badge" alt="Apigee">
<img src="https://img.shields.io/badge/Power_Automate-1a0b2e?style=for-the-badge" alt="Power Automate">
<img src="https://img.shields.io/badge/Apps_Script-1a0b2e?style=for-the-badge&logo=googleappsscript&logoColor=c4a1ff" alt="Google Apps Script">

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
