# FastAPI Google Auth Backend

[Spanish version](#spanish)

This project is a migration from a Flask backend to **FastAPI**, implementing robust authentication through JWT and Google OAuth. It's designed to be secure, fast, and easy to integrate with modern frontends like Next.js.

## 🚀 Features

- **FastAPI**: High performance and automatic data validation with Pydantic.
- **Google OAuth 2.0**: Complete integration with Google flow using `Authlib`.
- **JWT (JSON Web Tokens)**: Secure and stateless session management.
- **Code Exchange System**: Secure callback implementation that generates temporary codes for the frontend.
- **Rate Limiting**: Brute force protection using `slowapi`.
- **SQLAlchemy**: Database management with ORM models.
- **Pydantic Settings**: Professional configuration based on environment variables.

## 🛠️ Technologies

- FastAPI
- SQLAlchemy (SQLite by default)
- Authlib & HTTPX
- Bcrypt (Password Hashing)
- Python-Jose (JWT)
- SlowAPI (Rate Limiting)

## 📋 Prerequisites

- Python 3.10+
- Google Cloud Console credentials (Client ID and Client Secret)

## 🔧 Installation

1.  Clone the repository or navigate to the directory:

    ```bash
    cd c:\Users\user\Documents\fast-api-google
    ```

2.  Create a virtual environment and install dependencies:

    ```bash
    python -m venv venv
    .\venv\Scripts\activate  # On Windows
    pip install -r requirements.txt
    ```

3.  Configure environment variables in a `.env` file:
    ```env
    GOOGLE_CLIENT_ID=your_client_id
    GOOGLE_CLIENT_SECRET=your_client_secret
    SECRET_KEY=your_secret_key_for_sessions
    JWT_SECRET_KEY=your_secret_key_for_jwt
    DATABASE_URL=sqlite:///./app.db
    CORS_ORIGINS=http://localhost:3000
    ```

## 🚀 Running

To start the server in development mode:

```bash
uvicorn main:app --reload
```

The server will be available at `http://localhost:8000`. You can access the interactive documentation at:

- Swagger UI: `http://localhost:8000/docs`
- Redoc: `http://localhost:8000/redoc`

## 🛣️ Main Endpoints

### Traditional Authentication

- `POST /api/register`: Register new users.
- `POST /api/login`: Login with username/password.

### Google OAuth

- `GET /api/login/google`: Initiates Google flow.
- `GET /authorize/google`: Callback that processes Google's response.
- `POST /api/auth/google/exchange`: Exchanges temporary code for JWT token.

### Protected (Require Bearer Token)

- `GET /api/user/profile`: Returns current user profile.
- `GET /api/protected`: Test endpoint to verify authorization.
- `GET /api/stats`: Basic system statistics.

## 🛡️ Implemented Security

- **Hashing**: Direct use of `bcrypt` to avoid compatibility issues.
- **CORS**: Dynamically configured from `.env`.
- **CSRF**: Protected through `SessionMiddleware` in OAuth flow.
- **Rate Limit**: Request limitation on sensitive endpoints.

### 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Diego Ivan Perea Montealegre**

- GitHub: [@diegoperea20](https://github.com/diegoperea20)

---

Created by [Diego Ivan Perea Montealegre](https://github.com/diegoperea20)


------------

# Spanish


# FastAPI Google Auth Backend

Este proyecto es una migración de un backend de Flask a **FastAPI**, implementando autenticación robusta mediante JWT y Google OAuth. Está diseñado para ser seguro, rápido y fácil de integrar con frontends modernos como Next.js.

## 🚀 Características

-   **FastAPI**: Alto rendimiento y validación automática de datos con Pydantic.
-   **Google OAuth 2.0**: Integración completa con el flujo de Google usando `Authlib`.
-   **JWT (JSON Web Tokens)**: Gestión de sesiones segura y sin estado.
-   **Sistema de Intercambio de Códigos**: Implementación segura de callback que genera códigos temporales para el frontend.
-   **Rate Limiting**: Protección contra fuerza bruta usando `slowapi`.
-   **SQLAlchemy**: Gestión de base de datos con modelos ORM.
-   **Pydantic Settings**: Configuración profesional basada en variables de entorno.

## 🛠️ Tecnologías

-   FastAPI
-   SQLAlchemy (SQLite por defecto)
-   Authlib & HTTPX
-   Bcrypt (Hashing de contraseñas)
-   Python-Jose (JWT)
-   SlowAPI (Rate Limiting)

## 📋 Requisitos Previos

-   Python 3.10+
-   Credenciales de Google Cloud Console (Client ID y Client Secret)

## 🔧 Instalación

1.  Clona el repositorio o accede al directorio:
    ```bash
    cd c:\Users\user\Documents\fast-api-google
    ```

2.  Crea un entorno virtual e instálalo:
    ```bash
    python -m venv venv
    .\venv\Scripts\activate  # En Windows
    pip install -r requirements.txt
    ```

3.  Configura las variables de entorno en un archivo `.env`:
    ```env
    GOOGLE_CLIENT_ID=tu_client_id
    GOOGLE_CLIENT_SECRET=tu_client_secret
    SECRET_KEY=tu_secret_key_pro_sesiones
    JWT_SECRET_KEY=tu_secret_key_pro_jwt
    DATABASE_URL=sqlite:///./app.db
    CORS_ORIGINS=http://localhost:3000
    ```

## 🚀 Ejecución

Para iniciar el servidor en modo desarrollo:

```bash
uvicorn main:app --reload
```

El servidor estará disponible en `http://localhost:8000`. Puedes acceder a la documentación interactiva en:
-   Swagger UI: `http://localhost:8000/docs`
-   Redoc: `http://localhost:8000/redoc`

## 🛣️ Endpoints Principales

### Autenticación Tradicional
-   `POST /api/register`: Registro de nuevos usuarios.
-   `POST /api/login`: Inicio de sesión con username/password.

### Google OAuth
-   `GET /api/login/google`: Inicia el flujo de Google.
-   `GET /authorize/google`: Callback que procesa la respuesta de Google.
-   `POST /api/auth/google/exchange`: Intercambia el código temporal por un token JWT.

### Protegidos (Requieren Bearer Token)
-   `GET /api/user/profile`: Retorna el perfil del usuario actual.
-   `GET /api/protected`: Endpoint de prueba para verificar autorización.
-   `GET /api/stats`: Estadísticas básicas del sistema.

## 🛡️ Seguridad Implementada
-   **Hashing**: Uso directo de `bcrypt` para evitar problemas de compatibilidad.
-   **CORS**: Configurado dinámicamente desde el `.env`.
-   **CSRF**: Protegido mediante `SessionMiddleware` en el flujo OAuth.
-   **Rate Limit**: Limitación de peticiones en endpoints sensibles.

### 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Diego Ivan Perea Montealegre**

- GitHub: [@diegoperea20](https://github.com/diegoperea20)

---

Created by [Diego Ivan Perea Montealegre](https://github.com/diegoperea20)
