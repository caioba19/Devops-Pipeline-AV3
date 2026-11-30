# 🚀 Projeto 0 — Portal de Gestão de Laboratórios de TI
> **CRUD com PostgreSQL Gerenciado na Aiven, Infraestrutura como Código via Terraform e CI/CD com GitHub Actions.**

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-3.0.3-black?logo=flask)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)
![Terraform](https://img.shields.io/badge/Terraform-1.9.5-844FBA?logo=terraform)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render)

---

### 👥 Integrantes da Equipe
* **Caio Vitorino**
* **Caio Vinicius**
* **Daniel Oliveira**
* **Maicon Santos**
* **Matheus Rosa**

---

## 📌 Visão Geral do Projeto

Este projeto implementa o ciclo DevOps completo em escala controlada: planejamento, versionamento, provisionamento via infraestrutura como código (IaC), validação automatizada e publicação em nuvem com alta disponibilidade e segurança.

A aplicação web é um **Portal de Gestão de Laboratórios de TI**, desenvolvida em Flask com persistência direta em banco de dados **PostgreSQL gerenciado na Aiven**. Toda a infraestrutura na nuvem é criada e versionada via **Terraform** através de pipelines no **GitHub Actions**, sem necessidade de instalações locais.

### 📦 Entidades do Sistema

1. **Módulo de Equipamentos (`equipamentos`):**
   * `nome` *(Texto)* — Identificação do equipamento (ex.: Switch Cisco Catalyst 24p Gigabit).
   * `categoria` *(Texto)* — Categoria do item (Redes, Servidores, Periféricos).
   * `quantidade` *(Número Inteiro)* — **Campo não textual obrigatório**.
   * `status` *(Status / Seleção)* — Disponível, Em Uso, Em Manutenção, Desativado.

2. **Módulo de Agendamento de Salas / Labs (`reservas`):**
   * `sala` *(Texto)* — Nome da sala ou laboratório (ex.: Lab 04 - Infraestrutura Cloud).
   * `responsavel` *(Texto)* — Professor ou solicitante responsável.
   * `data_reserva` *(Data)* — Data agendada (formato AAAA-MM-DD) — **Campo não textual**.
   * `turno` *(Seleção)* — Manhã (08h-12h), Tarde (13h-17h), Noite (18h-22h).

---

## 🏛️ Diagrama de Arquitetura

O diagrama abaixo ilustra o fluxo de código, automação de infraestrutura, ciclo de vida do estado remoto e comunicação da aplicação:

```mermaid
flowchart LR
  subgraph Equipe["👥 Desenvolvimento"]
    Dev[Desenvolvedores]
  end

  subgraph GitHub["🐙 GitHub"]
    Repo[(Repositório Git)]
    subgraph Actions["⚙️ GitHub Actions"]
      Plan["PR: terraform fmt, validate & plan"]
      Apply["main: terraform apply (Aprovação Manual)"]
      CI["app: lint flake8, pytest & deploy hook"]
    end
  end

  subgraph GitLab["🦊 GitLab"]
    State[("Remote State HTTP")]
  end

  subgraph Aiven["☁️ Aiven Cloud"]
    PG[("PostgreSQL 16 Gerenciado<br/>service: equipe-01-pg")]
  end

  subgraph Render["🚀 Render Cloud"]
    App["Aplicação Flask (Docker)"]
  end

  User["🌐 Usuário Final"]

  Dev -->|Push / Pull Request| Repo
  Repo -->|Gatilho em terraform/**| Plan
  Plan -->|Revisão & Merge na main| Apply
  Apply -->|Autenticação & Provisionamento| AivenAPI[API Aiven]
  AivenAPI --> PG
  Apply <-->|Leitura e Lock do State| State
  Repo -->|Gatilho em app/**| CI
  CI -->|Dispara Hook com Sucesso| App
  App -->|Conexão TLS: AIVEN_DB_URL| PG
  CI -->|Verificação de integridade| HealthCheck["GET /healthz"]
  HealthCheck --> App
  User -->|Navegação Web HTTPS| App
```

---

## 🔐 Caminho dos Segredos e Variáveis

Nenhuma credencial ou token sensível é exposto no código ou nos arquivos `.tf`. Todos os valores são injetados em tempo de execução:

| Nome do Segredo / Variável | Onde Fica Configurado | Finalidade |
|---|---|---|
| `AIVEN_API_TOKEN` | GitHub Secret | Autenticação do provider Terraform na API da Aiven. |
| `AIVEN_PROJECT` | GitHub Secret | Nome do projeto criado no console da Aiven. |
| `TF_STATE_ADDRESS` | GitHub Secret | Endereço HTTPS do backend HTTP de State no GitLab. |
| `TF_STATE_USERNAME` | GitHub Secret | Nome de usuário para autenticar no backend de State. |
| `TF_STATE_PASSWORD` | GitHub Secret | Personal Access Token do GitLab (com escopo `api`). |
| `RENDER_DEPLOY_HOOK_URL` | GitHub Secret | Webhook para disparo automatizado de deploy no Render. |
| `APP_HEALTHCHECK_URL` | GitHub Secret | URL pública da aplicação para verificação pós-deploy. |
| `SERVICE_NAME` | GitHub Variable | Nome do serviço PostgreSQL (`equipe-01-pg`). |
| `CLOUD_NAME` | GitHub Variable | Nuvem e região na Aiven (`google-southamerica-east1`). |
| `PG_PLAN` | GitHub Variable | Nome do plano gratuito da Aiven (`startup-4`). |
| `AIVEN_DB_URL` | Render Environment | String de conexão TLS usada pela aplicação Flask. |

---

## 📁 Estrutura do Repositório

```
.
├── .github/workflows/
│   ├── terraform-plan.yml     # PR: fmt, validate e plan (sem alterar infra)
│   ├── terraform-apply.yml    # main: apply (exige aprovação de revisor)
│   ├── terraform-destroy.yml  # manual: remoção controlada de recursos
│   └── app-ci-cd.yml          # testes com postgres:16, lint flake8 e deploy
├── app/                       # Aplicação Web (Flask)
│   ├── app.py                 # Rotas do CRUD, validações e /healthz
│   ├── db.py                  # Camada de persistência SQL no PostgreSQL
│   ├── seed.py                # Script de população inicial do banco
│   ├── requirements.txt       # Dependências (Flask, psycopg2, gunicorn)
│   ├── Dockerfile             # Container para publicação no Render
│   ├── templates/             # Telas HTML (index, reservas, editar)
│   ├── static/                # CSS Dark Tech e validações JS
│   └── tests/test_app.py      # Testes automatizados de integração
├── terraform/                 # Infraestrutura como Código (IaC)
│   ├── main.tf                # Provedor Aiven, recurso PG, database e usuário
│   ├── variables.tf           # Declaração das variáveis de entrada
│   ├── outputs.tf             # Saídas sensíveis (URI e host)
│   ├── backend.tf             # Configuração do State HTTP remoto
│   └── terraform.tfvars.example # Arquivo de exemplo documentado
├── docs/                      # Documentação Técnica Formal
│   ├── adr-001.md             # Registro de Decisão de Arquitetura (Aiven vs VM)
│   ├── arquitetura.md         # Detalhamento arquitetural e CI/CD
│   ├── escopo.md              # Escopo formal de 1 página do sistema
│   ├── roteiro-video.md       # Roteiro cronometrado para o vídeo individual
│   └── entrega-canvas.md      # Modelo de envio para o portal Canvas
├── CHECKLIST.md               # Critérios de aceite validados
└── README.md                  # Este guia
```

---

## 🛠️ Passo a Passo para Reprodução (Menos de 1 Hora)

### 1. Criar o Projeto na Aiven
1. Acesse [aiven.io](https://aiven.io), crie uma conta gratuita e anote o nome do seu **Project**.
2. Em **User Information → Authentication Tokens**, gere um novo token de API.
3. No painel de criação de serviços, confira o nome do plano gratuito (ex.: `startup-4`) e a região desejada (ex.: `google-southamerica-east1`). Não crie o banco manualmente: o Terraform cuidará disso.

### 2. Configurar o State Remoto no GitLab
1. No [gitlab.com](https://gitlab.com), crie um projeto vazio (ex.: `terraform-state`).
2. Em **Settings → General**, anote o **Project ID**.
3. Em **User Settings → Access Tokens**, gere um token com escopo `api`.
4. O endereço do state será:
   ```text
   https://gitlab.com/api/v4/projects/<PROJECT_ID>/terraform/state/equipe-01
   ```

### 3. Configurar Secrets e Variables no GitHub
No repositório do GitHub, vá em **Settings → Secrets and variables → Actions**:
* **Secrets:** cadastre `AIVEN_API_TOKEN`, `AIVEN_PROJECT`, `TF_STATE_ADDRESS`, `TF_STATE_USERNAME` e `TF_STATE_PASSWORD`.
* **Variables:** cadastre `SERVICE_NAME` (`equipe-01-pg`), `CLOUD_NAME` e `PG_PLAN`.

### 4. Configurar Aprovação Manual de Produção
1. Em **Settings → Environments**, crie o ambiente `production`.
2. Habilite **Required Reviewers** e selecione os membros da equipe.

### 5. Provisionar a Infraestrutura
1. Acesse a aba **Actions** e execute o workflow **Terraform - Apply (main, com aprovação)**.
2. Clique em **Review deployments**, aprove a execução e acompanhe a criação do PostgreSQL na Aiven.

### 6. Publicar no Render
1. Crie uma conta no [render.com](https://render.com) e adicione um **New → Web Service** conectado ao repositório.
2. Defina **Root Directory: `app`** e **Environment: Docker**.
3. Em **Environment Variables**, adicione `AIVEN_DB_URL` com a URI fornecida pelo console da Aiven (trocando o banco de `defaultdb` para `appdb`).
4. Em **Settings**, defina o Health Check Path como `/healthz` e desative o Auto-Deploy.
5. Copie o **Deploy Hook** para o secret `RENDER_DEPLOY_HOOK_URL` e a URL pública para `APP_HEALTHCHECK_URL` no GitHub.

---

## 🧪 Testes Automatizados e Qualidade

O pipeline executa verificações a cada alteração na pasta `app/`:
* **Linter de Código:** Verificação de estilo com `flake8` limitando linhas a 100 caracteres.
* **Testes de Integração:** Executados via `pytest` contra uma instância real de PostgreSQL 16 provisionada via container de serviço no GitHub Actions.
* **Health Check Pós-Deploy:** Validação do endpoint `/healthz` garantindo status HTTP 200 antes de finalizar o workflow.

Para rodar os testes localmente com um PostgreSQL ativo:
```bash
pytest app/tests/test_app.py -v
```

---

## 📄 Documentos de Referência

* [ADR-001 — Decisão do PostgreSQL Aiven](file:///c:/Users/caiov/Downloads/projeto0-crud-aiven/docs/adr-001.md)
* [Documento de Escopo do Sistema](file:///c:/Users/caiov/Downloads/projeto0-crud-aiven/docs/escopo.md)
* [Detalhamento de Arquitetura e Segredos](file:///c:/Users/caiov/Downloads/projeto0-crud-aiven/docs/arquitetura.md)
* [Roteiro do Vídeo Individual de 5 Minutos](file:///c:/Users/caiov/Downloads/projeto0-crud-aiven/docs/roteiro-video.md)
* [Checklist de Critérios de Aceite](file:///c:/Users/caiov/Downloads/projeto0-crud-aiven/CHECKLIST.md)
