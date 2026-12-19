# Universo Marvel compartido

Web en español con películas y series, grafo único de personajes, buscador de fichas, guía de maratón y clasificaciones separadas para Ariadna y Carolina.

## 1. Configurar Firebase

1. Entra en https://console.firebase.google.com/ y crea un proyecto.
2. En **Authentication → Sign-in method**, activa **Correo electrónico/contraseña**.
3. En **Authentication → Users**, crea estos dos usuarios:
   - `ariadnacarraleroblanco@gmail.com`
   - `cllandrescrespo@gmail.com`
4. Asigna a cada cuenta una contraseña privada. No uses una contraseña compartida ni publiques contraseñas en archivos de la web.
5. En **Firestore Database**, crea una base de datos en modo producción.
6. En la configuración del proyecto, registra una aplicación web y copia la configuración que Firebase proporciona.
7. Pega esos valores en `firebase-config.js`, sustituyendo los textos `PEGA_AQUI...` y `TU-PROYECTO`.
8. En Firebase → Firestore → Rules, publica el contenido de `firestore.rules`.

Las reglas solo permiten leer y escribir el documento compartido a las dos direcciones autorizadas. No cambies esas reglas por `allow read, write: if true`.

## 2. Publicar la web para que podáis entrar las dos

La web es estática y puede alojarse en GitHub Pages:

1. Crea un repositorio nuevo en GitHub.
2. Sube **todos** los archivos de esta carpeta (`index.html`, `firebase-config.js`, `firestore.rules`, `README.md` y `.nojekyll`).
3. En GitHub, abre **Settings → Pages**.
4. En *Build and deployment*, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
5. Guarda. GitHub mostrará una dirección parecida a `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
6. En Firebase Authentication → Settings → Authorized domains, añade el dominio `TU-USUARIO.github.io`.
7. Comparte esa dirección con Ariadna. Las dos entráis con vuestro correo y la contraseña privada configurada para cada cuenta.

## 3. Qué se sincroniza

- Películas y series marcadas como vistas y por repasar: compartidas.
- Valoraciones: separadas por cuenta.
- Ranking de Ariadna y ranking de Carolina: independientes.
- La sincronización se realiza mediante un documento de Firestore en tiempo real.

Sin iniciar sesión, la web funciona en modo local en ese navegador; esos cambios no se comparten.

## 4. Contenido Marvel

Se han añadido **Spider-Man: Brand New Day** y **Vengadores: Doomsday**. Las fichas de estas películas distinguen los datos confirmados de los detalles de argumento que todavía no conviene inventar. La base se puede ampliar editando `index.html`.

Proyecto de aficionados, sin relación con Marvel, Disney o Sony.
