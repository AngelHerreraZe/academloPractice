# 🔐 Auth API — Node.js + Express + Sequelize

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?logo=sequelize&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

API REST de autenticación lista para escalar, desarrollada como proyecto de equipo en el bootcamp de **Academlo** (proyecto *Para Cuando*). Incluye registro, login con JWT, recuperación de contraseña por correo y el modelo de datos de una plataforma de solicitudes con pagos.

## ✨ Características

- Registro e inicio de sesión con **Passport JWT** y contraseñas cifradas con **bcrypt**.
- Recuperación de contraseña con token enviado por **Nodemailer**.
- Validación de entradas con **Joi**.
- Seguridad: **Helmet**, **CORS** y **express-rate-limit**.
- Manejo centralizado de errores.
- Migraciones, modelos y seeders con **Sequelize CLI** (usuarios, productos, solicitudes con fotos, documentos y pagos, clientes de Stripe).
- Contenedor **Docker** + `docker-compose` para la base de datos.

## 📡 Endpoints

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| POST | `/api/v1/auth/sign-up` | Crear cuenta |
| POST | `/api/v1/auth/login` | Iniciar sesión (devuelve JWT) |
| POST | `/api/v1/auth/forget-password` | Enviar correo de recuperación |
| POST | `/api/v1/auth/change-password/:token` | Cambiar contraseña con el token |

## 🗂️ Estructura

```text
controllers/   lógica de cada endpoint
services/      acceso a datos
routes/        definición de rutas
schemas/       validaciones Joi
libs/          bcrypt, passport, nodemailer
database/      config, migraciones, modelos y seeders
```

## 🚀 Cómo ejecutarlo

Requisitos: **Node 18+** y **PostgreSQL**.

```bash
cp .env.example .env          # completa las variables
npm install
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
npm run dev                   # o npm start
```

Con Docker (base de datos):

```bash
cp .env.db.docker.example .env.db.docker
docker compose up -d
```

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
