# Guía para Entrevista Técnica - SafeStock

## Presentación General del Proyecto

"SafeStock es una aplicación web SaaS que desarrollé como proyecto final del Bootcamp Henry. Es un sistema integral de gestión de ventas e inventario pensado para negocios con múltiples sucursales. El proyecto está completamente desarrollado en TypeScript, tanto en el backend como en el frontend, lo cual nos dio type-safety en toda la aplicación."

**Stack Principal:**
- **Backend:** NestJS con PostgreSQL y TypeORM
- **Frontend:** Next.js 15 con React 19
- **Gestión de Estado:** Zustand con persistencia en localStorage
- **Estilos:** TailwindCSS con HeroUI

---

## 🏗️ Arquitectura del Proyecto

### Decisión de Arquitectura Monorepo

"El proyecto está estructurado como un monorepo con dos aplicaciones separadas: una carpeta `Back/` para el backend y `Front/` para el frontend. Esta estructura facilita el desarrollo local y mantiene una clara separación de responsabilidades."

### Sistema de Roles

"Implementamos un sistema de roles jerárquico con tres niveles:"

1. **SuperAdmin:** Control total del sistema, puede gestionar administradores
2. **Admin:** Gestiona sus propias sucursales, productos y usuarios vendedores
3. **User (Vendedor):** Acceso limitado a su sucursal para registrar ventas

"Esta separación de roles nos permitió crear dashboards específicos para cada tipo de usuario y proteger rutas tanto en el backend con guards como en el frontend con componentes de protección."

---

## 🔧 Backend - Aspectos Técnicos Destacables

### 1. Arquitectura Modular de NestJS

"El backend está estructurado siguiendo el patrón de arquitectura modular de NestJS. Tenemos módulos separados para cada entidad del dominio:"

```
/modules
  /auth          → Autenticación y registro
  /admins        → Gestión de administradores
  /users         → Gestión de vendedores
  /stores        → Gestión de sucursales
  /products      → Gestión de productos
  /sales         → Gestión de ventas
  /subscriptions → Sistema de suscripciones con Stripe
```

**Archivo relevante:** `Back/src/modules/` contiene toda la lógica de negocio organizada.

---

### 2. Sistema de Autenticación Robusto

**Archivo:** `Back/src/modules/auth/auth.service.ts`

"Implementé un sistema de autenticación flexible que soporta múltiples tipos de usuarios. Una de las cosas que me gustó de esta implementación es que utilicé un enfoque en cascada para verificar credenciales:"

```typescript
// En auth.service.ts líneas 122-151
const loginChecks = [
  { searchUser: () => this.superAdminService.getSuperAdminByEmail(email), role: Role.SUPER_ADMIN },
  { searchUser: () => this.adminsService.getAdminByEmail(email), role: Role.ADMIN },
  { searchUser: () => this.usersService.getUserByEmail(email), role: Role.USER },
];

for (const check of loginChecks) {
  const userFound = await check.searchUser();
  if (userFound) {
    user = userFound;
    role = check.role;
    break;
  }
}
```

"Este enfoque me permite tener un solo endpoint de login para todos los roles, lo que simplifica la experiencia del usuario."

**Características adicionales:**
- Login con credenciales + JWT
- Autenticación con Google OAuth (`signinGoogle` en línea 421)
- Verificación de email con Nodemailer
- Hashing de contraseñas con bcrypt (línea 229)
- Validación de estado de suscripción en el login (líneas 186-203)

---

### 3. Sistema de Ventas con Transacciones

**Archivo:** `Back/src/modules/sales/sales.repository.ts`

"Una de las funcionalidades más críticas es el sistema de ventas. Implementé transacciones de base de datos para asegurar la integridad de los datos, especialmente cuando se elimina una venta."

**Función clave:** `disableSale()` (línea 165-204)

```typescript
async disableSale(sale_id: string) {
  const queryRunner = this.salesRepository.manager.connection.createQueryRunner();
  await queryRunner.connect();
  await queryRunner.startTransaction();

  try {
    // 1. Buscar la venta con sus detalles
    const sale = await queryRunner.manager.findOne(Sale, {
      where: { id: sale_id, is_active: true },
      relations: { sale_details: { product: true } },
    });

    // 2. Restaurar el stock de cada producto
    for (const detail of sale.sale_details) {
      const product = detail.product;
      product.stock += detail.quantity;  // Devolver el stock
      await queryRunner.manager.save(Product, product);
    }

    // 3. Marcar la venta como inactiva
    sale.is_active = false;
    await queryRunner.manager.save(Sale, sale);

    await queryRunner.commitTransaction();
    return { message: 'Venta eliminada y stock restaurado' };
  } catch (error) {
    await queryRunner.rollbackTransaction();
    throw error;
  } finally {
    await queryRunner.release();
  }
}
```

"Lo importante aquí es que utilizamos `QueryRunner` de TypeORM para manejar transacciones. Si algo falla al restaurar el stock, todo el proceso se revierte automáticamente. Esto es fundamental porque no podemos tener inconsistencias en el inventario."

**Flujo de una venta:**
1. `registerSale()` (línea 56): Calcula el total, crea la venta, actualiza el stock
2. Actualización de stock en tiempo real (línea 103-109)
3. Capacidad de revertir ventas erróneas con `disableSale()`

---

### 4. Sistema de Suscripciones con Stripe

**Archivo:** `Back/src/modules/subscriptions/subscriptions.service.ts`

"Integré Stripe para manejar las suscripciones de los administradores. El sistema tiene diferentes planes que limitan la cantidad de sucursales que puede crear un admin:"

**Planes disponibles:**
- **Trial:** 1 sucursal gratuita para probar
- **1 Store:** $25/mes - 1 sucursal
- **2 Stores:** $40/mes - 2 sucursales
- **4 Stores:** $70/mes - 4 sucursales

**Lógica de validación:** `Back/src/modules/auth/auth.service.ts` líneas 296-364

"Antes de permitir la creación de una nueva sucursal, validamos el plan actual del administrador:"

```typescript
async buildStore(userStore: SignUpAuthDto, req: Request) {
  // Revisar el tipo de plan en la suscripción del administrador
  const subscription = await this.subscriptionRepository.findOne({
    where: { admin: { id: req.user.id } },
  });

  // Verificar si el admin tiene una suscripción de prueba
  if (subscription.status === 'trial') {
    const storeCount = await this.storesRepository.count({
      where: { admin: { id: req.user.id }, status: true },
    });

    if (storeCount >= 1) {
      throw new BadRequestException(
        'Los administradores con suscripción de prueba solo pueden tener una tienda'
      );
    }
  }
  // ... validaciones similares para otros planes
}
```

"Esta validación del lado del servidor asegura que los usuarios no puedan crear más sucursales de las que permite su plan."

---

### 5. Guards y Protección de Rutas

**Archivo:** `Back/src/guards/auth.guard.ts`

"Implementé un guard de autenticación que protege todas las rutas sensibles:"

```typescript
async canActivate(context: ExecutionContext): Promise<boolean> {
  const request: Request = context.switchToHttp().getRequest();
  const token = this.extractTokenFromHeader(request);

  if (!token) {
    throw new UnauthorizedException('Credenciales de autenticación no fueron enviadas');
  }

  try {
    const payload = await this.jwtService.verifyAsync(token, {
      secret: this.configService.get<string>('JWT_SECRET'),
    });
    request['user'] = payload;  // Adjuntamos el usuario al request
  } catch(error) {
    throw new UnauthorizedException('Para registrar una tienda primero inicie sesión');
  }
  return true;
}
```

"El guard extrae el token JWT del header Authorization, lo verifica, y adjunta la información del usuario al request. Esto nos permite acceder a `req.user` en cualquier controlador protegido."

---

### 6. Entidades y Relaciones

**Archivo:** `Back/src/entities/Sale.entity.ts`

"El modelo de datos está diseñado con relaciones claras entre entidades:"

**Relaciones principales:**
- `Admin` → tiene muchas `Stores` y una `Subscription`
- `Store` → tiene un `User` (vendedor) y muchos `Products` y `Sales`
- `Sale` → tiene muchos `Sale_Detail` (patrón de detalle de venta)
- `Sale_Detail` → conecta `Sale` con `Product` y almacena cantidad

"Usamos TypeORM con `cascade: true` en las relaciones para facilitar las operaciones en cascada, como cuando creamos una venta con sus detalles."

---

### 7. Integración con Servicios Externos

**Cloudinary:** `Back/src/modules/files/files.controller.ts`
- Subida de imágenes de perfil de admins
- Subida de imágenes de sucursales
- Optimización automática de imágenes

**Nodemailer:** `Back/src/common/nodemailer.service.ts`
- Envío de emails de verificación en el registro
- Notificaciones a usuarios cuando son creados

**Stripe:** `Back/src/modules/subscriptions/subscriptions.repository.ts`
- Creación de suscripciones
- Manejo de webhooks para actualizaciones automáticas
- Cambio y cancelación de planes

---

## 💻 Frontend - Aspectos Técnicos Destacables

### 1. Next.js 15 con App Router

"Utilicé Next.js 15 con el nuevo App Router, que nos permite usar Server Components por defecto y tener una estructura de rutas basada en archivos."

**Estructura de rutas principales:**
```
/app
  /admin              → Dashboard del administrador
  /superAdmin         → Dashboard del superadmin
  /sucursal/[id]      → Vista de sucursal para vendedores
  /sucursalAdmin/[id] → Gestión de sucursal para admins
  /sales/store/[id]   → Historial de ventas
  /subscription       → Gestión de suscripciones
  /auth               → Login/Registro
```

---

### 2. Gestión de Estado con Zustand

**Archivo:** `Front/src/store/index.ts`

"Elegí Zustand sobre Redux porque es mucho más ligero y simple. Implementé persistencia en localStorage para mantener la sesión del usuario:"

```typescript
const useUserDataStore = create<ISafeStockStore>()(
  devtools(
    persist(
      (set) => ({
        sucursales: [],
        userData: null,
        subscription: null,
        dataUser: null,
        dataSuperAdmin: null,
        isHydrated: false,

        setUserData: (data) => set({ userData: data }),
        setSucursales: (sucursales) => set({ sucursales }),
        setSubscription: (subscription) => set({ subscription }),
        clearUserData: () => set({
          userData: null,
          sucursales: [],
          subscription: null
        }),
      }),
      {
        name: "safeStock-store",
        storage: createJSONStorage(() => localStorage),
        onRehydrateStorage: () => (state) => {
          if (state) {
            state.setHydrated(true);
          }
        },
      }
    )
  )
);
```

**Ventajas de este enfoque:**
- Persistencia automática de sesión
- Estado global accesible desde cualquier componente
- Flag `isHydrated` para evitar problemas de hidratación SSR
- Integración con Redux DevTools para debugging

---

### 3. Componente de Gestión de Sucursal

**Archivo:** `Front/src/components/SucursalClientComponent.tsx`

"Este es uno de los componentes más complejos del frontend. Permite a los administradores gestionar productos de una sucursal:"

**Funcionalidades implementadas:**
- **Lista de productos** con loading states (línea 38-57)
- **Creación de productos** con modal (línea 114-137)
- **Eliminación de productos** con confirmación (línea 139-159)
- **Eliminación de sucursal completa** con modal de confirmación (línea 65-89)
- **Navegación a ventas** de la sucursal

```typescript
// Ejemplo: Crear producto
const handleCreate = async () => {
  setIsCreating(true);
  const nuevoProducto: IProduct = {
    name: form.nombre,
    price: parseFloat(form.precio),
    stock: parseInt(form.stock),
    store_id: sucursal.id,
    admin_id: userData?.user.id,
  };

  try {
    const creado = await handleCreateProduct(nuevoProducto);
    setProductos((prev) => [...prev, creado]);  // Actualización optimista
    setForm({ nombre: "", precio: "", stock: "" });
    setShowModal(false);
    toast.success("Producto creado exitosamente");
  } catch (err) {
    toast.error((err as Error).message);
  } finally {
    setIsCreating(false);
  }
};
```

"Usé `sonner` para las notificaciones toast, que proporciona feedback inmediato al usuario sobre el resultado de sus acciones."

---

### 4. Dashboard del Administrador

**Archivo:** `Front/src/components/Admin.tsx`

"El dashboard del admin es la página principal después del login. Aquí centralicé toda la información relevante:"

**Características:**
- **Fetch de sucursales** del administrador (línea 27-44)
- **Fetch de suscripción actual** (línea 46-60)
- **Grid responsive** de sucursales con TailwindCSS (línea 109-138)
- **Componente de carga de foto de perfil** con Cloudinary
- **Card para agregar nueva sucursal** (línea 130-136)

```typescript
async function getStoresByAdmin(admin_id: string, token: string) {
  const res = await fetch(`${apiUrl}/stores/admin/${admin_id}`, {
    headers: {
      Authorization: `Bearer ${token}`,  // Autenticación con JWT
    },
  });

  if (!res.ok) {
    const errorData = await res.json();
    throw new Error(errorData.message);
  }

  const data = await res.json();
  return Array.isArray(data) ? data : [data];
}
```

"Incluí manejo de errores robusto en todas las llamadas a la API, mostrando mensajes claros al usuario cuando algo falla."

---

### 5. Sistema de Protección de Rutas

**Archivo:** `Front/src/components/protectedPages/`

"Implementé HOCs (Higher-Order Components) para proteger rutas según el rol del usuario. Por ejemplo, solo los admins pueden acceder a `/admin` y solo los vendedores a `/sucursal/[id]`."

**Ejemplo de uso:**
```typescript
import { ProtectedRoute } from '@/components/protectedPages';

export default function AdminPage() {
  return (
    <ProtectedRoute allowedRoles={['admin']}>
      <AdminDashboard />
    </ProtectedRoute>
  );
}
```

"Si un usuario intenta acceder a una ruta no permitida, lo redirigimos automáticamente a su dashboard correspondiente."

---

### 6. Integración con Stripe en el Frontend

**Archivo:** `Front/src/components/CheckoutForm.tsx`

"Integré Stripe Elements para procesar pagos de forma segura. El componente maneja el flujo completo de pago:"

1. Usuario selecciona un plan
2. Ingresa datos de tarjeta en el formulario de Stripe
3. Se crea la suscripción en el backend
4. Se redirige al usuario a su dashboard con la suscripción activa

"Usé `@stripe/react-stripe-js` que proporciona componentes pre-construidos y seguros para manejar datos sensibles de tarjetas."

---

## 🔍 Puntos Destacables para Mencionar

### 1. Type Safety End-to-End

"Todo el proyecto está escrito en TypeScript, lo que nos da type-safety desde el frontend hasta el backend. Esto reduce significativamente los bugs en producción."

### 2. Manejo de Transacciones

"La implementación de transacciones en la eliminación de ventas demuestra comprensión de conceptos avanzados de bases de datos y la importancia de mantener integridad referencial."

### 3. Validación en Múltiples Capas

"Implementé validación tanto en el frontend (formularios con React Hook Form) como en el backend (class-validator de NestJS), siguiendo el principio de 'nunca confiar en el cliente'."

### 4. Diseño Responsive

"Toda la interfaz está diseñada con un enfoque mobile-first usando TailwindCSS, asegurando que funcione bien en cualquier dispositivo."

### 5. Optimización de Performance

- Uso de Server Components en Next.js 15
- Code splitting automático
- Lazy loading de componentes pesados
- Optimización de imágenes con `next/image`

### 6. Seguridad

- Hashing de contraseñas con bcrypt
- Tokens JWT con expiración
- Guards en todas las rutas sensibles
- Validación de roles en cada endpoint
- Protección contra inyección SQL con TypeORM

---

## 📊 Métricas del Proyecto

**Backend:**
- 12 módulos principales
- 9 entidades de base de datos
- ~50 endpoints RESTful documentados con Swagger
- Arquitectura modular siguiendo principios SOLID

**Frontend:**
- 20+ componentes reutilizables
- 11 rutas principales
- Sistema de roles con 3 niveles
- Gestión de estado centralizada con Zustand

---

## 🎯 Desafíos Técnicos Resueltos

### Desafío 1: Restauración de Stock en Ventas Eliminadas

"El mayor desafío fue implementar la lógica de restauración de stock cuando se elimina una venta. Necesitaba asegurar que si algo fallaba, ni el stock ni la venta se modificaran parcialmente."

**Solución:** Implementé transacciones de base de datos con `QueryRunner` de TypeORM.

### Desafío 2: Múltiples Roles con un Solo Endpoint de Login

"Necesitaba un sistema de autenticación que soportara tres tipos de usuarios diferentes (SuperAdmin, Admin, User) sin tener que crear endpoints separados."

**Solución:** Implementé un sistema de verificación en cascada que verifica cada tabla secuencialmente.

### Desafío 3: Validación de Planes de Suscripción

"Los administradores no pueden crear más sucursales de las permitidas por su plan. Esto requería validación en tiempo real antes de crear una nueva tienda."

**Solución:** Implementé validación del lado del servidor que consulta el plan actual y cuenta las sucursales activas antes de permitir la creación.

### Desafío 4: Hidratación de Estado en Next.js SSR

"Al usar Zustand con persistencia en localStorage, enfrenté problemas de hidratación porque el servidor no tiene acceso a localStorage."

**Solución:** Implementé un flag `isHydrated` que solo se activa después de que el cliente se monta, evitando mismatches entre servidor y cliente.

---

## 💡 Mejoras Futuras (Si te preguntan)

"Si tuviera más tiempo, implementaría:"

1. **Testing automatizado:** Jest y Supertest para el backend, React Testing Library para el frontend
2. **Dashboard con métricas:** Gráficos de ventas con Chart.js o Recharts
3. **Sistema de notificaciones en tiempo real:** WebSockets para alertas de stock bajo
4. **Reportes exportables:** Generación de PDFs con resúmenes de ventas
5. **Multi-tenancy mejorado:** Separación de bases de datos por administrador para mayor escalabilidad
6. **Caché con Redis:** Para optimizar consultas frecuentes
7. **CI/CD:** Pipeline automatizado con GitHub Actions

---

## 🎤 Cierre de Presentación

"Este proyecto me permitió aplicar conocimientos de desarrollo full-stack en un caso de uso real. Aprendí mucho sobre arquitectura de software, manejo de transacciones, integración con APIs externas como Stripe y Cloudinary, y cómo construir una aplicación SaaS escalable desde cero. Estoy particularmente orgulloso de la implementación del sistema de ventas con transacciones y del sistema de roles que permite diferentes niveles de acceso."

---

## 📝 Notas Finales

**Repositorio:** https://github.com/augustogalvanb/Proyecto-Final-Henry---Sistema-de-Gestion-y-Ventas

**Documentación API (Swagger):** `http://localhost:3000/api` (cuando el backend está corriendo)

**Demo:** Si tienes el proyecto desplegado, menciona la URL aquí.

---

## Preguntas Comunes y Respuestas

### "¿Por qué elegiste NestJS en lugar de Express?"

"NestJS ofrece una arquitectura más estructurada y escalable. Su sistema de módulos, decoradores y dependency injection facilita el mantenimiento y testing. Además, viene con TypeScript por defecto y tiene excelente soporte para TypeORM y Swagger."

### "¿Por qué Zustand y no Redux?"

"Zustand es mucho más ligero y simple que Redux. Para este proyecto no necesitábamos la complejidad de Redux Toolkit. Zustand nos da lo necesario: estado global, persistencia, y middleware de devtools, con una API más simple."

### "¿Cómo manejas la seguridad?"

"Implementé múltiples capas de seguridad: hashing de contraseñas con bcrypt, autenticación JWT, guards en todas las rutas sensibles, validación de roles, y uso de TypeORM que previene inyección SQL. Además, las variables sensibles están en archivos .env que no se suben al repositorio."

### "¿El proyecto está en producción?"

"El proyecto está preparado para producción. Tiene variables de entorno configurables, manejo de errores robusto, y está optimizado para deployment en plataformas como Vercel (frontend) y Render o Railway (backend)."

---

**¡Éxito en tu entrevista!** 🚀
