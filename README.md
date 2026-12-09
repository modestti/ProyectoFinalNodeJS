# Proyecto Final – API REST de Productos

API REST desarrollada con **Node.js** y **Express** para administrar productos guardados en **Firebase Firestore**. Las rutas que modifican datos están protegidas con autenticación **JWT** (Bearer token).

Proyecto final del curso de Node.js de **Talento Tech**.

## Tecnologías

- Node.js (ES Modules)
- Express
- Firebase / Firestore
- JSON Web Token (jsonwebtoken)
- CORS
- body-parser
- dotenv

## Estructura del proyecto

```
proyecto-final/
├── index.js                          # Punto de entrada: configuración del servidor
├── package.json
├── .env                              # Variables de entorno (no se sube al repo)
└── src/
    ├── routes/
    │   ├── products.routes.js        # Rutas de productos
    │   └── auth.routes.js            # Ruta de login
    ├── controllers/
    │   ├── products.controllers.js   # Manejo de peticiones y respuestas
    │   └── auth.controller.js        # Validación de credenciales
    ├── services/
    │   └── products.services.js      # Lógica de negocio
    ├── models/
    │   └── products.models.js        # Acceso a Firestore
    ├── data/
    │   └── data.js                   # Conexión con Firebase
    ├── middlewares/
    │   └── authentication.js         # Verificación del token JWT
    └── utils/
        └── token-generator.js        # Generación del token JWT
```

El flujo de una petición es: **Ruta → Controlador → Servicio → Modelo → Firestore**.

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/modestti/ProyectoFinalNodeJS.git
   cd ProyectoFinalNodeJS
   ```

2. Instalar las dependencias:

   ```bash
   npm install
   ```

3. Crear un archivo `.env` en la raíz del proyecto con estas variables:

   ```env
   # Firebase (Configuración del proyecto > Tus apps > App web)
   apiKey=
   authDomain=
   storageBucket=
   appId=

   # Clave para firmar los tokens JWT
   JWT_SECRET_KEY=
   ```

4. Iniciar el servidor:

   ```bash
   npm run start
   ```

   El servidor queda disponible en `http://localhost:3000`.

## Base de datos

Los productos se guardan en la colección **`products`** de Firestore. Cada documento representa un producto, y el ID lo genera Firestore automáticamente.

## Autenticación

Para usar las rutas protegidas, primero hay que iniciar sesión y obtener un token.

### `POST /auth/login`

Body:

```json
{
  "email": "admin@gmail.com",
  "password": "123456"
}
```

Respuesta exitosa:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

El token dura **1 hora**. Se envía en el header `Authorization` de las rutas protegidas:

```
Authorization: Bearer <token>
```

## Endpoints de productos

| Método | Ruta | Descripción | Requiere token |
|--------|------|-------------|:--------------:|
| GET | `/api/products` | Devuelve todos los productos | No |
| GET | `/api/products?category=valor` | Filtra los productos por categoría | No |
| GET | `/api/products/:id` | Devuelve el producto con el ID indicado | No |
| POST | `/api/products/create` | Crea un nuevo producto con los datos del body | Sí |
| DELETE | `/api/products/:id` | Elimina el producto con el ID indicado | Sí |

### Ejemplo: crear un producto

```
POST /api/products/create
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "nombre": "Mouse inalámbrico",
  "precio": 15000,
  "categoria": "Periféricos"
}
```

Respuesta:

```json
{
  "message": "Creación de producto exitosa",
  "data": {
    "id": "aB12cD34eF56",
    "nombre": "Mouse inalámbrico",
    "precio": 15000,
    "categoria": "Periféricos"
  }
}
```

## Códigos de estado

| Código | Significado |
|--------|-------------|
| 200 | Petición exitosa |
| 400 | Faltan datos en la petición |
| 401 | No se envió el token, o las credenciales del login son incorrectas |
| 403 | El token es inválido o expiró |
| 404 | La ruta no existe, o no se encontró el producto |
| 500 | Error interno o falla del servicio de datos (Firestore) |
