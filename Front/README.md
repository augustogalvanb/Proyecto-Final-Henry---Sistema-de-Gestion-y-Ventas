<p align="center">
  <img src="https://res.cloudinary.com/dtwxythux/image/upload/v1746139566/37da6594c977bf38c2aa11511ce359249c7fc531_kbk3m9.png" width="120" alt="Safestock logo" />
</p>

# SafeStock - Frontend (Next.js + React)

Aplicación web cliente del sistema de gestión y ventas **SafeStock**, construida con Next.js 15 y React 19.

## 📋 Descripción

Este es el frontend de SafeStock, una aplicación SaaS que proporciona una interfaz moderna, intuitiva y responsive para la gestión de tiendas, productos y ventas. La aplicación está optimizada para diferentes roles de usuario (SuperAdmin, Admin y Vendedor) y ofrece una experiencia fluida con animaciones, carga optimizada y manejo de estado eficiente.

## 🚀 Características Principales

### Funcionalidades por Rol

#### 👑 SuperAdmin
- Dashboard con control total del sistema
- Gestión de administradores
- Visualización de todas las sucursales y ventas
- Acceso a métricas globales del sistema

#### 👨‍💼 Administrador
- Dashboard personalizado con métricas de sus sucursales
- Creación y gestión de sucursales
- Administración de productos y stock por tienda
- Asignación de usuarios vendedores
- Gestión de suscripciones (planes, cambios, cancelaciones)
- Visualización de historial de ventas
- Carga de imágenes de perfil y tiendas

#### 🛒 Vendedor
- Acceso al inventario de su sucursal asignada
- Sistema de carrito para registrar ventas
- Búsqueda y filtrado de productos
- Consulta de historial de ventas
- Actualización automática de stock al vender

### Características Técnicas

- ✅ **Autenticación completa:** Login con credenciales y Google OAuth
- ✅ **Interfaz responsive:** Diseño mobile-first con TailwindCSS
- ✅ **Gestión de estado:** Zustand con persistencia en localStorage
- ✅ **Optimización de rendimiento:** Server Components, Image Optimization, Code Splitting
- ✅ **Sistema de pagos:** Integración con Stripe para suscripciones
- ✅ **Notificaciones:** Toast notifications con Sonner
- ✅ **Animaciones fluidas:** Framer Motion para transiciones
- ✅ **Validación de formularios:** React Hook Form con validaciones
- ✅ **Modo oscuro:** Soporte para tema claro/oscuro
- ✅ **SEO optimizado:** Metadata y Open Graph tags

## 🛠️ Stack Tecnológico

| Tecnología | Versión | Uso |
|------------|---------|-----|
| Next.js | 15.1.7 | Framework React con SSR/SSG |
| React | 19.0.0 | Biblioteca de interfaz de usuario |
| TypeScript | 5.x | Tipado estático y mejor DX |
| TailwindCSS | 3.4.1 | Framework de estilos utility-first |
| HeroUI | 2.7.8 | Componentes UI modernos |
| Zustand | 5.0.3 | Gestión de estado ligera |
| NextAuth.js | 4.24.11 | Autenticación y sesiones |
| Axios | 1.9.0 | Cliente HTTP para API calls |
| Framer Motion | 12.12.1 | Animaciones y transiciones |
| React Hook Form | 7.56.1 | Manejo de formularios |
| Stripe | 7.3.0 | Procesamiento de pagos |
| Sonner | 2.0.3 | Sistema de notificaciones |
| Lucide React | 0.503.0 | Iconos modernos |
| date-fns | 4.1.0 | Manejo de fechas |

## 📁 Estructura del Proyecto

```plaintext
Front/
├── public/                    # Archivos estáticos (imágenes, fuentes)
├── src/
│   ├── app/                   # App Router de Next.js 15
│   │   ├── admin/            # Dashboard de administrador
│   │   ├── auth/             # Páginas de autenticación
│   │   ├── chancePlan/       # Cambio de plan de suscripción
│   │   ├── sales/            # Gestión de ventas
│   │   ├── subscription/     # Gestión de suscripciones
│   │   ├── sucursal/[id]/    # Vista de sucursal individual
│   │   ├── sucursalAdmin/[id]/ # Administración de sucursal
│   │   ├── superAdmin/       # Dashboard de superadmin
│   │   ├── api/              # API Routes de Next.js
│   │   ├── layout.tsx        # Layout raíz de la aplicación
│   │   ├── page.tsx          # Página de inicio (landing)
│   │   └── globals.css       # Estilos globales
│   │
│   ├── components/           # Componentes reutilizables
│   │   ├── Admin.tsx         # Componente dashboard admin
│   │   ├── Auth.tsx          # Componente de autenticación
│   │   ├── AuthSuperAdmin.tsx # Auth de superadmin
│   │   ├── CanceledSubscription.tsx # Cancelación de suscripción
│   │   ├── Card.tsx          # Card de productos
│   │   ├── CartModal.tsx     # Modal del carrito de compras
│   │   ├── ChangePlan.tsx    # Cambio de plan
│   │   ├── ChatBot.tsx       # Asistente virtual
│   │   ├── CheckoutForm.tsx  # Formulario de pago Stripe
│   │   ├── HistorySale.tsx   # Historial de ventas
│   │   ├── Navbar.tsx        # Barra de navegación
│   │   ├── ProductModal.tsx  # Modal de productos
│   │   ├── ProductSearchBar.tsx # Búsqueda de productos
│   │   ├── ProfileUploader.tsx # Carga de imágenes
│   │   ├── Sucursal.tsx      # Vista de sucursal
│   │   ├── SucursalClientComponent.tsx # Cliente sucursal
│   │   ├── SuperAdmin.tsx    # Dashboard superadmin
│   │   ├── UserCard.tsx      # Tarjeta de usuario
│   │   ├── UserDataSummary.tsx # Resumen de datos
│   │   ├── protectedPages/   # HOCs para protección de rutas
│   │   └── styles/           # Estilos de componentes
│   │
│   ├── services/             # Servicios de API
│   │   ├── adminService.ts   # Servicios de admin
│   │   ├── authServices.ts   # Servicios de autenticación
│   │   └── config.ts         # Configuración de Axios
│   │
│   ├── store/                # Gestión de estado global
│   │   └── index.ts          # Store de Zustand
│   │
│   ├── interfaces/           # Interfaces TypeScript
│   ├── types/                # Tipos TypeScript
│   └── utils/                # Funciones utilitarias
│
├── .env.example              # Ejemplo de variables de entorno
├── next.config.ts            # Configuración de Next.js
├── tailwind.config.ts        # Configuración de TailwindCSS
├── tsconfig.json             # Configuración de TypeScript
└── package.json              # Dependencias del proyecto
```

## 📦 Instalación y Configuración

### Prerrequisitos

- Node.js v20 o superior
- npm o yarn
- Backend de SafeStock ejecutándose (ver `/Back/README.md`)

### Pasos de Instalación

1. **Instalar dependencias:**

```bash
cd Front
npm install
```

2. **Configurar variables de entorno:**

Crear un archivo `.env.local` en la raíz de la carpeta `Front`:

```env
# URL del backend
NEXT_PUBLIC_API_URL=http://localhost:3000

# NextAuth Configuration
NEXTAUTH_URL=http://localhost:3001
NEXTAUTH_SECRET=tu_secreto_super_seguro_aqui

# Google OAuth (opcional)
GOOGLE_CLIENT_ID=tu_google_client_id
GOOGLE_CLIENT_SECRET=tu_google_client_secret
```

**Nota:** El `NEXTAUTH_SECRET` puede generarse con:
```bash
openssl rand -base64 32
```

3. **Iniciar el servidor de desarrollo:**

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:3001` (si el puerto 3000 está ocupado por el backend).

4. **Compilar para producción:**

```bash
npm run build
npm start
```

## 🎨 Componentes Principales

### Componentes de Autenticación

- **Auth.tsx:** Formulario de login/registro con validaciones
- **AuthSuperAdmin.tsx:** Autenticación específica para superadmin
- Integración con Google OAuth
- Persistencia de sesión con NextAuth.js

### Componentes de Gestión

- **Admin.tsx:** Dashboard completo del administrador con:
  - Resumen de sucursales y productos
  - Estadísticas de ventas
  - Acceso rápido a funcionalidades

- **Sucursal.tsx / SucursalClientComponent.tsx:** Gestión de sucursales con:
  - Visualización de inventario
  - Carrito de ventas
  - Búsqueda de productos
  - Historial de ventas

- **SuperAdmin.tsx:** Panel de control del superadministrador

### Componentes de Suscripción

- **CheckoutForm.tsx:** Integración con Stripe Elements
- **ChangePlan.tsx:** Cambio entre planes de suscripción
- **CanceledSubscription.tsx:** Gestión de cancelaciones

### Componentes UI

- **Card.tsx:** Tarjetas de productos con información y acciones
- **CartModal.tsx:** Modal del carrito con resumen de compra
- **ProductModal.tsx:** Modal para crear/editar productos
- **HistorySale.tsx:** Tabla con historial completo de ventas
- **ChatBot.tsx:** Asistente virtual para ayuda al usuario
- **Navbar.tsx:** Navegación responsive con menú de usuario

## 🔄 Gestión de Estado

El proyecto utiliza **Zustand** con persistencia en `localStorage`:

```typescript
// Store principal
interface ISafeStockStore {
  userData: UserData | null;          // Datos del usuario autenticado
  sucursales: Sucursal[];             // Lista de sucursales
  dataUser: any | null;               // Datos adicionales del usuario
  dataSuperAdmin: any | null;         // Datos del superadmin
  subscription: Subscription | null;  // Información de suscripción
  isHydrated: boolean;                // Estado de hidratación

  // Acciones
  setUserData: (data: UserData) => void;
  setSucursales: (sucursales: Sucursal[]) => void;
  setSubscription: (subscription: Subscription) => void;
  clearUserData: () => void;
  // ... más acciones
}
```

## 🎯 Rutas Principales

| Ruta | Descripción | Rol Requerido |
|------|-------------|---------------|
| `/` | Landing page | Público |
| `/auth` | Login/Registro | Público |
| `/admin` | Dashboard administrador | Admin |
| `/superAdmin` | Dashboard superadmin | SuperAdmin |
| `/sucursal/[id]` | Vista de sucursal para vendedor | Vendedor |
| `/sucursalAdmin/[id]` | Gestión de sucursal | Admin |
| `/sales/store/[id]` | Ventas de una tienda | Admin/Vendedor |
| `/subscription` | Gestión de suscripción | Admin |
| `/chancePlan` | Cambio de plan | Admin |

## 🔐 Autenticación y Protección de Rutas

El proyecto implementa protección de rutas basada en roles:

```typescript
// Ejemplo de protección de ruta
import { ProtectedRoute } from '@/components/protectedPages';

export default function AdminPage() {
  return (
    <ProtectedRoute allowedRoles={['admin']}>
      <AdminDashboard />
    </ProtectedRoute>
  );
}
```

## 🎨 Estilos y Temas

- **TailwindCSS:** Framework principal de estilos
- **HeroUI:** Componentes UI pre-diseñados y personalizables
- **Modo Oscuro:** Configurado en `tailwind.config.ts`
- **Paleta de Colores:**
  - Primary: `#3066BE` (Azul SafeStock)
  - Secondary: `#3c3744` (Gris oscuro)
  - Esquema de colores personalizado en variables CSS

## 🔧 Scripts Disponibles

```bash
# Desarrollo
npm run dev          # Inicia servidor de desarrollo

# Producción
npm run build        # Compila para producción
npm start            # Inicia servidor de producción

# Linting
npm run lint         # Ejecuta ESLint
```

## 📱 Responsive Design

La aplicación está optimizada para:
- 📱 Mobile (320px+)
- 💻 Tablet (768px+)
- 🖥️ Desktop (1024px+)
- 🖥️ Large Desktop (1440px+)

Utiliza breakpoints de TailwindCSS: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`

## ⚡ Optimizaciones

### Performance
- Server Components por defecto
- Image Optimization con `next/image`
- Code Splitting automático
- Font Optimization con `next/font`
- Lazy loading de componentes pesados

### SEO
- Metadata dinámica por página
- Open Graph tags
- Sitemap automático
- Robots.txt configurado

### Experiencia de Usuario
- Loading states con Suspense
- Error boundaries personalizados
- Notificaciones toast informativas
- Animaciones suaves con Framer Motion

## 🐛 Debugging

Para depurar la aplicación:

1. Abrir DevTools del navegador
2. La store de Zustand tiene integración con Redux DevTools
3. Logs de servidor en la terminal donde corre `npm run dev`

## 🚀 Deployment

### Vercel (Recomendado)

1. Conectar el repositorio con Vercel
2. Configurar variables de entorno en el dashboard
3. Deploy automático en cada push a `main`

### Otras Plataformas

La aplicación puede desplegarse en cualquier plataforma que soporte Next.js:
- Netlify
- AWS Amplify
- Railway
- Render

## 🤝 Contribuciones

Este proyecto es parte de un portfolio educativo. Si encuentras bugs o tienes sugerencias:

1. Abre un issue en GitHub
2. Describe el problema o sugerencia
3. Si es posible, proporciona capturas de pantalla

## 📞 Contacto

- **Email:** proyectohenry6@gmail.com
- **GitHub:** [Proyecto-Henry](https://github.com/Proyecto-Henry)

## 📝 Notas para Desarrolladores

### Convenciones de Código
- Componentes en PascalCase
- Hooks personalizados con prefijo `use`
- Servicios en camelCase
- Constantes en UPPER_SNAKE_CASE

### Buenas Prácticas
- Siempre tipar props de componentes con TypeScript
- Usar Server Components cuando sea posible
- Manejar estados de carga y error
- Validar datos del formulario antes de enviar

---

**Proyecto Final - Bootcamp Henry**
Desarrollado con ❤️ por el equipo de SafeStock
