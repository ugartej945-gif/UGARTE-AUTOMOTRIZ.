# UGARTE AUTOMOTRIZ

Proyecto web creado con Next.js, React y TypeScript.

## Cómo abrirlo en Visual Studio Code

1. Descomprime `UGARTE-AUTOMOTRIZ.zip`.
2. Abre Visual Studio Code.
3. Selecciona **Archivo > Abrir carpeta** y elige `UGARTE-AUTOMOTRIZ`.
4. Abre la terminal integrada (**Terminal > Nueva terminal**).
5. Ejecuta:

```bash
npm install
npm run dev
```

6. Abre en el navegador: http://localhost:3000

## Compilar para producción

```bash
npm run build
npm run start
```

## Acceso al administrador

- Usuario: `Tomas24`
- Contraseña: `toreto`

El panel permite consultar las ventas, registrar pagos de créditos, descargar el reporte CSV, imprimirlo o guardarlo como PDF. También puedes escribir el correo del jefe para preparar un mensaje con el resumen de ventas.

**Importante:** este acceso es de demostración para la presentación del proyecto. Las credenciales están en el código del navegador y no deben usarse como seguridad real. Las ventas se guardan en `localStorage` del navegador; no se comparten entre equipos y pueden perderse al borrar los datos del navegador. Para un negocio real se debe conectar una base de datos y autenticar al administrador desde el servidor.

## Música (Bandoleros / El Bandolero)

El proyecto ya tiene preparado el reproductor. Para que suene, coloca un archivo de audio que tengas derecho a utilizar dentro de `public/audio/` con este nombre exacto: `el-bandolero.mp3`. Después pulsa **Entrar con música**. No se incluye la canción porque tiene derechos de autor.

Las fotografías de vehículos de demostración se cargan desde enlaces externos; se necesita conexión a Internet para verlas.

---

## Música de entrada (El Bandolero)

1. Copia tu archivo de audio a `public/audio/` y nómbralo exactamente `el-bandolero.mp3`.
2. Al abrir la página aparece la pantalla de bienvenida; al pulsar **Entrar con música** suena la canción (los navegadores no permiten reproducir audio sin un clic).
3. Con el botón flotante ♪ se pausa o reanuda.

Si el archivo no existe, el botón de música no se muestra y el sitio funciona igual.

## Subir a GitHub desde la terminal de VS Code

Primero crea un repositorio **vacío** en https://github.com/new (por ejemplo `ugarte-automotriz`), sin README. Luego, en la terminal de VS Code, dentro de la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Ugarte Automotriz - version inicial"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/ugarte-automotriz.git
git push -u origin main
```

Si Git te pide identificarte la primera vez:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
```

Para subir cambios posteriores:

```bash
git add .
git commit -m "Describe el cambio"
git push
```

## Publicar en Vercel

**Opción A (recomendada, con GitHub):** entra a https://vercel.com, inicia sesión con GitHub, pulsa **Add New → Project**, elige el repositorio `ugarte-automotriz` y **Deploy**. Vercel detecta Next.js solo. Cada `git push` vuelve a publicar automáticamente.

**Opción B (desde la terminal de VS Code):**

```bash
npm install -g vercel
vercel login
vercel
vercel --prod
```

## Colección Rápidos y Furiosos

Los autos están en `src/app/page.tsx` (ids 9 al 18). Las fotos vienen de Wikimedia Commons y necesitan Internet.
