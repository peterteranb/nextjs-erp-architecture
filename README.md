# AquaDrill ERP (prototipo)

Prototipo de un sistema de gestión para una empresa de perforación de pozos: cotizaciones, compras, inventario, ventas y gastos.

**Estado:** proyecto personal sin uso en producción. Lo hice para explorar cómo digitalizar las cotizaciones de una empresa familiar. El código es privado; aquí se muestran las pantallas y las decisiones técnicas.

## Pantallas

<img src="./docs/images/dashboard-placeholder.gif" width="100%" alt="Panel principal" />
<img src="./docs/images/pdf-generator-placeholder.gif" width="100%" alt="Generador de cotizaciones en PDF" />
<img src="./docs/images/inventory-placeholder.gif" width="100%" alt="Inventario" />
<img src="./docs/images/mobile-ui-placeholder.gif" width="100%" alt="Versión para celular" />

## Qué incluye

- Cotizaciones editables que se exportan a PDF
- Compras, ventas y devoluciones que actualizan el inventario
- Gastos operativos por equipo
- Clientes con historial de cotizaciones y ventas
- Inicio de sesión con roles

## Decisiones técnicas

- Las operaciones de stock se hacen dentro de una transacción (`prisma.$transaction`), para que una compra o venta no quede a medias.
- La lógica de negocio corre en el servidor con Server Actions de Next.js.

## Tecnologías

Next.js 15, React 19, TypeScript, Tailwind CSS, Prisma y MariaDB.

## Limitaciones

- No se probó con usuarios reales ni con varios usuarios a la vez.
- Se desarrolló con asistencia de IA.

## Autor

Peter Uriel Terán Bedregal · [GitHub](https://github.com/peterteranb) · [LinkedIn](https://www.linkedin.com/in/peter-uriel-ter%C3%A1n-bedregal-92506435b/)
