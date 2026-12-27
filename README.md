[![CI](https://github.com/SantinoSchiavoni/OrderFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/SantinoSchiavoni/OrderFlow/actions/workflows/ci.yml)

# OrderFlow — Gestor de Pedidos Full-Stack

**OrderFlow** es un proyecto para llevar a la práctica un ciclo completo de **CI/CD con Continuous Delivery**, **Infraestructura como Código** y **DevSecOps** sobre una aplicación full-stack de gestión de productos y pedidos (React + NestJS + PostgreSQL). Nació como trabajo integrador de Ingeniería de Software III.

## ✨ Qué demuestra este proyecto

| Práctica | Cómo está resuelto |
| :--- | :--- |
| **Flujo de trabajo** | Historias como issues y sprints en GitHub Projects; todo cambio entra por PR; releases SemVer |
| **CI** | GitHub Actions en cada PR y push a `main`, con `main` protegida |
| **Quality gate** | El pipeline falla si la cobertura de la lógica de negocio baja del 70% |
| **Build once, deploy many** | Imágenes Docker inmutables (`sha-<commit>`) en GHCR; QA y PROD corren la misma |
| **CD** | QA automático; PROD detrás de la aprobación manual de un environment |
| **Testing en el pipeline** | Unitarios, integración y E2E (Playwright) contra QA |
| **IaC** | Terraform para un entorno PREPROD efímero (Neon + Render) |
| **DevSecOps** | Dependabot, CodeQL, Secret Scanning y Push Protection |
| **Observabilidad** | Sentry, UptimeRobot y `/health` con versión y commit |

---

## 🔁 Pipeline CI/CD

```mermaid
flowchart LR
    PR["Pull Request / push a main"] --> B["build-backend<br/>tests + coverage"]
    PR --> F["build-frontend<br/>tests + coverage"]
    B -->|solo main| R[("GHCR<br/>sha-commit")]
    F -->|solo main| R
    R --> QA["deploy-qa<br/>+ smoke test"]
    QA --> I["integración<br/>API real"]
    I --> E["E2E<br/>Chromium"]
    E --> G{"Aprobación<br/>manual"}
    G --> P["deploy-prod<br/>+ smoke test"]
```

Definido en [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

- **Los PR verifican, solo `main` publica y despliega.**
- **Tests dentro de Docker:** se usa una etapa `test` del mismo Dockerfile que genera la imagen, con caché de capas en GitHub Actions.
- **Orden fail-fast:** si la API falla en integración, no se gasta un navegador en el E2E.
- **Smoke test por commit:** espera a que `/health` devuelva el SHA de la corrida, así no da verde contra la versión anterior.
- **Mismo artefacto en todos lados:** el frontend no hornea la URL de la API; Nginx la recibe en `BACKEND_URL` al arrancar.
- **Evidencia descargable:** reportes de coverage y de Playwright como artefactos de cada corrida.

### Entornos

| Entorno | Cómo se despliega | Base de datos (Neon) |
| :--- | :--- | :--- |
| QA | Automático al mergear a `main` | `app_qa` |
| PROD | Con aprobación manual | `app_prod` |
| PREPROD | A demanda con Terraform | Proyecto propio, descartable |

### Versionado y rollback

Releases con SemVer (`v1.0.0` a `v9.0.0`). Para volver atrás se redespliega la imagen `sha-<commit>` anterior, sin reconstruir. En un ensayo de rollback en Render la API tardó 70 s y el frontend 21 s. El rollback de código **no** revierte migraciones de base de datos.

---

## 🧪 Estrategia de testing

| Nivel | Herramienta | Dónde corre | Cantidad |
| :--- | :--- | :--- | :--- |
| Unitarios backend | Jest | Contenedor en CI | 20 |
| Unitarios frontend | Vitest | Contenedor en CI | 19 |
| Integración de API | Playwright (`request`) | QA | 3 |
| End-to-end | Playwright (Chromium) | QA | 3 |

El umbral del 70% se mide sobre la **lógica de negocio**, no sobre todo el código: en el backend, el dominio y los casos de uso de crear, confirmar y cancelar pedidos; en el frontend, `src/utils`. Controladores, persistencia y UI se verifican con integración y E2E.

---

## 🏗️ Infraestructura como Código

[`infra/`](infra/) crea con Terraform un entorno PREPROD completo: proyecto, rol y base en Neon, y los servicios de API y frontend en Render a partir de las imágenes de GHCR.

- Providers con versión fija (`neon` 0.18.0, `render` 1.9.1).
- La cadena de conexión y la URL de la API salen de los recursos creados, sin copiar y pegar.
- Credenciales por variables de entorno, nunca en el repo.
- Se ejecuta a mano, fuera del pipeline.

```bash
export NEON_API_KEY=...  RENDER_API_KEY=...  RENDER_OWNER_ID=...
cd infra
terraform init
terraform plan
terraform apply
terraform destroy   # el entorno es descartable
```

> Para usarlo en otra cuenta hay que cambiar el `org_id` de Neon en `main.tf`.

---

## 🔐 DevSecOps y observabilidad

- **SAST:** CodeQL (default setup) sobre JavaScript/TypeScript y los workflows.
- **Secretos:** Secret Scanning y Push Protection; los deploy hooks viven en los environments de GitHub.
- **Dependencias:** Dependabot cubrió npm (backend y frontend) y GitHub Actions durante el desarrollo. Hoy está desactivado (`dependabot.yml.disabled`) porque el proyecto ya no se mantiene; el pipeline de CI/CD sigue completo.
- **Errores y performance:** Sentry en backend y frontend. La telemetría detectó que `POST /api/orders` tenía un P95 de 1,71 s, y quedó registrado como mejora en el [issue #57](https://github.com/SantinoSchiavoni/OrderFlow/issues/57).
- **Disponibilidad:** UptimeRobot contra `/health` (se pausa fuera de las pruebas para no consumir el free tier).

---

## 🧭 Limitaciones y próximos pasos

- Hay un solo QA compartido: dos merges seguidos pueden pisarse. La salida sería entornos efímeros por PR.
- El pipeline todavía no corre el linter.
- El despliegue es un reemplazo en Render; Blue-Green es la estrategia propuesta, no implementada.
- Bajar el P95 de creación de pedidos a menos de 500 ms.

---

## 🚀 Requisitos previos

- **Node.js**: v20+ 
- **npm**: v10+
- **Docker**: v24+ & **Docker Compose**: v2.20+

---

## 🛠️ Aplicación

Backend en capas (dominio, aplicación, infraestructura, presentación), con máquina de estados para pedidos y descuento de stock transaccional.

### Stack

| Capa | Tecnología |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, React Router DOM, Vanilla CSS |
| **Backend** | NestJS, TypeScript, Clean Architecture |
| **Base de Datos** | PostgreSQL 16 |
| **ORM** | Prisma ORM |
| **Contenedores** | Docker, Docker Compose |

---

## ⚙️ Variables de Entorno

### Backend (`/backend/.env`)
```env
PORT=3000
NODE_ENV=development
DATABASE_URL="postgresql://orderflow:orderflow@localhost:5432/orderflow?schema=public"
CORS_ORIGIN="http://localhost:41777"
```

### Frontend (`/frontend/.env`)
```env
VITE_API_URL="http://localhost:3000"
```

---

## 🐳 Ejecución con Docker Compose (Recomendado)

Inicia toda la infraestructura (**PostgreSQL**, **Backend NestJS** y **Frontend Nginx**) con un solo comando:

```bash
cp .env.example .env
docker compose up --build
```

- **Frontend**: [http://localhost:41777](http://localhost:41777)
- **Backend API**: [http://localhost:3000/api/orders](http://localhost:3000/api/orders)
- **Healthcheck**: [http://localhost:3000/health](http://localhost:3000/health)

---

## 💻 Ejecución Manual Local

### 1. Iniciar PostgreSQL
Asegúrate de tener un contenedor o servicio de PostgreSQL activo en el puerto `5432` con las credenciales de tu `.env`.

### 2. Backend Setup
```bash
cd backend
npm ci
npx prisma generate
npx prisma migrate dev --name init
npm run prisma:seed
npm run start:dev
```

### 3. Frontend Setup
```bash
cd frontend
npm ci
npm run dev
```

---

## 🧪 Correr los tests en local

```bash
cd backend  && npm ci && npx prisma generate && npm run test:cov   # Jest
cd frontend && npm ci && npm run test:cov                          # Vitest
```

Con la app levantada (`docker compose up -d --build`):

```bash
cd frontend
npx playwright install chromium
API_BASE_URL=http://localhost:3000 E2E_BASE_URL=http://localhost:41777 npx playwright test
```

---

## 📊 Endpoints REST Principales

### Productos (`/api/products`)
- `GET /api/products`: Lista todos los productos.
- `GET /api/products/:id`: Obtiene un producto por ID.
- `POST /api/products`: Crea un nuevo producto.
- `PATCH /api/products/:id`: Actualiza precio/stock/nombre.
- `PATCH /api/products/:id/deactivate`: Desactiva un producto (borrado lógico).

### Pedidos (`/api/orders`)
- `GET /api/orders`: Lista pedidos (admite query params `?status=...&customerName=...`).
- `GET /api/orders/:id`: Obtiene el detalle de un pedido.
- `POST /api/orders`: Crea un nuevo pedido en estado `PENDING`.
- `PATCH /api/orders/:id`: Actualiza items/cliente mientras esté `PENDING`.
- `POST /api/orders/:id/confirm`: Transición `PENDING` -> `CONFIRMED` (descuenta stock de forma atómica).
- `POST /api/orders/:id/start-preparing`: Transición `CONFIRMED` -> `PREPARING`.
- `POST /api/orders/:id/deliver`: Transición `PREPARING` -> `DELIVERED`.
- `POST /api/orders/:id/cancel`: Cancela el pedido (`PENDING`/`CONFIRMED` -> `CANCELLED`). Restaura el stock si estaba confirmado.

---

## 📄 Decisiones
El porqué de cada decisión, con los problemas encontrados y su evidencia, está en [`decisiones.md`](decisiones.md).
