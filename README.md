# Mi Negocio PRO — v1.2

MVP web con registro de usuarios, inicio de sesión y movimientos persistentes en Supabase.

## Qué incluye

- Registro con correo y contraseña, confirmación de correo, inicio y cierre de sesión.
- Recuperación de contraseña por correo.
- Guardado, edición, eliminación y lectura de movimientos en Supabase.
- Resumen diario, mensual y total (hora de Nicaragua y moneda C$).
- Acceso separado para cada usuario mediante Row Level Security (RLS).
- Proyecto Supabase configurado en el código con URL y clave publishable. Esta clave es pública; nunca uses una clave secreta en el frontend.
- La versión ya no lee ni escribe movimientos en localStorage. Si guardaste datos en la versión anterior, no se importan automáticamente y debes registrarlos de nuevo; no se borra el almacenamiento antiguo.

## 1. SQL (necesario antes de usar el programa)

1. Abre tu proyecto Mi Negocio PRO en Supabase y entra en SQL Editor.
2. Abre una consulta nueva.
3. Abre el archivo `supabase/schema.sql` de este proyecto en un editor, copia todo y pégalo en SQL Editor.
4. Pulsa Run. El script puede repetirse: conserva las tablas y sus datos, asegura RLS y concede acceso a movimientos solo al rol autenticado.
5. Comprueba que la ejecución termina sin errores.

**No concedas acceso al rol anon.** El proyecto se creó sin permisos automáticos para tablas nuevas y por eso el GRANT de este script es necesario.

## 2. Probar en Windows

Instala Node.js (versión 22 o superior recomendada). Abre la carpeta del proyecto descomprimido (la que contiene package.json). En la barra de dirección del Explorador de Windows escribe cmd y pulsa Enter.

```cmd
npm ci
npm run dev
```

Abre http://localhost:5173. Si Vite muestra otro puerto, usa la dirección que aparezca en la terminal.

## 3. Configurar el correo

En Supabase > Authentication > URL Configuration, configura Site URL con http://localhost:5173 y añade http://localhost:5173 como Redirect URL autorizada durante el desarrollo. Si usas otro puerto local, ajusta la URL. Al publicar, usa la URL HTTPS real de tu aplicación como Site URL y autoriza también esa URL como redirección.

Mantén habilitados el proveedor Email y la confirmación por correo. Para registros públicos y recuperación de contraseña, configura un proveedor SMTP propio; el correo de prueba predeterminado de Supabase tiene restricciones y puede no enviar a direcciones externas al equipo del proyecto.

## 4. Prueba de funcionamiento

1. Pulsa Regístrate y crea una cuenta de prueba.
2. Confirma el correo si es necesario y accede.
3. Registra una venta de C$140 y un gasto de C$60. El resumen del día debe mostrar una ganancia estimada de C$80.
4. Recarga la página: los movimientos deben seguir apareciendo.
5. Edita o elimina un movimiento y comprueba la actualización.
6. Cierra sesión y entra con una segunda cuenta de prueba: no debe aparecer ningún movimiento de la primera.
7. Prueba el enlace de recuperación de contraseña.

## 5. Actualizar GitHub

Tu repositorio es https://github.com/casian15/Mi-Negocio (según la conversación).
Sube el contenido de la carpeta `mi-negocio-pro` descomprimida, no el ZIP ni la carpeta exterior.

Si ya tienes una copia Git local, copia y reemplaza los archivos de este paquete en esa copia, manteniendo su carpeta .git. Luego ejecuta:

```cmd
git add .
git commit -m "Conectar autenticacion y movimientos con Supabase"
git push
```

Si prefieres GitHub web, abre el repositorio y utiliza Add file > Upload files, arrastrando los archivos y carpetas conservando la estructura. No subas `node_modules`, `dist` ni secretos.

## 6. Compilar

```cmd
npm run build
npm run preview
```

Para subir la web a un alojamiento estático, utiliza la carpeta dist generada. Configura allí la URL de redirección de autenticación descrita arriba. Para cambiar de proyecto Supabase, puedes copiar .env.example a .env.local y cambiar sus dos variables públicas antes de compilar.

## Estado y límites

La compilación de producción ha sido comprobada. También se verificó que la URL y clave pública responden a la API de Auth y que la lectura anónima de movimientos es rechazada. La prueba completa con las cuentas reales requiere ejecutar el SQL anterior y confirmar el correo. No se han modificado directamente el repositorio de GitHub ni el servidor Supabase. Los perfiles PRO, el pago, el PDF y la PWA todavía no están implementados. El flujo para compilar un APK beta en GitHub Actions está preparado; consulta README-ANDROID.md para generar y publicar la beta.

## Android

Sigue [README-ANDROID.md](README-ANDROID.md) para compilar el APK con GitHub Actions, configurar los enlaces de Supabase y descargarlo desde GitHub Releases.
