# Roots & Beans

Roots & Beans es una tienda web de café de especialidad y té orgánico, con productos seleccionados directamente de sus proveedores. La aplicación permite consultar el catálogo, gestionar un carrito de compras, preparar consultas de contacto y administrar los productos mediante un acceso restringido.

El proyecto fue desarrollado para la asignatura **Desarrollo Fullstack II (DSY1104) — Duoc UC**. Integra un frontend React con un backend Spring Boot mediante una API REST y utiliza SQLite para la persistencia de los productos.

## Funcionalidades

- **Inicio:** presentación de la tienda y acceso al catálogo.
- **Productos:** listado dinámico de productos con nombre, imagen y precio en pesos chilenos (CLP).
- **Carrito:** incorporación y eliminación de unidades, cálculo del total y almacenamiento local mediante `localStorage`.
- **Contacto:** formulario con validaciones en JavaScript que prepara un correo mediante `mailto:`.
- **Administración:** inicio y cierre de sesión, creación, consulta, edición y eliminación de productos (CRUD), incluyendo carga de imágenes.
- **Interfaz responsiva:** adaptación a diferentes tamaños de pantalla mediante React-Bootstrap y CSS.

## Tecnologías utilizadas

| Frontend | Backend |
| --- | --- |
| HTML5, CSS y JavaScript | Java 21 |
| React 19 | Spring Boot 4.0.5 |
| Vite | Maven |
| React Router DOM | Spring Data JPA |
| React-Bootstrap y Bootstrap 5 | Lombok |
| Axios | Spring Security |
| Jest y jsdom | SQLite |

El control de versiones se realiza mediante Git y GitHub. El frontend y el backend se mantienen en un mismo repositorio (monorepositorio).

## Estructura del proyecto

```text
roots-and-beans/
├── public/                 # Imágenes y recursos multimedia
├── src/
│   ├── components/         # Admin, Cart, ContactForm y ProductCard
│   ├── lib/                # Carrito, formato de precios y validaciones
│   ├── App.jsx             # Rutas, estados y vistas principales
│   ├── api.js              # Configuración de Axios y manejo de errores
│   ├── main.jsx            # Punto de entrada de React
│   ├── style.css           # Estilos de la aplicación
│   └── main/
│       ├── java/cl/rootsandbeans/
│       │   ├── config/     # Configuración de seguridad
│       │   ├── controller/ # Controladores REST
│       │   ├── model/      # Entidad JPA Product
│       │   ├── repository/ # Acceso a datos
│       │   ├── service/    # Lógica de negocio
│       │   └── RootsAndBeansApplication.java
│       └── resources/
│           └── application.properties
├── test/                   # Pruebas unitarias Jest y configuración inicial
├── roots-and-beans.db      # Base de datos SQLite
├── package.json            # Dependencias y comandos del frontend
├── package-lock.json
├── pom.xml                 # Dependencias y configuración Maven
├── vite.config.js          # Configuración de Vite y proxy al backend
└── jest.config.cjs         # Configuración de Jest
```

## Requisitos previos

- Java JDK 21.
- Apache Maven 3.6.3 o superior.
- Node.js 22 (recomendado) y npm.
- Git.

## Instalación y ejecución

Clonar el repositorio de GitHub mediante su URL de clonación o descargar y descomprimir el proyecto. Todos los comandos siguientes deben ejecutarse desde la carpeta raíz que contiene `pom.xml` y `package.json`.

### 1. Ejecutar el backend

Abrir una terminal y ejecutar:

```bash
mvn spring-boot:run
```

También es posible abrir el proyecto Maven en IntelliJ IDEA, configurar JDK 21 y ejecutar la clase `RootsAndBeansApplication.java`.

El servidor Spring Boot estará disponible en `http://localhost:8080`. Mantenerlo en ejecución mientras se utiliza el frontend.

### 2. Ejecutar el frontend

Abrir una segunda terminal en la raíz del proyecto e instalar las dependencias:

```bash
npm install
```

Iniciar el servidor de desarrollo:

```bash
npm run dev
```

Abrir la dirección que indique Vite, normalmente <http://localhost:5173>.

El proxy configurado en `vite.config.js` redirige las solicitudes `/api` y `/uploads` al backend en el puerto 8080.

## Arquitectura e integración REST

El frontend utiliza una arquitectura SPA con React Router DOM y administra el estado mediante `useState` y `useEffect`. Axios centraliza la comunicación HTTP con el backend en `src/api.js`.

El backend se organiza en capas de controlador, servicio y repositorio. La entidad `Product` se mapea a la tabla `products` mediante Spring Data JPA. Lombok reduce el código repetitivo de la entidad y de las clases que reciben dependencias.

### Endpoints

| Método | Ruta | Descripción | Acceso |
| --- | --- | --- | --- |
| GET | `/api/products` | Consultar productos | Público |
| POST | `/api/products` | Crear producto | Administrador |
| PUT | `/api/products/{id}` | Actualizar producto | Administrador |
| DELETE | `/api/products/{id}` | Eliminar producto | Administrador |
| GET | `/api/csrf` | Obtener token CSRF | Público |
| GET | `/api/session` | Consultar sesión autenticada | Administrador |
| POST | `/api/login` | Iniciar sesión | Público |
| POST | `/api/logout` | Cerrar sesión | Sesión autenticada |

Las solicitudes de creación y actualización utilizan `multipart/form-data`: la parte `product` contiene los datos JSON del producto y la parte `image` contiene el archivo de imagen. La imagen es obligatoria al crear un producto y opcional al editarlo si ya existe una imagen.

## Base de datos

SQLite utiliza el archivo `roots-and-beans.db`, ubicado en la raíz del proyecto. La conexión se configura en `src/main/resources/application.properties` y Hibernate actualiza el esquema mediante `spring.jpa.hibernate.ddl-auto=update`.

La tabla `products` almacena el identificador, nombre, precio y ruta de imagen de cada producto. Las imágenes nuevas se guardan en la carpeta `uploads/`, creada por el backend cuando es necesaria. Para conservar los productos e imágenes cargados, mantener tanto la base de datos como dicha carpeta.

## Autenticación y validaciones

El módulo administrativo está disponible en `/admin` y también se puede abrir mediante el enlace Administrador del pie de página. Para iniciar sesión se utiliza la contraseña del administrador configurada en el backend. Las credenciales no se incluyen en este documento.

Spring Security restringe las operaciones administrativas mediante el rol `ADMIN`, utiliza BCrypt para codificar la contraseña y protege las solicitudes de modificación mediante CSRF. El frontend consulta la sesión y obtiene el token CSRF mediante Axios antes de enviar solicitudes que modifican datos.

Los formularios de contacto y productos cuentan con validaciones JavaScript y mensajes de error. El backend complementa la validación de productos mediante Jakarta Validation y comprueba los tipos de imagen admitidos.

## Pruebas unitarias

Las pruebas se encuentran en `test/store.spec.jsx` y utilizan Jest, jsdom, `jest.mock()` y aserciones con `expect()` para verificar componentes, navegación, renderizado, lógica del carrito y validaciones del formulario de contacto.

Ejecutar las pruebas:

```bash
npm test
```

Generar un reporte de cobertura actualizado:

```bash
npm test -- --coverage
```

El reporte se genera en la carpeta `coverage/`. Las pruebas que simulan Axios mediante mocks pueden ejecutarse sin iniciar Spring Boot.

## Compilación del frontend

Para generar una compilación del frontend:

```bash
npm run build
```

Los archivos compilados se generan en `dist/`.
