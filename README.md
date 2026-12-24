<p align="center"><a href="#español">Español</a> · <a href="#english">English</a></p>

<a id="español"></a>

# Mis notas · Notes App Full Stack

<p align="center">
  <strong>Aplicación de notas personales con cuentas de usuario y API REST protegida</strong><br>
  Cada persona se registra, inicia sesión y administra solo sus propias notas.
</p>

<p align="center">
  <a href="https://lat-web-notes-full-client.vercel.app"><img alt="Demo en vivo" src="https://img.shields.io/badge/Demo-Ver%20en%20vivo-2563eb?style=for-the-badge"></a>
  <a href="https://lat-web-notes-full-server.vercel.app/health"><img alt="Estado de la API" src="https://img.shields.io/badge/API-Estado-16a34a?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React%2018-20232a?logo=react&logoColor=61dafb">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646cff?logo=vite&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js%2020%2B-339933?logo=nodedotjs&logoColor=white">
  <img alt="Express 5" src="https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47a248?logo=mongodb&logoColor=white">
  <img alt="JWT" src="https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white">
</p>

> Proyecto del capítulo de **seguridad del back end y despliegue** del programa de Desarrollo Web de TripleTen.

![Pantalla de inicio de sesión de Mis notas](docs/screenshots/inicio-sesion-1280.png)

## 🔗 Demo

| Parte | Dirección |
| --- | --- |
| Front end (Vercel) | **https://lat-web-notes-full-client.vercel.app** |
| API (Vercel) | **https://lat-web-notes-full-server.vercel.app** · estado: [`/health`](https://lat-web-notes-full-server.vercel.app/health) |

## ✨ Funcionalidad

- **Registro** e **inicio de sesión** con correo y contraseña.
- La API entrega un **JWT** que el front end guarda en `localStorage` (`auth-token`) y envía en cada petición protegida.
- **Rutas protegidas** en React: la página de notas solo se abre con sesión; quien ya inició sesión no vuelve a ver los formularios de acceso.
- **Notas propias:** ver la lista (de la más reciente a la más antigua), crear una nota con título y texto, y borrarla.
- Mensajes de estado como «Cargando...», «Todavía no tienes notas.» y errores del servidor.
- Página 404 para rutas inexistentes.

## 🔐 Seguridad del back end

- Contraseñas con hash de **bcrypt**; nunca se guardan en texto plano.
- **Autenticación con JWT** mediante un middleware que valida el token en `/auth/me` y en todas las rutas de notas.
- **Autorización por dueño:** cada nota guarda a su dueño; intentar borrar una nota ajena responde `403`.
- **Límite de peticiones** con `express-rate-limit`: máximo 10 intentos de inicio de sesión cada 15 minutos y 20 registros por hora desde la misma dirección.
- **Validación en el registro:** `email` y `password` deben ser texto y la contraseña debe tener al menos 8 caracteres.
- Endpoint `GET /health` para comprobar el estado del servidor.
- `trust proxy` activado para que el limitador vea la IP real detrás de Vercel, y `maxPoolSize` limitado en la conexión a MongoDB.

## 🧰 Tecnologías

| Área | Herramientas |
| --- | --- |
| Front end | React 18, TypeScript, Vite, React Router, Context API (`AuthContext`), hook de validación de formularios |
| Back end | Node.js, Express 5, TypeScript, MongoDB con Mongoose, bcrypt, jsonwebtoken, express-rate-limit, cors, dotenv |
| Calidad | ESLint, Prettier · pruebas de verificación por lección (`tests/`) |
| Despliegue | Vercel (front end y API) |

## 🔌 API

| Método | Ruta | Requiere token | Descripción |
| --- | --- | --- | --- |
| `GET` | `/health` | No | Estado del servidor |
| `POST` | `/auth/register` | No | Crea una cuenta |
| `POST` | `/auth/login` | No | Inicia sesión y devuelve un token |
| `GET` | `/auth/me` | Sí | Devuelve los datos de la cuenta actual |
| `GET` | `/notes` | Sí | Lista tus notas, de la más reciente a la más antigua |
| `POST` | `/notes` | Sí | Crea una nota a tu nombre |
| `DELETE` | `/notes/:id` | Sí | Borra una nota tuya; una ajena responde 403 |

Todas las respuestas tienen la misma forma:

```json
{ "success": true, "data": {}, "error": null }
```

## 🗂️ Estructura

```
client/    front end de React con Vite
server/    API de Express con TypeScript y Mongoose
tests/     pruebas de verificación de cada lección
```

## 🚀 Cómo ejecutarlo en local

Requisitos: Node.js 20 o superior y MongoDB corriendo en tu máquina.

```bash
git clone https://github.com/KAMUIXTREME/lat-web-notes-full.git
cd lat-web-notes-full
npm run install:all
cp server/.env.example server/.env
```

Abre `server/.env` y reemplaza `JWT_SECRET` por un valor propio:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'));"
```

```bash
npm run dev:server   # back end en http://localhost:3000
npm run dev:client   # front end en http://localhost:5173
```

Si Vite usa otro puerto, ajusta `CLIENT_ORIGIN` en `server/.env`. Variables: `MONGO_URI`, `PORT`, `JWT_SECRET` y `CLIENT_ORIGIN` en el servidor; `VITE_API_URL` en el cliente.

Pruebas de verificación (con el servidor en ejecución):

```bash
npm run test:02
npm run test:03
npm run test:04
npm run test:05 -- https://lat-web-notes-full-server.vercel.app
```

## 🧠 Lo que construí y aprendí

- Endurecer una API con **límites de peticiones**, validación de entradas y un endpoint de salud.
- Preparar el **despliegue en Vercel**: reescritura de rutas del front end (`vercel.json`), proxy de confianza y tamaño del grupo de conexiones a MongoDB.
- Entender cómo se conectan **autenticación (JWT)**, **autorización por dueño** y el front end con rutas protegidas.

> Nota de autoría: el proyecto parte del código base de TripleTen, que ya incluía la autenticación, la autorización y el front end. Mi trabajo se centró en la seguridad del back end y en el despliegue.

## 👤 Autor

**Carlos Mauricio Navarrete Magaña** · Junior Full-Stack Developer · Uruapan, Michoacán, México
[GitHub](https://github.com/KAMUIXTREME) · [Correo](mailto:kamuixtreme@gmail.com)

<br>

---

<a id="english"></a>

# My Notes · Full-Stack Notes App

<p align="center">
  <strong>Personal notes application with user accounts and a protected REST API</strong><br>
  Each person signs up, logs in and manages only their own notes.
</p>

<p align="center">
  <a href="https://lat-web-notes-full-client.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/Demo-Live%20demo-2563eb?style=for-the-badge"></a>
  <a href="https://lat-web-notes-full-server.vercel.app/health"><img alt="API status" src="https://img.shields.io/badge/API-Status-16a34a?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React%2018-20232a?logo=react&logoColor=61dafb">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646cff?logo=vite&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js%2020%2B-339933?logo=nodedotjs&logoColor=white">
  <img alt="Express 5" src="https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47a248?logo=mongodb&logoColor=white">
  <img alt="JWT" src="https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white">
</p>

> Project from the **back-end security and deployment** chapter of the TripleTen Web Development program.

![Login screen of My Notes](docs/screenshots/inicio-sesion-1280.png)

## 🔗 Demo

| Part | Address |
| --- | --- |
| Front end (Vercel) | **https://lat-web-notes-full-client.vercel.app** |
| API (Vercel) | **https://lat-web-notes-full-server.vercel.app** · status: [`/health`](https://lat-web-notes-full-server.vercel.app/health) |

## ✨ Features

- **Sign-up** and **login** with email and password.
- The API issues a **JWT** that the front end stores in `localStorage` (`auth-token`) and sends with every protected request.
- **Protected routes** in React: the notes page only opens with a session; users who are already logged in don't see the login forms again.
- **Own notes:** view the list (newest first), create a note with a title and text, and delete it.
- Status messages such as "Cargando...", "Todavía no tienes notas." and server errors.
- 404 page for unknown routes.

## 🔐 Back-end security

- Passwords hashed with **bcrypt**; never stored in plain text.
- **JWT authentication** through a middleware that validates the token on `/auth/me` and on every notes route.
- **Owner-based authorization:** each note stores its owner; trying to delete someone else's note returns `403`.
- **Rate limiting** with `express-rate-limit`: at most 10 login attempts every 15 minutes and 20 sign-ups per hour from the same address.
- **Sign-up validation:** `email` and `password` must be strings, and the password must be at least 8 characters long.
- `GET /health` endpoint to check the server status.
- `trust proxy` enabled so the limiter sees the real IP behind Vercel, and a limited `maxPoolSize` for the MongoDB connection.

## 🧰 Tech stack

| Area | Tools |
| --- | --- |
| Front end | React 18, TypeScript, Vite, React Router, Context API (`AuthContext`), form validation hook |
| Back end | Node.js, Express 5, TypeScript, MongoDB with Mongoose, bcrypt, jsonwebtoken, express-rate-limit, cors, dotenv |
| Quality | ESLint, Prettier · verification tests per lesson (`tests/`) |
| Deployment | Vercel (front end and API) |

## 🔌 API

| Method | Route | Requires token | Description |
| --- | --- | --- | --- |
| `GET` | `/health` | No | Server status |
| `POST` | `/auth/register` | No | Creates an account |
| `POST` | `/auth/login` | No | Logs in and returns a token |
| `GET` | `/auth/me` | Yes | Returns the current account data |
| `GET` | `/notes` | Yes | Lists your notes, newest first |
| `POST` | `/notes` | Yes | Creates a note under your name |
| `DELETE` | `/notes/:id` | Yes | Deletes one of your notes; someone else's returns 403 |

All responses have the same shape:

```json
{ "success": true, "data": {}, "error": null }
```

## 🗂️ Structure

```
client/    React front end with Vite
server/    Express API with TypeScript and Mongoose
tests/     verification tests for each lesson
```

## 🚀 Running locally

Requirements: Node.js 20 or newer and MongoDB running on your machine.

```bash
git clone https://github.com/KAMUIXTREME/lat-web-notes-full.git
cd lat-web-notes-full
npm run install:all
cp server/.env.example server/.env
```

Open `server/.env` and replace `JWT_SECRET` with your own value:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'));"
```

```bash
npm run dev:server   # back end at http://localhost:3000
npm run dev:client   # front end at http://localhost:5173
```

If Vite uses another port, adjust `CLIENT_ORIGIN` in `server/.env`. Variables: `MONGO_URI`, `PORT`, `JWT_SECRET` and `CLIENT_ORIGIN` on the server; `VITE_API_URL` on the client.

Verification tests (with the server running):

```bash
npm run test:02
npm run test:03
npm run test:04
npm run test:05 -- https://lat-web-notes-full-server.vercel.app
```

## 🧠 What I built and learned

- Hardening an API with **rate limiting**, input validation and a health endpoint.
- Preparing the **Vercel deployment**: front-end route rewrites (`vercel.json`), trusted proxy and MongoDB connection pool size.
- Understanding how **authentication (JWT)**, **owner-based authorization** and the front end with protected routes fit together.

> Authorship note: the project starts from the TripleTen starter code, which already included authentication, authorization and the front end. My work focused on back-end security and deployment.

## 👤 Author

**Carlos Mauricio Navarrete Magaña** · Junior Full-Stack Developer · Uruapan, Michoacán, Mexico
[GitHub](https://github.com/KAMUIXTREME) · [Email](mailto:kamuixtreme@gmail.com)

<p align="center"><a href="#español">Español</a> · <a href="#english">English</a></p>
