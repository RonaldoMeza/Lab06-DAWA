# sisemp

Este proyecto es una aplicación backend desarrollada con Node.js, Express y Mongoose, siguiendo una arquitectura MVC (Modelo-Vista-Controlador).

## Tecnologías Utilizadas

*   **Node.js**: Entorno de ejecución de JavaScript.
*   **Express**: Framework web para Node.js.
*   **Mongoose**: Modelado de objetos para MongoDB.
*   **Nodemon**: Utilidad para reiniciar automáticamente el servidor durante el desarrollo.
*   **Cors**: Middleware para habilitar Cross-Origin Resource Sharing.
*   **Dotenv**: Para cargar variables de entorno desde un archivo `.env`.
*   **Morgan**: Middleware para el registro de solicitudes HTTP.

## Estructura del Proyecto

El proyecto sigue una estructura modular para facilitar la organización y el mantenimiento:

*   `src/config`: Archivos de configuración.
*   `src/controllers`: Lógica de negocio y manejo de solicitudes.
*   `src/models`: Definición de esquemas y modelos de Mongoose.
*   `src/routes`: Definición de las rutas de la API.
*   `src/server.js`: Punto de entrada principal de la aplicación.

## Configuración del Entorno

Para levantar el proyecto, sigue los siguientes pasos:

### 1. Clonar el Repositorio

```bash
git clone https://github.com/RonaldoMeza/Lab06-DAWA.git
cd Lab06-DAWA
```

### 2. Instalar Dependencias

Una vez dentro del directorio del proyecto, instala todas las dependencias necesarias:

```bash
npm install
```

### 3. Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto, basándote en el archivo `.env.example`. Este archivo debe contener las siguientes variables:

```
MONGODB_URI="tu_uri_de_conexion_a_mongodb"
PORT="puerto_donde_se_ejecutara_la_aplicacion"
```

*   `MONGODB_URI`: La cadena de conexión a tu base de datos MongoDB.
*   `PORT`: El puerto en el que la aplicación escuchará las solicitudes (ej. `3000`).

## Levantar el Proyecto

### Modo Desarrollo

Para iniciar la aplicación en modo desarrollo con `nodemon` (que reiniciará automáticamente el servidor al detectar cambios):

```bash
npm run dev
```

El servidor se iniciará en el puerto especificado en tu archivo `.env` (por defecto, si no se especifica, podría ser `3000` o el que esté configurado internamente).

### Modo Producción (Ejemplo)

Aunque `package.json` no define un script de producción explícito, una forma común de iniciar la aplicación en producción sería:

```bash
node src/server.js
```