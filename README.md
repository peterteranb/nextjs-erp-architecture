# AquaDrill ERP - Enterprise Resource Planning para Perforación

[![Next.js](https://img.shields.io/badge/Next.js-15.0.0-black)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.0-38B2AC)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-7.6.0-2D3748)](https://prisma.io/)
[![MySQL/MariaDB](https://img.shields.io/badge/MySQL/MariaDB-4479A1)](https://mariadb.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0.0-3178C6)](https://typescriptlang.org/)

Un ERP/CRM completo diseñado para empresas de perforación y construcción, construido con arquitectura moderna basada en Server Actions y transacciones atómicas. Implementa el patrón "Mutabilidad Total" sin Prisma en el cliente, asegurando integridad de datos y rendimiento óptimo.

## Core Achievement

Hemos construido un sistema ERP robusto capaz de evitar colisiones de inventario y pérdida de integridad en entornos concurrentes mediante el uso sistemático de transacciones atómicas (`prisma.$transaction`) y el patrón de "Mutabilidad Total" implementado con Next.js Server Actions. Esto elimina el estado mutable sensible en el cliente, centraliza la lógica crítica en el servidor y garantiza que operaciones concurrentes (ventas, compras, devoluciones) se ejecuten de forma segura y determinista.

## ✨ Key Features (Technical Showcase)

| Feature | Technical Implementation | Impact |
|--------:|:------------------------|:------|
| 📄 Generador de PDF (WYSIWYG) | `contentEditable` + `html2canvas` → `jsPDF` con paginado inteligente y saltos controlados | Evita cortes de página y produce PDFs profesionales desde el editor WYSIWYG |
| 📦 Inventario & Compras | `prisma.$transaction` para crear `Purchase` + `PurchaseDetail` y `itemAPU.stockActual` incrementado atómicamente | Previene condiciones de carrera en stock en operaciones concurrentes |
| 🛒 Ventas Directas | Server Action `createSale` valida stock y decrementa `stockActual` dentro de una transacción | Integridad de inventario garantizada al momento de venta |
| 🔄 Devoluciones Pro | `createReturn` transaccional; `TIPO=VENTA` suma stock, `TIPO=COMPRA` resta stock (validación previa) | Permite revertir operaciones con auditoría y sin inconsistencias |
| 🏗️ Control Gastos Operativos | Modelado de `OperationCost` y equipos; reportes en dashboard y filtros | Trazabilidad de costos por equipo/proyecto |
| 👥 CRM Avanzado | Perfiles con historial de cotizaciones y ventas; Server Actions para consultas y mutaciones | Mejora la visibilidad del cliente y soporte a decisiones comerciales |

### 📸 Visual Showcase

<img src="./docs/images/dashboard-placeholder.gif" width="100%" alt="Dashboard Placeholder" />
<img src="./docs/images/pdf-generator-placeholder.gif" width="100%" alt="PDF Generator Placeholder" />
<img src="./docs/images/inventory-placeholder.gif" width="100%" alt="Inventory Placeholder" />
<img src="./docs/images/mobile-ui-placeholder.gif" width="100%" alt="Mobile UI Placeholder" />

## 🏗️ Architecture & Stack

- **Frontend**: Next.js 15 App Router, React 19, TypeScript
- **Styling**: Tailwind CSS 3.4.0 (Mobile-First responsive design)
- **Database**: Prisma ORM with MariaDB/MySQL
- **State Management**: Server Actions + Client Components (minimal client state)
- **PDF Generation**: `html2canvas` + `jsPDF` (control de paginado)
- **Icons**: Lucide React

### Principios de Diseño
- **Server-First**: Lógica crítica en Server Actions, UI ligera en Client Components
- **Transacciones Atómicas**: Operaciones de inventario y finanzas encapsuladas con `prisma.$transaction`
- **Mutabilidad Total**: Evitar estado crítico en el cliente para prevenir inconsistencias en entornos con concurrencia alta
- **Mobile-First**: Componentes diseñados para pantallas pequeñas, con scroll horizontal en tablas cuando aplica

## 🚀 Quickstart

### Prerequisites
- Node.js 18+
- MariaDB/MySQL database
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd aquadrill-erp
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your database credentials
   ```

4. **Setup database**
   ```bash
   npx prisma generate
   npx prisma db push
   npx prisma db seed
   ```

5. **Run development server**
   ```bash
   npm run dev
   ```

6. **Open**: http://localhost:3000

## 📊 Dashboard Features

- **KPIs en Tiempo Real**: Cotizaciones pendientes, gastos operativos, stock crítico
- **Alertas de Stock**: Notificaciones automáticas cuando ítems bajan del mínimo
- **Filtros Avanzados**: Búsqueda dinámica por cliente, estado y fecha integrada con la URL (Server-Side URL Params).
- **Historial Reciente**: Últimas cotizaciones con navegación rápida

## 🛠️ Estándares de Desarrollo & Flujo Interno

Aunque el código es privado, el desarrollo del sistema sigue estrictos estándares de la industria:
- **Database Schema Management:** Migraciones controladas y tipado seguro end-to-end generado dinámicamente con Prisma Client.
- **Seguridad:** Hashing de contraseñas con `bcryptjs`, protección de rutas con Next.js Middleware y validación de roles (RBAC).
- **Rendimiento:** Componentes de React renderizados en el servidor (SSR) por defecto, delegando al cliente únicamente los componentes interactivos para minimizar el JavaScript (hydration).

## 🗺️ Roadmap

- [x] **Autenticación y Seguridad**: Sistema de login seguro con Middleware, encriptación Bcrypt y control de roles (RBAC).
- [x] **Reportes Automatizados**: Generación de reportes PDF (Ventas, Gastos, Inventario) con endpoints preparados para Cron Jobs.
- [x] **API REST Básica**: Endpoints seguros para lectura de datos externos.
- [ ] **Multi-tenancy (V2.0)**: Arquitectura base para soportar múltiples empresas inquilinas sin mezcla de datos.
- [ ] **WebSockets (V2.0)**: Notificaciones push en tiempo real para alertas de stock crítico.

## Distribution Notice (Portafolio)

Este repositorio se publica como un Showcase técnico para exhibir arquitectura e ingeniería. El código aquí expuesto es de propósito demostrativo; la versión del producto desplegada en producción puede estar sujeta a licencia propietaria y restricciones de distribución. Si deseas reutilizar partes de este proyecto, contacta al autor para obtener permisos y una versión compatible.

## Authors & Contact

- **Full-Stack Software Engineer** — [LinkedIn](https://www.linkedin.com/in/peter-uriel-ter%C3%A1n-bedregal-92506435b) | [GitHub](https://github.com/peterteranb)

---

**AquaDrill ERP** - Potenciando la eficiencia en perforación y construcción 🚀
