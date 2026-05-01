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
   git clone https://github.com/yourusername/aquadrill-erp.git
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
 - **Filtros Avanzados**: Búsqueda por cliente, estado, fecha (Completado)
- **Historial Reciente**: Últimas cotizaciones con navegación rápida

## 🛠️ Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

### Database Management

```bash
# Generate Prisma client
npx prisma generate

# Push schema changes
npx prisma db push

# View database
npx prisma studio

# Reset and seed
npx prisma migrate reset
```

## 🗺️ Roadmap

- [ ] **Autenticación JWT/NextAuth**: Sistema de login seguro con roles
- [ ] **API REST**: Endpoints para integraciones externas
- [ ] **Reportes Automatizados**: Generación de reportes PDF programados
- [ ] **Notificaciones Push**: Alertas en tiempo real vía WebSockets
- [ ] **Multi-tenancy**: Soporte para múltiples empresas

## Distribution Notice (Portafolio)

Este repositorio se publica como un Showcase técnico para exhibir arquitectura e ingeniería. El código aquí expuesto es de propósito demostrativo; la versión del producto desplegada en producción puede estar sujeta a licencia propietaria y restricciones de distribución. Si deseas reutilizar partes de este proyecto, contacta al autor para obtener permisos y una versión compatible.

## Authors & Contact

- **Full-Stack Software Engineer** — [LinkedIn](https://www.linkedin.com/in/peter-uriel-ter%C3%A1n-bedregal-92506435b) | [GitHub](https://github.com/peterteranb)

---

**AquaDrill ERP** - Potenciando la eficiencia en perforación y construcción 🚀
