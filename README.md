<div align="center">
  <h1>Tharcio Santos</h1>
  <p><strong>Desenvolvedor Full Stack Júnior · Estágio em Desenvolvimento</strong></p>
  <p>TypeScript · React · Next.js · Node.js · PostgreSQL</p>

  <p>
    Construo aplicações web de ponta a ponta — interface, API REST, modelagem relacional, controle de acesso e testes automatizados no CI.<br/>
    Venho do suporte de TI e da manutenção de equipamentos: diagnostico causas raiz no dia a dia e transformo rotinas operacionais reais em software confiável.
  </p>

  <p>
    <a href="https://tharcio-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portf%C3%B3lio-B91C1C?style=flat-square&logo=vercel&logoColor=white" alt="Portfólio" /></a>
    <a href="https://www.linkedin.com/in/tharcio-santos-dev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://tharcio-portfolio.vercel.app/curriculo-tharcio-santos.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_PDF-57534E?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Currículo em PDF" /></a>
    <a href="mailto:tharciosantos09@gmail.com"><img src="https://img.shields.io/badge/E--mail-57534E?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>
  </p>

  <p><sub>Disponível para estágio ou posição júnior · Belo Horizonte e região (presencial, híbrido ou remoto)</sub></p>
</div>

---

## Projetos em destaque

### [ManutFlow](https://github.com/tharciosantos/manutflow) · Gestão de manutenção e ordens de serviço
Substitui planilhas por visibilidade operacional em tempo real: o que está parado, em andamento ou atrasado — com dashboard, SLAs e histórico auditável.

- **Segurança em três camadas:** proxy SSR, validação na API e PostgreSQL RLS com triggers contra IDOR
- **Consistência e arquivos privados:** atualização transacional via RPC (`SELECT ... FOR UPDATE`) e anexos em bucket privado servidos por proxy autenticado
- **Qualidade e CI:** 207 testes automatizados em 19 suítes (Vitest + Testing Library) rodando no GitHub Actions

`Next.js` · `TypeScript` · `Tailwind CSS` · `Supabase` · `PostgreSQL` · `Vitest`

[Demo ao vivo *(login em 1 clique)*](https://manutflow.vercel.app) · [Estudo de caso](https://tharcio-portfolio.vercel.app/projetos/manutflow) · [Repositório](https://github.com/tharciosantos/manutflow)

---

### [HelpFlow](https://github.com/tharciosantos/helpflow) · Service desk multiempresa
Plataforma de chamados em arquitetura multi-tenant, com isolamento entre organizações e privacidade de chamados garantidos no servidor.

- **Controle de acesso e sessão:** convite por código, perfis Cliente e Agente (RBAC *fail-closed*), revogação de sessão por `tokenVersion` e rate limiting distribuído com fallback em memória
- **Cobertura de ponta a ponta:** contratos validados com Zod, **267 testes unitários em 22 suítes** (Vitest) e **33 cenários E2E em 7 specs** (Cypress), além de *updates* otimistas que devolvem `409` em conflito de edição
- **Evolução arquitetural:** domínio multi-tenant iniciado em JavaScript e levado adiante no ManutFlow com TypeScript *strict* e RLS no banco

`Next.js` · `JavaScript` · `Prisma` · `PostgreSQL` · `NextAuth.js` · `Zod` · `Vitest` · `Cypress`

[Demo ao vivo *(login em 1 clique)*](https://helpflow.vercel.app) · [Estudo de caso](https://tharcio-portfolio.vercel.app/projetos/helpflow) · [Repositório](https://github.com/tharciosantos/helpflow)

---

### [DevLinks](https://github.com/tharciosantos/devlinks-web) · Agregador de links full stack
Frontend SPA e API RESTful em repositórios separados, com perfil público compartilhável, autenticação JWT e upload de avatar em nuvem.

- **API (`devlinks-api`):** Node.js, Express e MongoDB com JWT, verificação de *ownership*, validação Zod e 15 testes de integração (Vitest + Supertest + MongoDB Memory Server)
- **Frontend (`devlinks-web`):** React e Vite com cache e atualização otimista via TanStack Query, upload via Cloudinary e E2E com Cypress no GitHub Actions

`React` · `Vite` · `TanStack Query` · `Node.js` · `Express` · `MongoDB` · `Cloudinary` · `Cypress`

[Demo ao vivo](https://devlinks-web-api.vercel.app/) · [Repositório Web](https://github.com/tharciosantos/devlinks-web) · [Repositório API](https://github.com/tharciosantos/devlinks-api)

<details>
<summary><strong>Outros projetos publicados</strong></summary>

<br/>

- **[Lista de Mercado PWA](https://lista-mercado-sage.vercel.app/)** — aplicação *offline-first* (Service Worker) com autocategorização de 220 itens e exportação formatada para WhatsApp. `React` · `Vite` · `PWA` · `Tailwind CSS` · [Repositório](https://github.com/tharciosantos/lista-mercado)
- **[Crypto Dashboard](https://crypto-dashboard-five-sandy.vercel.app/)** — painel financeiro com a API CoinGecko e *fallback* resiliente contra *rate limit*. `Next.js` · `React` · `Tailwind CSS` · [Repositório](https://github.com/tharciosantos/crypto-dashboard)

</details>

## Tecnologias e ferramentas

| Categoria | Tecnologias |
| :--- | :--- |
| **Frontend** | React, Next.js (App Router), TypeScript, JavaScript (ES2022+), TanStack Query, Tailwind CSS, Vite |
| **Backend e APIs** | Node.js, Express, Next.js Route Handlers, REST APIs, NextAuth.js, JWT, Zod |
| **Bancos de dados e ORM** | PostgreSQL, SQL, Supabase (RLS / RPC), Prisma ORM, MongoDB |
| **Testes e qualidade** | Vitest, React Testing Library, Cypress (E2E), Supertest, ESLint, Prettier |
| **Infra, CI/CD e serviços** | Git, GitHub Actions, Vercel, Cloudinary |

**Estudando atualmente:** Java e JVM (POO e estruturas de dados) · Arquitetura de software (SOLID e Clean Architecture) · DevOps (Docker e containers)

## Sobre mim

- **Formação:** Análise e Desenvolvimento de Sistemas na Anhanguera — 4º semestre, conclusão prevista para jul/2027
- **Bagagem prática:** suporte de TI, manutenção de equipamentos e rotinas administrativas — daí vêm os problemas de negócio que resolvo nos meus projetos
- **Localização:** Caeté, região metropolitana de Belo Horizonte (MG) · disponível para estágio ou júnior em formato presencial, híbrido ou remoto
