# M.G.L Connect — Plataforma Acadêmica de Gestão Logística

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-MVC_%2F_Razor_%2F_APIs-0F172A?style=flat-square&logo=dotnet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/Security_CI-Gitleaks_%2B_Tests-10B981?style=flat-square&logo=githubactions&logoColor=white)

Projeto acadêmico (Análise e Desenvolvimento de Sistemas — UNIP) de um sistema web de gestão logística desenvolvido em **C# / ASP.NET Core (.NET 10)** com foco em **controle de acesso por perfil, segurança de dados, APIs estruturadas, auditoria operacional, rastreamento em tempo real (SignalR) e conteinerização com Docker**.

> **Nota de escopo:** Aplicação acadêmica em evolução contínua, projetada para validação arquitetural e prática de desenvolvimento seguro. Não homologada para uso em produção comercial.

---

## Principais Recursos e Controles de Segurança

- **Autenticação e Controle de Acesso (RBAC):** Separação clara de responsabilidades e escopo entre perfis de **Administrador**, **Cliente / Intermediador** (com vínculo de cliente resolvido no servidor) e **Motorista**.
- **Rastreamento Público com Privacidade por Design:** Códigos de rastreio de alta entropia expõem projeção mínima de dados e atualizações via SignalR; códigos legados retornam apenas status básico sem dados pessoais.
- **Proteção de Dados e Comprovante de Entrega (POD):** Uso de `ASP.NET Core DataProtection` persistido via EF Core e segregação entre comprovantes privados (assinatura/PDF) e projeções públicas.
- **Operação Mobile/PWA Offline-First:** Interface responsiva para motoristas com filas persistentes em `IndexedDB` para telemetria GPS e comprovantes de entrega.
- **Pipeline de CI com Verificação de Segredos:** Workflow em [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) com GitHub Actions fixadas por SHA, build/testes automatizados (.NET e JavaScript) e varredura de credenciais com **Gitleaks**.
- **Multi-banco e Infraestrutura:** Suporte configurável a **SQLite**, **SQL Server** e **PostgreSQL**, acompanhado de [`Dockerfile`](./Dockerfile) e [`docker-compose.yml`](./docker-compose.yml).

---

## Arquitetura e Stack Tecnológica

| Camada | Tecnologias |
| :--- | :--- |
| **Backend & Web** | C#, .NET 10, ASP.NET Core MVC/Razor, SignalR, Swagger/OpenAPI |
| **Persistência** | Entity Framework Core (SQLite, SQL Server, PostgreSQL) |
| **Segurança & Qualidade** | ASP.NET Core DataProtection, RBAC, Gitleaks, Testes unitários/HTTP (.NET) e JS |
| **Frontend & Mapas** | JavaScript, Leaflet, IndexedDB (PWA offline) |
| **Infraestrutura** | Docker, Docker Compose, GitHub Actions |

---

## Estrutura do Projeto

```text
mgl-connect/
├── src/
│   ├── MglConnect.Web/        # Aplicação ASP.NET Core (Controllers, Hubs, Middleware, Services, Views)
│   └── MglConnect.Tests/      # Testes automatizados .NET e suíte JavaScript
├── sql/                       # Scripts de esquema SQL Server
├── deploy/                    # Configurações de demonstração
├── docs/                      # Arquitetura, requisitos, segurança, compliance e QA
├── scripts/                   # Scripts auxiliares de ambiente local e validação
├── Dockerfile                 # Build conteinerizado da aplicação
└── docker-compose.yml         # Orquestração local
```

---

## Execução Local e Testes

### Pré-requisitos
- SDK **.NET 10**
- **Node.js** (para a suíte de testes JavaScript)
- **Docker** *(opcional)*

### Build e Testes Automatizados

```bash
dotnet restore MglConnect.sln
dotnet build MglConnect.sln --no-restore -c Debug

# Execução dos testes .NET em modo local (SQLite descartável em loopback)
env -u MGLCONNECT_SQLSERVER_TEST_CONNECTION -u MGLCONNECT_POSTGRES_TEST_CONNECTION \
  dotnet test MglConnect.sln --no-build --no-restore -c Debug

# Testes JavaScript
node --test src/MglConnect.Tests/JavaScript/*.test.cjs
```

### Prévia Local em Loopback

```bash
bash scripts/dev-local.sh
```

O script compila e inicializa a aplicação localmente com banco e chaves de demonstração isolados.

---

## Documentação Técnica Adicional

- [Arquitetura Mobile, API e Banco](./docs/ARQUITETURA_MOBILE_API_BANCO.md)
- [Segurança e Isolamento](./docs/FASE_1B_SEGURANCA_ISOLAMENTO.md)
- [Mapa de APIs e Integrações](./docs/FASE_2_MAPA_APIS_E_INTEGRACOES.md)
- [Diagrama de Implantação](./docs/DIAGRAMA_IMPLANTACAO.md)
- [Infraestrutura Docker e Nuvem](./docs/ETAPA_8A_INFRAESTRUTURA_DOCKER_NUVEM.md)
- [Operação de Backup e Restauração](./docs/OPERACAO_BACKUP_RESTAURACAO.md)

---

## Autor

**Gabriel dos Santos Alves** — Cibersegurança · Segurança da Informação · Linux · SOC N1

- Portfólio e Currículo: [gabrielalvesopsec.github.io](https://gabrielalvesopsec.github.io/)
- GitHub: [github.com/GabrielalvesOpsec](https://github.com/GabrielalvesOpsec)
- LinkedIn: [linkedin.com/in/gabriel-alves-sec](https://www.linkedin.com/in/gabriel-alves-sec/)
