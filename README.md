<div align="center">
  <h1>Tharcio Santos</h1>
  <p><strong>Desenvolvedor Full Stack Júnior</strong></p>
  <p><code>TypeScript</code> · <code>React</code> · <code>Next.js</code> · <code>Node.js</code> · <code>PostgreSQL</code></p>

  <p>
    <strong>Vim da manutenção e do suporte de TI. Hoje construo os sistemas que organizam esse tipo de rotina.</strong><br/>
    Aplicações web com controle de acesso, banco relacional e testes automatizados.
  </p>

  <p>
    <a href="https://tharcio-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portf%C3%B3lio-B91C1C?style=flat-square&logo=vercel&logoColor=white" alt="Portfólio" /></a>
    <a href="https://www.linkedin.com/in/tharcio-santos-dev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xOSAzYTIgMiAwIDAgMSAyIDJ2MTRhMiAyIDAgMCAxLTIgMkg1YTIgMiAwIDAgMS0yLTJWNWEyIDIgMCAwIDEgMi0yaDE0bS0uNSAxNS41di01LjNhMy4yNiAzLjI2IDAgMCAwLTMuMjYtMy4yNmMtLjg1IDAtMS44NC41Mi0yLjI4IDEuM3YtMS4xMWgtMi43OXY4LjM3aDIuNzl2LTQuOTNjMC0uNzcuNjItMS40IDEuMzktMS40YTEuNCAxLjQgMCAwIDEgMS40IDEuNHY0LjkzaDIuNzVNNi44OCA4LjU2YTEuNjggMS42OCAwIDAgMCAxLjY4LTEuNjhjMC0uOTMtLjc1LTEuNjktMS42OC0xLjY5YTEuNjkgMS42OSAwIDAgMC0xLjY5IDEuNjljMCAuOTMuNzYgMS42OCAxLjY5IDEuNjhtMS4zOSA5Ljk0di04LjM3SDUuNXY4LjM3aDIuNzd6Ii8%2BPC9zdmc%2B" alt="LinkedIn" /></a>
    <a href="https://tharcio-portfolio.vercel.app/curriculo-tharcio-santos.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_PDF-57534E?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xNCAySDZhMiAyIDAgMCAwLTIgMnYxNmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJWOGwtNi02em00IDE4SDZWNGg3djVoNXYxMXpNOCAxMmg4djEuNUg4VjEyem0wIDNoOHYxLjVIOFYxNXptMCAzaDV2MS41SDhWMTh6Ii8%2BPC9zdmc%2B" alt="Currículo em PDF" /></a>
    <a href="mailto:tharciosantos09@gmail.com"><img src="https://img.shields.io/badge/E--mail-57534E?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>
  </p>

  <p><sub>Busco estágio ou vaga júnior · Presencial/híbrido em BH e região metropolitana, ou remoto</sub></p>
</div>

## Projetos em destaque

### [HelpFlow](https://github.com/tharciosantos/helpflow) · Service desk multiempresa

Várias empresas no mesmo sistema, sem que o chamado de uma apareça para outra.

<p align="center"><a href="https://helpflow.vercel.app"><img width="640" src="https://raw.githubusercontent.com/tharciosantos/helpflow/main/docs/screenshots/04-dashboard-empresa-ti.png" alt="Dashboard do HelpFlow na visão Empresa / TI" /></a></p>

Entre como **Funcionário** para ver seus chamados. Depois, compare com a fila de **Empresa / TI**. O servidor verifica a organização e o perfil de acesso a cada chamado, com *rate limiting* via Upstash Redis.

331 testes unitários e 55 cenários E2E cobrem os fluxos do sistema.

`Next.js` · `JavaScript` · `Prisma` · `PostgreSQL` · `NextAuth.js` · `Zod` · `Upstash Redis`

**[Testar a demo](https://helpflow.vercel.app)** · [Estudo de caso](https://tharcio-portfolio.vercel.app/projetos/helpflow) · [Código](https://github.com/tharciosantos/helpflow)

---

### [ManutFlow](https://github.com/tharciosantos/manutflow) · Gestão de manutenção industrial

Saber o que está parado, o que está atrasado e o que já foi feito, sem depender de planilha.

<p align="center"><a href="https://manutflow.vercel.app"><img width="640" src="https://raw.githubusercontent.com/tharciosantos/manutflow/main/public/previews/preview-dashboard.png" alt="Dashboard operacional do ManutFlow" /></a></p>

Entre como **Gestor** e compare os prazos das ordens de serviço com o histórico de cada equipamento. A API e as políticas de acesso do PostgreSQL (RLS) restringem os dados por conta.

306 testes automatizados com Vitest e Testing Library.

`Next.js` · `TypeScript` · `Supabase` · `PostgreSQL`

**[Testar a demo](https://manutflow.vercel.app)** · [Estudo de caso](https://tharcio-portfolio.vercel.app/projetos/manutflow) · [Código](https://github.com/tharciosantos/manutflow)

---

### [DevLinks](https://github.com/tharciosantos/devlinks-web) · Agregador de links full stack

Crie uma página pública com seus links, com interface e API REST em repositórios separados.

- Autenticação JWT, verificação de *ownership*, validação com Zod e upload de avatar via Cloudinary
- 15 testes de integração na API (Vitest + Supertest + MongoDB Memory Server) e E2E com Cypress no CI

`React` · `Vite` · `Node.js` · `Express` · `MongoDB`

**[Testar a demo](https://devlinks-web-api.vercel.app/)** *(login em 1 clique · cold start ~20–30s no primeiro acesso)* · [Repositório Web](https://github.com/tharciosantos/devlinks-web) · [Repositório API](https://github.com/tharciosantos/devlinks-api)

---

<details>
<summary><strong>Outros projetos publicados</strong></summary>

<br/>

- **[Portfólio Pessoal](https://tharcio-portfolio.vercel.app)**: estudos de caso interativos, internacionalização PT/EN e testes automatizados. `Next.js` · `TypeScript` · `Tailwind CSS` · `Vitest` · [Repositório](https://github.com/tharciosantos/meu-portfolio)
- **[Lista de Mercado PWA](https://lista-mercado-sage.vercel.app/)**: aplicação *offline-first* (Service Worker) com autocategorização de 220 itens e exportação formatada para WhatsApp. `React` · `Vite` · `PWA` · `Tailwind CSS` · [Repositório](https://github.com/tharciosantos/lista-mercado)
- **[Crypto Dashboard](https://crypto-dashboard-five-sandy.vercel.app/)**: painel financeiro com a API CoinGecko e *fallback* resiliente contra *rate limit*. `Next.js` · `React` · `Tailwind CSS` · [Repositório](https://github.com/tharciosantos/crypto-dashboard)

</details>

## Tecnologias

| Área | Ferramentas |
|---|---|
| **Front-end** | React, Next.js, TypeScript, JavaScript, Tailwind CSS, Vite, TanStack Query |
| **Back-end** | Node.js, Express, APIs REST, Prisma, NextAuth.js, JWT, Zod |
| **Dados** | PostgreSQL, Supabase, MongoDB, Upstash Redis |
| **Testes e entrega** | Vitest, Testing Library, Cypress, Supertest, Git, GitHub Actions, Vercel |
| **Processo** | Scrum/Kanban e IA na revisão de código, com validação por testes e CI |

## Formação e contato

- **Formação:**
  - Análise e Desenvolvimento de Sistemas · Anhanguera *(cursando, conclusão prevista para julho de 2027)*
  - Técnico em Mecânica · Fundação Educacional de Caeté *(concluído em 2023)*
- **Localização:** Caeté, região metropolitana de Belo Horizonte (MG)
- **Contato:** [tharciosantos09@gmail.com](mailto:tharciosantos09@gmail.com) · [LinkedIn](https://www.linkedin.com/in/tharcio-santos-dev/) · [Portfólio](https://tharcio-portfolio.vercel.app)
