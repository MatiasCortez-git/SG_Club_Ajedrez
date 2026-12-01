# ♟️ Sistema de Gestión Integral para Club de Ajedrez & Asistente IA para Profesores

Proyecto Integrador / Práctica Profesional desarrollado como sistema de gestión institucional para un club de ajedrez, incorporando un asistente inteligente basado en Inteligencia Artificial y análisis táctico automatizado.

---

## 🚀 Tecnologías Utilizadas

### Backend
* **Java 17+ / Spring Boot 3.x**: Framework principal para la arquitectura REST API.
* **Spring Security & JWT**: Autenticación y control de acceso basado en roles (Admin, Profesor, Staff).
* **Spring Data JPA / PostgreSQL**: Gestión de persistencia y base de datos relacional.
* **Google Gemini API (Gemini 3.1 Flash-Lite)**: Generación de informes pedagógicos y planificación de clases temáticas.
* **Stockfish / Chesslib**: Motor táctico local para evaluación de partidas y validación de archivos PGN.

### Frontend
* **React**: Interfaz de usuario interactiva para la administración y el panel del profesor.
* **Bootstrap / SweetAlert2**: Estilos responsivos y alertas dinámicas de carga.

---

## 🧠 Características Principales

1. **Gestión Institucional**:
   * Administración de Alumnos, Profesores, Talleres y Cuotas sociales.
   * Control de pagos, inscripciones y validación de estados de cuenta.

2. **Asistente IA para Profesores**:
   * **Análisis de Partidas (PGN)**: Sube de 1 a 3 partidas de un alumno; el motor local (Stockfish) detecta errores críticos y la IA redacta un informe pedagógico detallado con el estilo de juego.
   * **Planificador de Clases**: A partir de una temática ingresada por el profesor, la IA extrae etiquetas tácticas y recupera automáticamente ejercicios aleatorios (Puzzles de Lichess) desde la base de datos local para armar una clase estructurada.
   * **Control de Límites**: Sistema de restricciones diarias para optimizar el uso de los endpoints de IA por usuario.

3. **Seguridad y Robustez**:
   * Manejo centralizado de excepciones (`@RestControllerAdvice`) para respuestas HTTP limpias y amigables (400, 404, 409, 429, 500).
   * Filtros personalizados para JSON Web Tokens (JWT) y configuración de CORS.

---
## ⚙️ Configuración y Ejecución Local 

Para poner en marcha el sistema completo en tu entorno local, seguí estos pasos detallados:

### 1. Clonar el repositorio
```bash
git clone https://gitea.fcyt.uader.edu.ar/alumnos_ti/SG-Club-Ajedrez.git
```

### 2. Requisitos previos y dependencias del IDE
* **Java 17 o superior** instalado.
* **Lombok habilitado**: El proyecto hace uso masivo de Lombok para reducir código repetitivo (Getters, Setters, Builders). Asegurate de tener activado el soporte para Lombok en tu entorno de desarrollo (`IntelliJ IDEA`, `Eclipse` o `STS`) habilitando la opción de *Annotation Processors* ("Enable annotation processing"). Si no lo habilitas, el compilador arrojará errores de símbolos no encontrados en las entidades y DTOs.
* **Base de Datos PostgreSQL**: Tener una instancia corriendo localmente con una base de datos llamada exactamente `club_ajedrez`.

### 3. Configuración de las Variables de Entorno (`.env`)
El proyecto utiliza un sistema seguro de variables de entorno mediante un archivo `.env` que se encuentra excluido del control de versiones. 

En la raíz del proyecto **backend**, vas a encontrar un archivo de ejemplo llamado `.env.example`. Duplícalo, rebrámbralo a `.env` y completalo con tus credenciales reales guiándote por esta estructura:

```env
# Configuración de Base de Datos
DB_NAME=club_ajedrez
DB_USER=postgres
DB_PASSWORD=tu_password_local
DB_PORT=5432

# Configuración de pgAdmin (Opcional)
PGADMIN_EMAIL=admin@ajedrez.com
PGADMIN_PASSWORD=tu_password_local
PGADMIN_PORT=8080

# Configuración de Correo SMTP (Gmail para notificaciones)
MAIL_USERNAME=tu_correo@gmail.com
MAIL_PASSWORD=tu_contraseña_de_aplicacion

# Configuración de IA (Google Gemini API)
GEMINI_API_KEY=tu_api_key_de_aistudio
```

*(Nota: En la carpeta `frontend/` también deberás contar con un archivo `.env` basado en su respectivo `.env.example` con la variable `VITE_API_URL=http://localhost:8081/api/v1`).*

### 4. Preparación de Puzles y Motor Táctico (Stockfish)
- **Archivo de Puzles**: El sistema incluye un mecanismo de carga inicial que lee los ejercicios tácticos desde un archivo CSV (`lichess_db_puzzle.csv`). Por políticas del servidor y el tamaño del archivo, no se incluye en el repositorio. Descargá el archivo de puzles desde [Lichess Database](https://database.lichess.org/#puzzles), descomprimilo si viene en formato `.zst` (`lichess_db_puzzle.csv.zst`) y dejá `lichess_db_puzzle.csv` en la ruta esperada antes de iniciar el backend por primera vez para que el servicio de importación (`DatabaseSeeder.java`) lo detecte automáticamente y pueble la base de datos.
- **Motor Stockfish**: El análisis táctico automatizado es impulsado localmente por el motor Stockfish (gestionado a través de `StockfishService.java`). El binario no se incluye en el repositorio; descargá e instalá la versión correspondiente a tu sistema operativo desde [Stockfish Download](https://stockfishchess.org/download/) y configurá su ruta antes de ejecutar el backend.

### 5. Primera Ejecución y Carga de Datos (Seed)
Para facilitar la prueba inicial y poblar la base de datos con los registros base necesarios, abrí el archivo `application.properties` en el backend y asegurate de que la siguiente línea esté configurada en `true` **exclusivamente para el primer arranque**:

```properties
app.db.seed=true
```

> ⚠️ **¡Atención muy importante!** 
> 1. El proceso de inicialización y carga masiva mediante el *seed* puede demorar unos minutos la primera vez que levantes la aplicación debido al procesamiento de los puzles.
> 2. **Una vez finalizada la carga inicial y antes de continuar usando el sistema, debes volver a configurar esta propiedad en `false`** (`app.db.seed=false`) para evitar que los datos se sobrescriban o dupliquen en cada reinicio del servidor.

### 6. Ejecución del Backend y Frontend

* **Para levantar el Backend:**
  * **Opción A (Terminal):** 
    ```bash
    mvn clean install
    mvn spring-boot:run
    ```
  * **Opción B (Eclipse):** Hacé clic derecho sobre el proyecto backend -> **Run As** -> **Spring Boot App**.
  
  El servidor correrá por defecto en el puerto `http://localhost:8081`.

* **Para levantar el Frontend:**
  ```bash
  cd frontend
  npm install
  npm run dev
  ```
  La interfaz web estará accesible en el puerto indicado por Vite (usualmente `http://localhost:5173`).
