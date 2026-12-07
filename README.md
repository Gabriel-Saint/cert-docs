# CertDocs

Aplicação web para distribuir materiais restritos (apostilas, cursos) em PDF e emitir certificados.

- Cada PDF baixado sai com o **nome e o CPF de quem baixou** em todas as páginas, e o download fica registrado. Se o arquivo vazar, dá para saber a origem.
- O aluno solicita o certificado, o administrador aprova ou recusa, e qualquer pessoa confere a autenticidade por código ou QR Code.

Diferença para o [cert-issuer-api](https://github.com/Gabriel-Saint/cert-issuer-api): aqui os certificados fazem parte de uma aplicação completa, com usuários e telas; lá a emissão é um serviço que outros sistemas consomem.

## Stack

- **API:** NestJS 11, Prisma 7, PostgreSQL 16, JWT
- **Web:** Angular 22 (standalone, zoneless, signals), Angular Material
- **PDF:** PDFKit (materiais) e Playwright (certificados)
- **Testes:** Jest, fast-check, Supertest e Vitest
- **Monorepo e infra:** Nx e Docker Compose

## Como rodar

Pré-requisitos: Node.js 22.12+, npm 11+ e Docker.

```bash
npm install
cp .env.example .env        # ajuste JWT_SECRET

npm run db:up               # sobe o PostgreSQL
npm run db:migrate
npm run db:seed             # cria o ADMIN e documentos de exemplo
npm run start:api           # http://localhost:3000/api
npm run start:web           # http://localhost:4200 (em outro terminal)
```

Login do seed: `admin@example.com` / `admin12345`. Swagger em http://localhost:3000/api/docs.

Para gerar certificados fora do Docker, instale o Chromium uma vez: `npx playwright install --only-shell chromium`.

Não defina `PORT` no `.env`: o Nx carrega o arquivo em todas as tarefas e o Angular disputaria a porta da API.

Para subir só o banco e a API em containers: `docker compose up -d --build`.

## Testes

```bash
npm run ci                        # lint, typecheck, testes e build
npx nx run api:test-integration   # exige PostgreSQL e Chromium
```

## Arquitetura

```
apps/api      NestJS: domain, application, infrastructure e presentation
apps/web      Angular
libs/shared   tipos, contratos e validação de CPF usados pelos dois
```

A API segue a arquitetura hexagonal: `presentation` e `infrastructure` dependem de `application`, que depende de `domain`. Domínio e casos de uso não importam NestJS nem Prisma, então são testados sem banco.

## Documentação

- [Rotas da API](docs/api.md)
- [Certificados](docs/certificados.md)
- [Decisões técnicas](docs/decisoes.md)
- Especificações ([Kiro](https://kiro.dev)): [materiais com CPF](.kiro/specs/cpf-pdf-watermark-generator/requirements.md), [certificados](.kiro/specs/certificate-issuance/requirements.md) e [interface](.kiro/specs/web-ui-refinements/requirements.md)
