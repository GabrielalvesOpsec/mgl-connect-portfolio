# M.G.L Connect — Plataforma de Gestão Logística

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-MVC_%2F_Razor_%2F_APIs-0F172A?style=flat-square&logo=dotnet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![CI](https://img.shields.io/badge/Security_CI-Gitleaks_%2B_Tests-10B981?style=flat-square&logo=githubactions&logoColor=white)

Sistema completo de gestão logística desenvolvido em **C# / ASP.NET Core (.NET 10)** — conectando **central operacional (Command Center), motoristas em campo (App Android / PWA Offline-First) e clientes corporativos** com foco em **controle de acesso por perfil (RBAC), segurança de dados, comprovante digital de entrega (POD + SHA-256), rastreamento em tempo real (SignalR), auditoria operacional e conteinerização com Docker**.

> **Disponível para Empresas e Transportadoras:** Nascido como projeto integrador de Análise e Desenvolvimento de Sistemas (UNIP), o **M.G.L Connect** evoluiu para uma plataforma conteinerizada rodando ao vivo na nuvem (**Microsoft Azure**), disponível para **implantação e customização sob medida (white-label)** ou **operação em modelo SaaS**.
>
> 💬 **Quer ver uma demonstração ao vivo (15 min)?** Chame pelo LinkedIn: [linkedin.com/in/gabriel-alves-sec](https://www.linkedin.com/in/gabriel-alves-sec/)

---

## Telas da Plataforma (Ambiente Real na Nuvem)

<p align="center">
  <img src="./docs/screenshots/01_login.png" alt="M.G.L Connect — Acesso ao Command Center" width="92%" />
</p>

| Central Operacional (Dashboard em Tempo Real) | Comprovante Digital de Entrega (POD + SHA-256 + GPS) |
| :---: | :---: |
| ![Dashboard](./docs/screenshots/02_dashboard_admin.png) | ![POD Digital](./docs/screenshots/03_comprovante_pod_sha256.png) |

| Portal do Cliente Corporativo (Isolado por CNPJ) | Rastreamento Público Protegido (Privacy by Design / LGPD) |
| :---: | :---: |
| ![Portal do Cliente](./docs/screenshots/10_portal_cliente.png) | ![Rastreio Público](./docs/screenshots/09_rastreio_publico.png) |

| Histórico GPS Operacional & Telemetria Verificável | Área do Motorista (Mobile / PWA Offline-First) |
| :---: | :---: |
| ![Histórico GPS](./docs/screenshots/06_historico_gps.png) | <img src="./docs/screenshots/11_motorista_mobile.png" alt="Área do Motorista Mobile" width="240" /> |

---

## Formatos de Contratação e Implantação

- **Implantação & Customização Sob Medida (White-Label):** adaptação de identidade visual, domínio próprio, fluxos de despacho, regras de negócio, integrações (NF-e / ERP) e deploy dedicado em nuvem (Azure/AWS/VPS) ou infraestrutura local.
- **Modelo SaaS (Pronto para Usar):** ambiente gerenciado em nuvem para pequenas e médias transportadoras saírem da planilha e do controle manual no WhatsApp rapidamente, com setup assistido e suporte técnico.

---

## Principais Recursos e Controles de Segurança

- **Autenticação e Controle de Acesso (RBAC):** separação estrita de responsabilidades e escopo entre perfis de **Administrador**, **Cliente Corporativo / Intermediador** (com vínculo de CNPJ resolvido no servidor) e **Motorista**.
- **Comprovante Digital de Entrega (POD) Auditável:** coleta de assinatura digital no celular do motorista, protocolo UUID, coordenadas GPS validadas com margem de precisão, **hash criptográfico SHA-256 da assinatura** e exportação de comprovante em **PDF**.
- **Rastreamento Público com Privacidade por Design (LGPD):** códigos de rastreio de alta entropia (rotacionáveis) expõem projeção mínima de status em etapas e atualizações via SignalR, sem vazar endereço completo, documentos ou comprovantes privados.
- **Operação Mobile / App Android + PWA Offline-First:** interface responsiva para motoristas com ativação de turno por código temporário, recálculo de rota (**OSRM**) e filas persistentes em `IndexedDB` para operar mesmo em docas e rodovias sem sinal.
- **Telemetria GPS, Restrições de Veículo e Auditoria:** histórico GPS verificável por viagem, avaliação de restrições para caminhões (altura, largura, massa bruta, eixos), alertas de emergência e trilha de auditoria operacional.
- **Proteção de Dados e DevSecOps no CI:** uso de `ASP.NET Core DataProtection` persistido via EF Core e workflow em [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) com GitHub Actions fixadas por SHA, testes automatizados (.NET e JavaScript) e varredura contínua de segredos com **Gitleaks**.
- **Multi-banco e Infraestrutura Conteinerizada:** suporte configurável a **SQLite**, **SQL Server** e **PostgreSQL**, acompanhado de [`Dockerfile`](./Dockerfile) e [`docker-compose.yml`](./docker-compose.yml).

---

## Arquitetura e Stack Tecnológica

| Camada | Tecnologias |
| :--- | :--- |
| **Backend & Web** | C#, .NET 10, ASP.NET Core MVC/Razor, SignalR, Swagger/OpenAPI |
| **Persistência** | Entity Framework Core (SQLite, SQL Server, PostgreSQL) |
| **Segurança & Qualidade** | ASP.NET Core DataProtection, RBAC, SHA-256 POD, Gitleaks, Testes unitários/HTTP (.NET) e JS |
| **Frontend, Mapas & Mobile** | JavaScript, Leaflet, OSRM, IndexedDB (PWA offline), App Android (APK) |
| **Infraestrutura & Nuvem** | Docker, Docker Compose, GitHub Actions, Microsoft Azure |

---

## Estrutura do Projeto

```text
mgl-connect/
├── src/
│   ├── MglConnect.Web/        # Aplicação ASP.NET Core (Controllers, Hubs, Middleware, Services, Views)
│   └── MglConnect.Tests/      # Testes automatizados .NET e suíte JavaScript
├── sql/                       # Scripts de esquema SQL Server
├── deploy/                    # Configurações de implantação e demonstração
├── docs/                      # Arquitetura, requisitos, segurança, compliance, QA e screenshots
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

## Autor & Contato Comercial

**Gabriel dos Santos Alves** — Cibersegurança · Segurança da Informação · Engenharia de Software · Linux · SOC N1

- LinkedIn (Demos & Contato Comercial): [linkedin.com/in/gabriel-alves-sec](https://www.linkedin.com/in/gabriel-alves-sec/)
- Portfólio e Currículo: [gabrielalvesopsec.github.io](https://gabrielalvesopsec.github.io/)
- GitHub: [github.com/GabrielalvesOpsec](https://github.com/GabrielalvesOpsec)
