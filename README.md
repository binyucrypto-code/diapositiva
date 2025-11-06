# Presentación: El Texto Instructivo

Presentación HTML interactiva sobre el texto instructivo con 8 páginas.

## Características

- 8 páginas con contenido educativo
- Colores pasteles atractivos
- Navegación con botones y teclado (flechas ← →)
- Diseño responsive
- Fuentes personalizadas de Google Fonts

## Ver localmente

Abre el archivo `index.html` en tu navegador web.

## Deploy en Netlify

### Opción 1: Drag & Drop (Más fácil)

1. Ve a [Netlify](https://app.netlify.com/)
2. Crea una cuenta o inicia sesión
3. Arrastra toda la carpeta `diapositiva` a la zona de "Drop"
4. ¡Listo! Tu sitio estará publicado

### Opción 2: Con Git

1. Inicializa un repositorio git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Sube tu código a GitHub/GitLab/Bitbucket

3. En Netlify:
   - Click en "New site from Git"
   - Conecta tu repositorio
   - Deploy automático

### Opción 3: Netlify CLI

1. Instala Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Desde esta carpeta ejecuta:
   ```bash
   netlify deploy
   ```

3. Para deploy a producción:
   ```bash
   netlify deploy --prod
   ```

## Archivos

- `index.html` - Presentación principal
- `netlify.toml` - Configuración de Netlify
- `README.md` - Este archivo

## Navegación

- **Botones**: Usa los botones "Anterior" y "Siguiente"
- **Teclado**: Usa las flechas ← → para navegar
- **Contador**: Esquina superior derecha muestra página actual

---

Creado con HTML, CSS y JavaScript
