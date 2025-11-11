# Animación de Logo con React y Lottie

Este proyecto es una aplicación simple de React que muestra una animación de un logo utilizando la librería de Lottie.

## Creación de la Animación

La animación del logo utilizada en este proyecto se obtuvo directamente desde la plataforma de LottieFiles. El proceso para obtener una animación similar es el siguiente:

1.  **Visitar LottieFiles**: Accede al sitio web [LottieFiles.com](https://lottiefiles.com/).
2.  **Buscar una Animación**: Utiliza el buscador para encontrar animaciones. Puedes buscar por términos como "logo", "loading", o lo que necesites.
3.  **Seleccionar y Descargar**: Una vez que encuentres una animación de tu agrado, selecciónala.
4.  **Exportar como JSON**: Busca la opción de descarga y elige el formato **Lottie JSON (.json)**.
5.  **Integrar al Proyecto**: Guarda el archivo `.json` descargado en la carpeta `src/assets` de este proyecto para poder utilizarlo.

## Instalación

Para instalar las dependencias del proyecto, ejecuta el siguiente comando:

```bash
npm install
```

## Uso

### Desarrollo

Para correr la aplicación en modo de desarrollo, ejecuta el siguiente comando:

```bash
npm run dev
```

Esto iniciará un servidor de desarrollo en `http://localhost:5173`.

### Producción

Para construir la aplicación para producción, ejecuta el siguiente comando:

```bash
npm run build
```

Esto generará los archivos estáticos en la carpeta `dist`.

## Scripts Disponibles

En este proyecto, puedes ejecutar los siguientes scripts:

- `npm run dev`: Inicia la aplicación en modo de desarrollo.
- `npm run build`: Construye la aplicación para producción.
- `npm run lint`: Ejecuta ESLint para analizar el código.
- `npm run preview`: Sirve la versión de producción de la aplicación localmente.
