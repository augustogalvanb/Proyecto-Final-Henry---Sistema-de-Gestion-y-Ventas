<p align="center">
  <img src="https://res.cloudinary.com/dtwxythux/image/upload/v1746139566/37da6594c977bf38c2aa11511ce359249c7fc531_kbk3m9.png" width="120" alt="Safestock logo" />
</p>

# SafeStock - Sistema de Gestión y Ventas SaaS

![Next.js](https://img.shields.io/badge/Next.js-15.1.7-black?style=flat&logo=next.js)
![NestJS](https://img.shields.io/badge/NestJS-11.0-E0234E?style=flat&logo=nestjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue?style=flat&logo=typescript)
![React](https://img.shields.io/badge/React-19.0-61DAFB?style=flat&logo=react)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-316192?style=flat&logo=postgresql)

## 📋 Descripción del Proyecto

**SafeStock** es una aplicación web SaaS completa diseñada para la gestión integral de tiendas, inventarios y ventas. Este proyecto fue desarrollado como Proyecto Final del Bootcamp Henry y representa una solución profesional para administradores que necesitan controlar múltiples sucursales, gestionar productos y supervisar ventas en tiempo real.

El sistema permite a los administradores:
- 🏪 Gestionar múltiples sucursales con usuarios vendedores
- 📦 Controlar inventario y stock de productos
- 💰 Registrar y consultar ventas con actualización automática de inventario
- 💳 Manejar suscripciones con diferentes planes de pago
- 👥 Administrar usuarios con diferentes roles y permisos
- 📊 Visualizar estadísticas y métricas de negocio

## 🏗️ Arquitectura del Proyecto

Este proyecto está dividido en dos aplicaciones principales:

```
├── Back/          # API Backend (NestJS)
└── Front/         # Aplicación Frontend (Next.js)
```

### Backend (NestJS)
- **Framework:** NestJS con TypeScript
- **Base de datos:** PostgreSQL con TypeORM
- **Autenticación:** JWT + Google OAuth
- **Pagos:** Stripe para suscripciones
- **Almacenamiento:** Cloudinary para imágenes
- **Emails:** Nodemailer para verificación de usuarios
- **Documentación:** Swagger UI disponible en `/api`

### Frontend (Next.js)
- **Framework:** Next.js 15 (App Router)
- **UI:** React 19 con TypeScript
- **Estilos:** TailwindCSS + HeroUI
- **Estado:** Zustand para gestión de estado
- **Autenticación:** NextAuth.js
- **Animaciones:** Framer Motion
- **Formularios:** React Hook Form

## 🚀 Características Principales

### Para Administradores
- ✅ Dashboard centralizado con métricas en tiempo real
- ✅ Creación y gestión de múltiples sucursales
- ✅ Asignación de productos y stock por tienda
- ✅ Control de usuarios vendedores
- ✅ Sistema de suscripciones con planes flexibles
- ✅ Visualización de historial de ventas

### Para Vendedores
- ✅ Acceso a inventario de su sucursal
- ✅ Registro de ventas con actualización automática de stock
- ✅ Consulta de productos disponibles
- ✅ Historial de ventas realizadas

### Características Técnicas
- 🔐 Autenticación segura con JWT y Google OAuth
- 💾 Transacciones de base de datos para operaciones críticas
- 📧 Verificación de email en registro
- 🎨 Interfaz responsive y moderna
- ⚡ Optimización de rendimiento con Next.js 15
- 🔄 Restauración automática de stock al eliminar ventas
- 📱 Diseño mobile-first

## 🛠️ Stack Tecnológico

### Backend
| Tecnología | Uso |
|------------|-----|
| NestJS | Framework backend modular |
| TypeORM | ORM para PostgreSQL |
| PostgreSQL | Base de datos relacional |
| Stripe | Procesamiento de pagos |
| Cloudinary | Almacenamiento de imágenes |
| Nodemailer | Envío de emails |
| JWT | Autenticación y autorización |
| Swagger | Documentación de API |

### Frontend
| Tecnología | Uso |
|------------|-----|
| Next.js 15 | Framework React con SSR |
| React 19 | Biblioteca de UI |
| TypeScript | Tipado estático |
| TailwindCSS | Framework de estilos |
| HeroUI | Componentes UI |
| Zustand | Gestión de estado |
| NextAuth.js | Autenticación |
| Axios | Cliente HTTP |
| Framer Motion | Animaciones |

## 📦 Instalación

### Prerrequisitos
- Node.js v20 o superior
- PostgreSQL
- Cuentas en: Cloudinary, Stripe, Gmail (para Nodemailer)

### Instalación Completa

1. **Clonar el repositorio:**
```bash
git clone https://github.com/augustogalvanb/Proyecto-Final-Henry---Sistema-de-Gestion-y-Ventas.git
cd Proyecto-Final-Henry---Sistema-de-Gestion-y-Ventas
```

2. **Configurar Backend:**
```bash
cd Back
npm install
```
Crear archivo `.env.development` con las variables necesarias (ver `Back/README.md` para detalles).

3. **Configurar Frontend:**
```bash
cd ../Front
npm install
```
Crear archivo `.env.local` con la URL del backend (ver `Front/README.md` para detalles).

4. **Iniciar Base de Datos:**
```bash
# Crear base de datos PostgreSQL llamada 'sistema_gestion'
# TypeORM sincronizará las tablas automáticamente
```

5. **Ejecutar aplicaciones:**

Terminal 1 - Backend:
```bash
cd Back
npm run start:dev
```

Terminal 2 - Frontend:
```bash
cd Front
npm run dev
```

La API estará disponible en `http://localhost:3000/api` y el frontend en `http://localhost:3001`.

## 📚 Documentación

- **Backend:** Consulta `Back/README.md` para documentación detallada de la API, endpoints y configuración
- **Frontend:** Consulta `Front/README.md` para información sobre la aplicación cliente, componentes y funcionalidades

### Documentación API (Swagger)
Una vez iniciado el backend, accede a la documentación interactiva en:
```
http://localhost:3000/api
```

## 🎯 Casos de Uso

### Ejemplo 1: Administrador creando una sucursal
1. Registro/Login como administrador
2. Acceso al dashboard de administración
3. Crear nueva sucursal con ubicación y datos
4. Asignar usuario vendedor a la sucursal
5. Agregar productos con stock inicial

### Ejemplo 2: Vendedor realizando una venta
1. Login como vendedor
2. Acceso al inventario de la sucursal
3. Agregar productos al carrito
4. Confirmar venta
5. El sistema actualiza automáticamente el stock

### Ejemplo 3: Gestión de suscripciones
1. Administrador selecciona plan de suscripción
2. Proceso de pago con Stripe
3. Activación automática de funcionalidades según el plan
4. Posibilidad de cambiar o cancelar plan

## 👥 Roles de Usuario

- **SuperAdmin:** Control total del sistema
- **Admin:** Gestión de sucursales y usuarios
- **Vendedor:** Gestión de ventas de su sucursal

## 🔒 Seguridad

- Autenticación JWT con tokens seguros
- Guards de autorización por roles
- Validación de datos con class-validator
- Protección de rutas sensibles
- Encriptación de contraseñas con bcrypt
- Variables de entorno para secretos

## 🚀 Despliegue

El proyecto está preparado para ser desplegado en:
- **Backend:** Render, Railway, AWS, etc.
- **Frontend:** Vercel, Netlify, etc.
- **Base de datos:** PostgreSQL en la nube (Neon, Supabase, etc.)

## 📬 Contacto

Si tienes preguntas o quieres colaborar:
- **Email:** proyectohenry6@gmail.com
- **GitHub:** [Proyecto-Henry](https://github.com/Proyecto-Henry)

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos como parte del Bootcamp Henry.

---

⭐ Si te gusta este proyecto, no olvides darle una estrella en GitHub!
