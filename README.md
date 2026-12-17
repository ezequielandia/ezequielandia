# Hola, soy Ezequiel Agustín Andía 👋

**Software Developer & AI Integrator | SaaS · Network Architecture · Cloud Infra**
Desarrollador de Software e Infraestructura con experiencia en desarrollo potenciado por IA y resiliencia de sistemas en entornos de alta disponibilidad (Oil & Gas).

📍 *Bahía Blanca, Buenos Aires, Argentina*

[![EA-Soft](https://img.shields.io/badge/EA_Soft-Visitar_Web-00b4b6?style=for-the-badge&logo=firebase)](https://ea-soft.web.app/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visitar_Web-00b4b6?style=for-the-badge&logo=firebase)](https://sandia-portfolio.web.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-0e76a8?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/Ezequiel-Andia)

---

## 🚀 Sobre mí

Soy Desarrollador de Software y Especialista en Infraestructura con experiencia combinada en el desarrollo potenciado por Inteligencia Artificial y la resiliencia de infraestructura en entornos de alta disponibilidad (Oil & Gas).

Aplico Ingeniería de Software estructurada mediante Spec-Driven Development (SDD) y Harness Engineering (agents.md, Model Context Protocol, subagentes en OpenCode), combinando la solidez de la infraestructura crítica en TGS con las metodologías más avanzadas de ingeniería de software con IA.

98% de reducción de tiempo en la ingesta de datos corporativos mediante scripts ETL en Python. $0 de costo de infraestructura cloud en el despliegue de plataformas SaaS multi-cliente comerciales.

Construyo software asumiendo que la capa física o la red fallarán — garantizando la continuidad operativa sin señal implementando patrones offline-first en aplicaciones web B2B.

### 💻 Stack Tecnológico
- **Front-End:** React, Next.js, TypeScript.
- **Back-End & Data:** Node.js, Python, C#, .NET, PHP, Firebase, SQL.
- **Infraestructura, Redes & Seguridad:** Linux, Windows Server, Cloud Infra, Network Architecture, Cybersecurity.
- **IA & Metodologías:** AI Integration, RAG, MCP, Agentic IDEs, SDD, Offline-First.

---

## 🛠️ Proyectos Destacados

Aquí detallo la arquitectura y los problemas reales que resuelven mis desarrollos principales. (El código fuente de proyectos comerciales se mantiene privado por motivos de seguridad y propiedad intelectual, pero puedes ver demos funcionales en mi portfolio).

### 💼 1. EA-SOFT (Landing Page Institucional + CRM Propio de Gestión)
Un ecosistema digital que combina la presencia comercial de la agencia con una herramienta interna a medida para administrar clientes, oportunidades y seguimiento post-venta.

🚀 **[Visitar Landing Page](https://ea-soft.web.app/)** | **[Ver CRM](https://ea-soft-crm.web.app/)**

- **El Problema:** Necesitaba una vidriera digital que comunicara claramente los servicios de transformación digital sin tecnicismos excesivos, y al mismo tiempo un sistema centralizado para llevar el control de clientes, presupuestos, accesos técnicos y recordatorios de contacto sin depender de planillas dispersas.
- **La Solución Técnica:** Desarrollé dos aplicaciones independientes con el mismo stack moderno: una landing page estática *one-page* orientada a la conversión directa por WhatsApp (bajo un diseño *Glassmorphism* con estética azul y blanca) y un CRM propio con gestión de pipeline comercial, fichas técnicas por cliente, almacenamiento de documentos PDF y alertas de seguimiento periódico (3, 6 o 12 meses).
- **Stack:** `React 19`, `TypeScript`, `Vite`, `Firebase`.
- **Highlights Arquitectónicos:**
  - **Landing Page (SEO & Conversión):** Arquitectura modular orientada a rendimiento, accesibilidad (**WCAG 2.2 AA**), HTML semántico y CTAs contextuales integrados directamente a WhatsApp.
  - **CRM con Buscador Global (`Ctrl/Cmd + K`):** Filtrado instantáneo por nombre, empresa, contacto y servicio, sumado a vistas dedicadas para *Resumen*, *Clientes*, *Oportunidades* y *Seguimiento* (vencidos o próximos en 14 días).
  - **Seguridad y Persistencia Cloud:** Evolución a arquitectura *serverless* con **Firebase Auth** (restringido exclusivamente al administrador) y **Cloud Firestore** con guardado optimizado de archivos PDF por *chunks*.

### 🚘 2. PuntoConcesionaria (Sistema de Gestión y Catálogo Digital Automotriz)
Una plataforma integral con estética *Dark & Gold Premium* diseñada para centralizar el stock, agilizar el trabajo comercial y digitalizar la venta de vehículos en concesionarias.

🚀 **[Visitar PuntoConcesionaria](https://puntoconcesionaria.web.app/)**

- **El Problema:** Las concesionarias sufren de desincronización entre administración, vendedores y clientes: catálogos desactualizados, consultas lentas por stock en WhatsApp y falta de herramientas ágiles para consultar fichas técnicas, solicitar reservas y auditar rendimiento en tiempo real.
- **La Solución Técnica:** Desarrollé una plataforma integral con arquitectura *serverless* compuesta por tres módulos: catálogo público con caducidad automática de 15 días para vehículos vendidos e integración directa a WhatsApp; portal privado para vendedores; y un panel administrativo para control total del negocio.
- **Stack:** `React 19`, `TypeScript`, `Vite`, `Firebase`.
- **Highlights Arquitectónicos:**
  - Portal de vendedores protegido por tokens criptográficos únicos (**`crypto.getRandomValues`**) con copiado rápido de fichas técnicas para envío instantáneo.
  - Optimización de almacenamiento (**"Dieta de Datos"**) en Firestore, ranking de ventas en tiempo real y generador de reportes **HTML offline**.
  - Reglas de seguridad blindadas en **Firebase Auth y Cloud Firestore**, auditadas contra vulnerabilidades web (**CSP, HSTS, XSS**).

### 🚗 3. HistoryCar (Plataforma SaaS de Gestión y Mantenimiento Vehicular)
Una PWA diseñada para centralizar el "historial clínico" automotriz, facilitar el seguimiento de servicios y revalorizar el vehículo con registros comprobables y transferibles.

🚀 **[Visitar HistoryCar](https://myhistorycar.web.app/)**

- **El Problema:** Los conductores y administradores de pequeñas flotas pierden el rastro del mantenimiento al depender de anotaciones en papel. Esto provoca descuidos en la seguridad (olvidos de services o VTV) y devalúa el vehículo al no poder demostrar un historial de cuidados comprobable en el mercado de usados.
- **La Solución Técnica:** Desarrollé una *Progressive Web App* (PWA) que digitaliza el mantenimiento vehicular con notificaciones proactivas sin consumo de backend y un sistema de licencias por niveles pensado para el modelo B2B.
- **Stack:** `React`, `Tailwind CSS`, `Firebase`, `PWA`.
- **Highlights Arquitectónicos:**
  - Optimización extrema para el plan gratuito de Firebase mediante **caché offline de Firestore**, reduciendo drásticamente las lecturas a la base de datos.
  - Procesamiento nativo de archivos **JSON** en el navegador para la exportación e importación de historiales transferibles entre usuarios.
  - Doble capa de seguridad para el sistema de licencias B2B: **Guardianes de Ruta** en el frontend y **Reglas de Seguridad estrictas** en Cloud Firestore.

### 🍉 4. SandiaCatalog (SaaS Multi-tenant)
Una plataforma escalable diseñada para que pequeños comercios digitalicen sus ventas vía WhatsApp sin necesidad de conocimientos técnicos.

🚀 **[Ver Catálogo de Muestra / Contratar Servicios](https://sandiacatalog.web.app/catalogo/?uid=vufWNXyePsVtiYNcRYXA0zvnC9l1)**

* **El Problema:** Las plataformas de e-commerce tradicionales son complejas y costosas para negocios locales que solo necesitan un catálogo rápido y autogestionable.
* **La Solución Técnica:** Desarrollé una arquitectura *multi-tenant* donde cada cliente administra su propio espacio. 
* **Stack:** `Next.js 16`, `React`, `TypeScript`, `Tailwind CSS`, `Firebase`.
* **Highlights Arquitectónicos:**
    * Implementación de aislamiento de datos mediante reglas estrictas en **Firebase Auth y Firestore**.
    * Sistema de compresión de imágenes a **Base64** en el lado del cliente antes de subir a la base de datos, optimizando drásticamente los costos de almacenamiento Cloud.
    * Generación dinámica de códigos QR y URLs únicas para distribución instantánea de los catálogos.

### 🤖 5. Proyecto_Facturas (Bot de Automatización)
Script de automatización diseñado para eliminar el trabajo manual repetitivo en entornos corporativos.
* **El Problema:** Un proceso ineficiente obligaba a un operador a extraer manualmente cientos de líneas de datos de consumo desde facturas telefónicas en PDF para cargarlas en Excel, perdiendo horas de trabajo.
* **La Solución Técnica:** Aprovechando mi experiencia en lenguajes de scripting, desarrollé un bot que procesa archivos masivos de forma autónoma.
* **Stack:** `Python`, librerías de procesamiento de PDF y manipulación de datos.
* **Highlights Arquitectónicos:**
    * Extracción estructurada de información clave (Número de línea y Consumo) descartando el "ruido" del documento.
    * Generación automática de un reporte final estandarizado en formato Excel.
    * **Impacto:** Reducción de un proceso manual de varias horas a una ejecución automatizada de **menos de 2 minutos**.

### 📊 6. Cuentas Claras (Gestor Financiero Colaborativo)
Aplicación web diseñada para la previsión del flujo de caja en economías domésticas compartidas.
* **El Problema:** La gestión financiera entre múltiples miembros de un hogar suele ser desordenada, dificultando saber cuánto dinero real hay disponible para cubrir los gastos fijos.
* **La Solución Técnica:** Creé una interfaz dinámica que calcula y renderiza en tiempo real el balance general del mes.
* **Stack:** `React`, `Next.js`.
* **Highlights Arquitectónicos:**
    * Control colaborativo de ingresos y egresos.
    * Lógica de renderizado en tiempo real que compara el dinero disponible actual versus los gastos fijos proyectados.
    * Optimización del proyecto para un despliegue rápido y a costo cero en la nube.

---

## 🌍 Idiomas
* **Español:** Nativo
* **Portugués:** Avanzado (Certificación Oficial Celpe-Bras - INEP)
* **Inglés:** Técnico Intermedio (A2)

---
*¿Buscas a un desarrollador que entienda el ciclo de vida completo de un sistema? [Hablemos.](mailto:ezequiel.andia08@gmail.com)*
