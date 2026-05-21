
## 📚 Documentación Técnica del Proyecto

En este apartado se detalla la arquitectura, decisiones técnicas y la organización del código fuente, con el fin de centralizar toda la información técnica del TFG.

### 1. Enlaces del Proyecto
- 🎥 **Vídeo demostrativo:** [...](#)
- 🎨 **Prototipado Figma (Alta fidelidad):** [https://www.figma.com/design/4xVWYSYxyKAUJlOHHK5fcw/Loop?node-id=3-9&t=UFnEw1DuXAVv3m7P-0](#)
- 🚀 **Aplicación Desplegada:** [https://loop-tfg.vercel.app/](#)

---

### 2. Librerías y Tecnologías Usadas

#### Tecnologías Frontend
- **Next.js (App Router):** Framework principal de React para la creación de interfaces optimizadas, SSR (Server-Side Rendering) y enrutamiento en la aplicación.
- **React 19:** Biblioteca base para el desarrollo de la interfaz de usuario.
- **Tailwind CSS v4:** Framework de CSS utilizado para maquetar la aplicación rápidamente mediante utilidades, permitiendo un diseño responsive y personalizado sin escribir CSS desde cero.
- **Shadcn UI / Radix UI:** Colección de componentes accesibles y reutilizables. Permite tener una UI consistente (modales, botones, menús desplegables) manteniendo el control total del código.
- **React Query (@tanstack/react-query):** Utilizado exhaustivamente para el *data fetching* (obtención de datos), manejo de caché, paginación infinita (*infinite scroll*) en feeds, y sincronización del estado entre servidor y cliente.
- **React Hook Form & Zod:** Combinación utilizada para la validación de formularios en el lado del cliente (login, registro, creación de posts, etc.), asegurando tipado estricto y excelente UX al mostrar errores.

#### Tecnologías Backend
- **NestJS 11:** Framework de Node.js estructurado y escalable, que utiliza TypeScript y arquitectura modular (controladores, servicios, módulos).
- **Prisma ORM:** Actúa como capa de acceso a datos, ofreciendo un cliente auto-generado y fuertemente tipado para interactuar con PostgreSQL, previniendo errores en las consultas SQL.
- **PostgreSQL & Supabase:** Motor de base de datos relacional para el almacenamiento de toda la información (usuarios, posts, comentarios, likes, etc.). Supabase se usa además para el *connection pooling*.
- **Passport & JWT:** Se ha implementado `@nestjs/passport` junto con estrategias JWT, Local y OAuth (Google/GitHub) para gestionar la seguridad, la emisión de tokens y protección de rutas privadas.
- **Resend & React Email:** Integrado para el envío de correos transaccionales (por ejemplo, recuperación de contraseñas), renderizando plantillas de correo directamente con React.
- **Inngest:** Herramienta utilizada para la gestión de colas de tareas y trabajos en segundo plano (background jobs) de manera fiable.

---

### 3. Escalabilidad y Reusabilidad

Se ha diseñado el proyecto buscando siempre no repetir código (DRY) y permitiendo que la aplicación crezca sin que el código se vuelva inmanejable:
- **Hooks Reutilizables para Fetching:** Se ha abstraído la lógica de obtención de datos mediante *custom hooks* (por ejemplo, usando React Query para obtener posts, seguidores, likes). Esto permite que si necesitamos un listado de posts en una nueva vista, simplemente invocamos el hook sin reescribir la lógica ni los estados de carga/error.
- **Componentes UI (Shadcn):** Los componentes base como botones, inputs y avatares son completamente reutilizables y cuentan con diferentes "variantes" de estilo mediante `class-variance-authority` (CVA). Cambiar un color primario o el diseño de un botón afecta a toda la aplicación unificando el estilo.
- **Variables de Entorno Centralizadas:** Se hace uso de ficheros `.env` tanto en backend como en frontend para definir puertos, URLs de APIs, claves secretas y cadenas de conexión. Si el día de mañana el backend cambia de dominio, solo se modifica un fichero sin tocar el código.
- **Servicios Modulares (Backend):** En el backend de NestJS cada dominio (auth, user, post, like, comentarios) tiene su propio módulo, servicio y controlador, inyectando dependencias. Esto permite separar responsabilidades de manera muy clara.

---

### 4. Arquitectura de Ficheros

La estructura de carpetas sigue un patrón basado en el "Feature-Driven Development" (desarrollo orientado a características) en el frontend y Arquitectura Modular en el backend.

#### Frontend
```text
frontend/
├── app/          # Enrutador principal de Next.js (App Router), layout, páginas de error.
├── components/   # Componentes globales de UI (Shadcn) y layouts compartidos.
├── features/     # Agrupación por dominios (auth, home, perfil, posts, search, etc.). 
│                 # Cada carpeta contiene sus propios componentes, hooks y lógica.
├── lib/          # Configuración de librerías externas (ej. utilidades compartidas).
├── utils/        # Funciones helpers compartidas en todo el cliente.
└── types/        # Declaraciones y tipos de TypeScript globales.
```

#### Backend
```text
backend/
├── src/
│   ├── modules/  # Módulos de NestJS (admin, auth, post, user, prisma, supabase, etc.).
│   │             # Cada módulo tiene su .controller.ts y .service.ts
│   ├── common/   # Decoradores, Guards (protección de rutas), e Interceptores.
│   ├── config/   # Configuraciones globales de entorno.
│   ├── lib/      # Integraciones de servicios de terceros (ej. Inngest).
│   └── emails/   # Componentes de React Email para plantillas.
├── prisma/       # Esquema de base de datos (schema.prisma) y migraciones.
```

---

### 5. Funcionalidades a Reseñar

- **Fetching de Datos y Paginación Infinita (Frontend + Backend):**
  La aplicación cuenta con listados extensos (feeds de posts, seguidores, likes). Desde el **Backend**, los endpoints están preparados para paginación basada en cursores o offsets. En el **Frontend**, se utiliza el hook `useInfiniteQuery` de React Query, combinado con observadores de intersección (Intersection Observer), lo que permite que se carguen nuevos datos automáticamente a medida que el usuario hace scroll, mejorando el rendimiento enormemente.
  
- **Autenticación Completa (Frontend + Backend):**
  El flujo de login está gestionado con JWT. El **Backend** valida credenciales o tokens OAuth (Google/GitHub) y devuelve un `access_token` JWT. El **Frontend** almacena y utiliza este token de forma segura, incluyéndolo en las cabeceras (`Authorization: Bearer <token>`) a través de los helpers de API. Las rutas protegidas del backend (`@UseGuards(JwtAuthGuard)`) rechazan peticiones sin token y el frontend redirige al usuario al Login.

- **Gestión del Estado Local/Servidor:**
  A pesar de que existen múltiples vistas, no fue necesario implementar Redux. React Query gestiona el estado asíncrono y la caché de peticiones. Por ejemplo, si el usuario da "Like" a un post, se lanza una mutación al backend y la caché local de React Query se actualiza al vuelo, viéndose reflejado instantáneamente en toda la interfaz (UI Optimista) sin necesidad de un complejo árbol de estado global.

---

### 6. Bitácora del Proyecto

> *[Nota: Redactar aquí brevemente el proceso de desarrollo, metodología usada (ej: Scrum, Kanban, uso de Jira/Trello), las incidencias más complejas que has solucionado y cómo has adaptado los plazos]*

---

### 7. Mejoras y Propuestas a Futuro

- Sistema de mensajería privada (chat) en tiempo real mediante WebSockets (Socket.io).
- Notificaciones push en navegador usando Service Workers.
- Mejora del sistema de búsqueda implementando *Full-Text Search* en la base de datos.
- Funcionalidad de "Grupos" o "Comunidades" específicas dentro de Loop.

---

### 8. Bibliografía

- **Next.js:** [https://nextjs.org/docs](https://nextjs.org/docs)
- **React Query:** [https://tanstack.com/query/latest/docs/react/overview](https://tanstack.com/query/latest/docs/react/overview)
- **Shadcn UI:** [https://ui.shadcn.com/](https://ui.shadcn.com/)
- **NestJS:** [https://docs.nestjs.com/](https://docs.nestjs.com/)
- **Prisma ORM:** [https://www.prisma.io/docs/](https://www.prisma.io/docs/)
- **Tailwind CSS:** [https://tailwindcss.com/docs](https://tailwindcss.com/docs)
