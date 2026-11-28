# Dulces: tu libreta como APK

Cómo sacar el APK sin instalar nada en tu compu:

1. Crea una cuenta en github.com (gratis) y un repositorio nuevo, por ejemplo "libreta-dulces".
2. Sube todo el contenido de esta carpeta al repositorio (botón "Add file" > "Upload files"). Asegúrate de que se suba también la carpeta .github.
3. Entra a la pestaña "Actions". En unos 5 minutos termina de compilar.
4. Abre la ejecución terminada, baja a "Artifacts" y descarga "dulces-apk". Dentro viene app-debug.apk.
5. Pásalo a tu celular e instálalo (te va a pedir permitir "instalar apps de origen desconocido").

Notas:
- Tus deudas se guardan en el celular (localStorage), no en la nube.
- Las tipografías vienen de Google Fonts, así que se ven bien con internet; sin internet usa otras parecidas.
- Para cambiar precios o productos, edita www/index.html (lista PRODUCTOS) y vuelve a subirlo.

Si prefieres Android Studio: npm install, npx cap add android, npx cap sync, npx cap open android.
