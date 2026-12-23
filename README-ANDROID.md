# Mi Negocio PRO — APK desde GitHub

El proyecto conserva su versión web y añade una aplicación Android con Capacitor 8. GitHub Actions compila un APK de prueba en sus servidores, sin Android Studio en tu PC.

## 1. Actualizar GitHub (solo una vez)

Descomprime el ZIP. En tu repositorio https://github.com/casian15/Mi-Negocio entra en **Add file > Upload files** y arrastra el contenido completo de la carpeta mi-negocio-pro (no el ZIP y no la carpeta exterior). Deben conservarse las carpetas, incluyendo la carpeta .github con el archivo de automatización.

Verifica en la raíz:

```text
.github/
  workflows/
    android.yml
scripts/
  configure-android.mjs
src/
  components/
  lib/
    native-auth.ts
  main.tsx
  App.tsx
supabase/
  schema.sql
capacitor.config.ts
package.json
package-lock.json
index.html
```

No subas node_modules, dist o android. El proyecto Android se genera desde cero en cada ejecución. No subas claves secretas ni contraseñas.

Si GitHub no sube la carpeta .github al arrastrarla, crea el archivo mediante **Add file > Create new file** con el nombre exacto `.github/workflows/android.yml` y copia su contenido del ZIP. Guarda los cambios en la rama principal (main). La opción Run workflow solo aparece si el archivo está en la rama predeterminada.

## 2. Configurar Supabase

Si todavía no lo hiciste, ejecuta el archivo completo `supabase/schema.sql` en SQL Editor. Conserva los datos existentes y aplica los permisos y RLS para usuarios autenticados.

En tu proyecto Supabase, ve a **Authentication > URL Configuration > Redirect URLs > Add URL**. Agrega exactamente:

```text
com.casian15.minegociopro://auth/callback
```

Conserva las redirecciones web que ya tengas. No reemplaces tu Site URL web por este enlace de Android.

Para registrar cuentas y recuperar contraseñas desde la app Android, el proveedor Email debe estar activo, con confirmación de correo y envío de correo configurados. El proveedor SMTP predeterminado de Supabase tiene restricciones; para usuarios externos utiliza un SMTP propio. Abre los enlaces de correo en el mismo teléfono donde solicitaste el registro o la recuperación, ya que se usa PKCE.

## 3. Generar el APK

1. Entra a https://github.com/casian15/Mi-Negocio/actions.
2. Selecciona **Generar APK Android** del menú izquierdo.
3. Pulsa **Run workflow**.
4. Selecciona la rama main, deja marcada **Publicar APK de prueba en GitHub Releases** y confirma **Run workflow**.
5. Espera a que las dos tareas de GitHub terminen en verde. Si ya se inició una compilación automática al subir archivos, puedes esperar a que finalice antes de ejecutar esta opción.

Hay dos formas de obtener el archivo:
- En **Actions > ejecución > Artifacts**, descarga Mi-Negocio-PRO-Android, descomprime el archivo ZIP y extrae Mi-Negocio-PRO-beta.apk.
- En https://github.com/casian15/Mi-Negocio/releases, abre la versión preliminar Android más reciente y descarga el archivo Mi-Negocio-PRO-beta.apk en Assets. La publicación solo se crea al ejecutar manualmente el flujo con la casilla marcada y si tienes permiso para crear releases.

Los repositorios públicos permiten compartir el enlace de Releases con otras personas. En un repositorio privado solo podrán acceder las personas con permisos correspondientes.

## 4. Instalar en el celular

Descarga el APK en Chrome desde tu GitHub, abre el archivo descargado y confirma la instalación de esta fuente de confianza. Android puede solicitar autorización para instalar desde el navegador. Instala únicamente el APK generado por tu propio repositorio y vuelve a desactivar esa autorización después de probarlo. No desactives Play Protect ni otras protecciones.

Prueba: inicia sesión con una cuenta válida, registra una venta y un gasto y verifica que los datos siguen al cerrar y volver a abrir la aplicación. Prueba también registro y recuperación de contraseña desde el mismo teléfono.

## 5. Limitación de la beta

Esta versión usa la firma de depuración automática que Gradle genera en el runner. No es una versión comercial. Una futura compilación puede tener otra firma, por lo que quizá debas desinstalar la beta antes de instalar una nueva. Los movimientos guardados en Supabase no se borran por desinstalar el APK; deberás volver a iniciar sesión. No uses datos reales hasta probar el acceso de dos cuentas y el aislamiento RLS.

Antes de distribución comercial, es necesario usar una clave de firma de producción privada y estable, completar pagos y verificar el flujo de correo real en Android. Las suscripciones PRO aún no están implementadas.

## 6. Comprobaciones locales (opcional)

Node.js 22 o superior:
```cmd
npm ci
npm run build
npm run dev
```

Se comprobó la compilación web y la generación/sincronización del proyecto nativo de Capacitor. La compilación Gradle del APK y las pruebas en un dispositivo Android todavía deben realizarse en GitHub Actions y el celular, respectivamente.
