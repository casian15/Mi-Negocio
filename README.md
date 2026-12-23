# Mi Negocio PRO

MVP inicial para registrar ventas y gastos y calcular una ganancia estimada.

## Incluido
- Interfaz responsive para web y móvil.
- Registro de ventas y gastos.
- Resumen diario y mensual.
- Historial y eliminación de movimientos.
- Persistencia temporal local mediante localStorage.
- Esquema SQL de Supabase con Row Level Security.
- Plantilla de variables de entorno.

**Limitación:** esta primera versión es un prototipo local. Todavía no incluye cuentas de usuario, sincronización en la nube ni cobros de suscripción. No uses datos financieros reales hasta completar esas etapas.

## Requisitos
Node.js 20 o superior y npm.

## Ejecutar
```bash
npm install
npm run dev
```

## Compilar
```bash
npm run build
```

## Preparar Supabase
1. Crea un proyecto en Supabase.
2. Ejecuta `supabase/schema.sql` desde SQL Editor.
3. Copia `.env.example` como `.env.local`.
4. Completa `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.
5. Reinicia Vite.

Nunca expongas `service_role` ni secretos de pago en el frontend.

## Subir a GitHub
Crea un repositorio vacío y ejecuta:
```bash
git init
git add .
git commit -m "Inicio de Mi Negocio PRO"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
git push -u origin main
```

## Siguientes etapas
1. Autenticación Supabase.
2. Guardado y sincronización de movimientos en la nube.
3. Límites del plan gratis y permisos PRO validados en servidor.
4. Integración de pagos compatible con Nicaragua y Google Play.
5. Exportación PDF.
6. Empaquetado Android con Capacitor.
