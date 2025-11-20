# Guía de Despliegue - AvaluoTech Platform

¡Felicidades! La plataforma AvaluoTech está lista para producción. A continuación se detallan los pasos para ejecutarla localmente y desplegarla en la nube.

## 1. Ejecución Local (Producción)

Para probar la versión optimizada de producción en tu máquina local:

1.  Asegúrate de haber construido el proyecto (ya realizado):
    ```bash
    npm run build
    ```
2.  Inicia el servidor de producción:
    ```bash
    npm run start
    ```
3.  Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## 2. Despliegue en Vercel (Recomendado)

Vercel es la plataforma nativa para Next.js y ofrece la mejor experiencia de despliegue.

### Requisitos Previos
- Una cuenta en [Vercel](https://vercel.com).
- El código subido a un repositorio Git (GitHub, GitLab, o Bitbucket).

### Pasos
1.  **Importar Proyecto**: En el dashboard de Vercel, haz clic en "Add New..." > "Project" e importa tu repositorio Git.
2.  **Configurar Variables de Entorno**:
    Copia las variables de tu archivo `.env` a la sección "Environment Variables" en Vercel.
    *   `DATABASE_URL`: Tu URL de conexión a PostgreSQL (asegúrate de que sea accesible desde internet, e.g., Neon, Supabase, AWS RDS).
    *   `NEXTAUTH_SECRET`: Genera uno nuevo seguro (`openssl rand -base64 32`).
    *   `NEXTAUTH_URL`: La URL de tu dominio en Vercel (e.g., `https://avaluotech.vercel.app`).
    *   `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`: Tus llaves de Stripe (modo Live para producción).
    *   `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`: Tus credenciales de Google OAuth (actualiza las URIs de redirección en Google Cloud Console).
    *   `NEXT_PUBLIC_GA_MEASUREMENT_ID`: Tu ID de Google Analytics 4.
3.  **Desplegar**: Haz clic en "Deploy". Vercel detectará automáticamente Next.js y construirá el proyecto.

## 3. Despliegue en VPS (Ubuntu/DigitalOcean/AWS)

Si prefieres un servidor propio:

1.  **Preparar el Servidor**: Instala Node.js 18+ y npm.
2.  **Clonar y Construir**:
    ```bash
    git clone <tu-repo>
    cd avaluotech_platform
    npm install
    npx prisma generate
    npm run build
    ```
3.  **Configurar Process Manager (PM2)**:
    ```bash
    npm install -g pm2
    pm2 start npm --name "avaluotech" -- start
    ```
4.  **Configurar Nginx**: Usa Nginx como proxy inverso para redirigir el tráfico del puerto 80/443 al 3000.

## Consideraciones Importantes

-   **Base de Datos**: Asegúrate de ejecutar `npx prisma db push` o `npx prisma migrate deploy` contra tu base de datos de producción antes de lanzar.
-   **Webhooks de Stripe**: Configura la URL del webhook en el dashboard de Stripe apuntando a `https://tu-dominio.com/api/stripe/webhook` y selecciona los eventos `checkout.session.completed` y `invoice.payment_succeeded`.
-   **Google OAuth**: Agrega tu dominio de producción a los "Orígenes autorizados de JavaScript" y "URI de redireccionamiento autorizados" en la consola de Google Cloud.

---
**Ubicación del Proyecto**: `c:\Users\Tony\Desktop\project-v107\avaluotech_platform`
