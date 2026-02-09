# 🚨 SOLUCIÓN RÁPIDA - Error "Página no encontrada"

## ✅ Pasos para arreglar tu proyecto en Netlify:

### Opción 1: Re-subir con todos los archivos (MÁS FÁCIL)

1. **Descarga TODOS estos archivos:**
   - index.html (NUEVO - archivo principal)
   - intellisoft-app.html
   - manifest.json
   - service-worker.js
   - _redirects (NUEVO - configuración)

2. **Elimina el sitio actual en Netlify:**
   - Ve a tu proyecto en Netlify
   - Site settings → General → Scroll abajo
   - "Delete this site"

3. **Vuelve a subir:**
   - Ve a https://app.netlify.com/drop
   - Arrastra los 5 archivos juntos
   - ¡Listo!

---

### Opción 2: Agregar archivos faltantes (SI YA TIENES EL SITIO)

1. **Ve a tu proyecto en Netlify**
2. **Haz clic en "Deploys"**
3. **Arrastra los nuevos archivos:**
   - index.html (actualizado)
   - _redirects (nuevo)

4. **Espera 30 segundos** y recarga la página

---

### Opción 3: Usar GitHub (RECOMENDADO PARA LARGO PLAZO)

1. **Crea repositorio en GitHub:**
   - Ve a https://github.com/new
   - Nombre: `intellisoft-app`
   - Haz clic en "Create repository"

2. **Sube los 5 archivos:**
   - Haz clic en "uploading an existing file"
   - Arrastra todos los archivos
   - "Commit changes"

3. **Conecta con Netlify:**
   - En Netlify: "Add new site" → "Import from Git"
   - Conecta GitHub
   - Selecciona tu repositorio
   - "Deploy"

**Ventaja:** Cada vez que actualices en GitHub, Netlify se actualiza automáticamente.

---

## 📱 ¿Por qué el error?

El error "Página no encontrada" sucede porque:
- Netlify no sabe qué archivo mostrar primero
- El archivo `_redirects` le dice a Netlify cómo manejar las rutas
- El `index.html` es el archivo de entrada principal

---

## ✅ ¿Cómo saber si funcionó?

Cuando funcione verás:
- La pantalla morada con el logo de Intellisoft 🚀
- El formulario para crear proyectos
- Las estadísticas arriba

---

## 🆘 Si sigue sin funcionar:

**Prueba con Vercel (más simple):**

1. Ve a https://vercel.com
2. Sign up con Google/GitHub
3. "New Project"
4. Arrastra los 5 archivos
5. "Deploy"
6. ¡Listo! URL instantánea

Vercel es más tolerante con la configuración y funciona de inmediato.

---

## 📞 Necesitas los archivos actualizados

Descarga estos 5 archivos que te acabo de generar:
1. ✅ index.html (actualizado)
2. ✅ intellisoft-app.html
3. ✅ manifest.json
4. ✅ service-worker.js
5. ✅ _redirects (nuevo)

¡Con estos archivos funcionará perfecto! 🎉
