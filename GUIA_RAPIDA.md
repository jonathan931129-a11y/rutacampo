# Puesta en marcha de RutaCampo (GitHub + APK + Supabase)

1. **GitHub:** Crea un repositorio nuevo llamado `rutacampo` y sube todo el contenido de este ZIP (incluyendo la carpeta oculta `.github/workflows/build-apk.yml`).
2. **GitHub Pages (app web instalable):** Ve a *Settings → Pages*, elige rama `main` y carpeta `/ (root)`. Abre la URL `https://TU-USUARIO.github.io/rutacampo/` en Android.
3. **Descargar APK compilado:** Ve a la pestaña *Actions → Compilar APK Android (RutaCampo)*, entra al último run exitoso y descarga el artifact **`rutacampo-apk`** (contiene `app-debug.apk`).
4. **Supabase (sincronización en tiempo real):**
   - Crea tu cuenta y un proyecto gratuito en https://supabase.com.
   - Abre *SQL Editor*, pega el contenido de `supabase/schema.sql` y pulsa *Run*.
   - Copia `Project URL` y `anon public key` desde *Project Settings → API* en `supabase/config.js` para conectar la lectura/escritura en vivo.
