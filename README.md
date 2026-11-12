<div align="center">
  <h1>Olá, eu sou Tharcio Santos</h1>
  <p><strong>Desenvolvedor Full Stack Júnior · Estágio em Desenvolvimento</strong></p>
  <p>TypeScript · React · Next.js · Node.js · PostgreSQL</p>

  <p>
    Construo aplicações web completas — da interface e API REST à modelagem relacional, controle de acesso (RBAC/RLS) e testes automatizados no CI/CD.<br/>
    Trago na bagagem experiência prática em suporte de TI e manutenção de equipamentos, o que me ajuda a diagnosticar causas raiz e traduzir rotinas operacionais reais em software confiável.
  </p>

  <p>
    <a href="https://tharcio-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfólio-B91C1C?style=flat-square&logo=vercel&logoColor=white" alt="Portfólio" /></a>
    <a href="https://www.linkedin.com/in/tharcio-santos-dev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://tharcio-portfolio.vercel.app/curriculo-tharcio-santos.pdf"><img src="https://img.shields.io/badge/Currículo_PDF-57534E?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Currículo PDF" /></a>
    <a href="mailto:tharciosantos09@gmail.com"><img src="https://img.shields.io/badge/E--mail-57534E?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>
  </p>
</div>

## Projetos em destaque

### [ManutFlow](https://github.com/tharciosantos/manutflow) · Gestão de manutenção e ordens de serviço
Sistema full stack para controle de equipamentos, ordens de serviço e SLAs. Substitui planilhas por visibilidade operacional em tempo real do que está parado, em andamento ou atrasado — com dashboard, prazos e histórico auditável.

- **Segurança em profundidade (3 camadas):** Proxy SSR, validação na API e PostgreSQL RLS + triggers contra IDOR
- **Consistência e arquivos privados:** Atualização transacional via RPC (`SELECT ... FOR UPDATE`) e anexos em bucket privado com proxy autenticado
- **Qualidade e CI:** **207 testes automatizados em 19 suítes** (Vitest + Testing Library) integrados ao GitHub Actions

`Next.js` · `TypeScript` · `Tailwind CSS` · `Supabase` · `PostgreSQL` · `Vitest`

[**Demo ao vivo** *(login em 1 clique)*](https://manutflow.vercel.app) · [Estudo de Caso](https://tharcio-portfolio.vercel.app/projetos/manutflow) · [Repositório](https://github.com/tharciosantos/manutflow)

---

### [HelpFlow](https://github.com/tharciosantos/helpflow) · Service desk multi-empresa
Plataforma de chamados com arquitetura multi-tenant, garantindo no servidor que cada organização acesse exclusivamente seus próprios dados e tickets.

- **Controle de acesso e sessão:** Convite por código, perfis Cliente e Agente (RBAC *fail-closed* no servidor), revogação de sessão (`tokenVersion`) e *rate limiting*
- **Cobertura de ponta a ponta:** Validação de contratos com Zod, **169 testes unitários no Vitest (14 suítes)** e **15 fluxos E2E no Cypress**
- **Evolução arquitetural:** Base de domínio multi-tenant construída em JavaScript que originou a evolução para TypeScript *strict* e RLS em banco no ManutFlow

`Next.js` · `JavaScript` · `Prisma` · `PostgreSQL` · `NextAuth.js` · `Zod` · `Vitest` · `Cypress`

[**Demo ao vivo** *(login em 1 clique)*](https://helpflow.vercel.app) · [Estudo de Caso](https://tharcio-portfolio.vercel.app/projetos/helpflow) · [Repositório](https://github.com/tharciosantos/helpflow)

---

### [DevLinks](https://github.com/tharciosantos/devlinks-web) · Agregador de links full stack
Frontend SPA e API RESTful em repositórios desacoplados, com perfil público compartilhável, autenticação JWT e upload de avatar em nuvem.

- **API (`devlinks-api`):** Node.js, Express e MongoDB com autenticação JWT, verificação de *ownership*, validação Zod e **15 testes de integração** (Vitest + Supertest + MongoDB Memory Server)
- **Frontend (`devlinks-web`):** React e Vite com cache e sincronização otimista via TanStack Query, upload via Cloudinary e testes E2E com Cypress no GitHub Actions

`React` · `Vite` · `TanStack Query` · `Node.js` · `Express` · `MongoDB` · `Cloudinary` · `Cypress`

[**Demo ao vivo**](https://devlinks-web-api.vercel.app/) · [Repositório Web](https://github.com/tharciosantos/devlinks-web) · [Repositório API](https://github.com/tharciosantos/devlinks-api)

<details>
<summary><strong>Ver outros projetos publicados</strong></summary>

- **[Lista de Mercado PWA](https://lista-mercado-sage.vercel.app/)**: aplicação *offline-first* (Service Worker) com autocategorização de 220 itens e exportação formatada para WhatsApp. `React` · `Vite` · `PWA` · `Tailwind CSS` · [Repositório](https://github.com/tharciosantos/lista-mercado)
- **[Crypto Dashboard](https://crypto-dashboard-five-sandy.vercel.app/)**: painel financeiro consumindo a API CoinGecko com *fallback* resiliente contra *rate limit*. `Next.js` · `React` · `Tailwind CSS` · [Repositório](https://github.com/tharciosantos/crypto-dashboard)

</details>

## Tecnologias e ferramentas

| Categoria | Tecnologias |
| :--- | :--- |
| **Frontend** | React, Next.js (App Router), TypeScript, JavaScript (ES6+), TanStack Query, Tailwind CSS, Vite |
| **Backend e APIs** | Node.js, Express, Next.js Route Handlers, REST APIs, NextAuth.js, JWT, Zod |
| **Bancos de Dados e ORM** | PostgreSQL, SQL, Supabase (RLS / RPC), Prisma ORM, MongoDB |
| **Testes e Qualidade** | Vitest, React Testing Library, Cypress (E2E), Supertest, ESLint, Prettier |
| **Infra, CI/CD e Serviços** | Git, GitHub Actions, Vercel, Cloudinary |

**Atualmente estudando:** `Java e JVM` (POO e estruturas de dados) · `Arquitetura de Software` (SOLID e Clean Architecture) · `DevOps` (Docker e containers)

## Sobre mim

- **Formação:** Cursando **Análise e Desenvolvimento de Sistemas** na Anhanguera (4º semestre · conclusão prevista para jul/2027)
- **Bagagem prática:** Vivência anterior em suporte de TI, manutenção de equipamentos e rotinas administrativas — experiência que deu origem direta aos problemas de negócio resolvidos nos meus projetos
- **Localização e modalidade:** Caeté / Região Metropolitana de Belo Horizonte (MG) · **Disponível para estágio ou júnior (presencial, híbrido ou remoto)**
