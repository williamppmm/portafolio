# Portafolio · William Pérez Muñoz

Portafolio personal desarrollado con HTML, CSS y JavaScript, sin dependencias de ejecución ni proceso de compilación. Incluye proyectos con filtros, fondo de líneas animadas en canvas, figuras geométricas y una barra animada de tecnologías.

## Estructura
- `index.html`: contenido
- `styles.css`: diseño adaptable, estilos y animaciones CSS
- `portfolio.js`: filtros, navegación lateral y control de animaciones
- `assets/`: logo vectorial, retrato e imagen para compartir en redes
- `William_Perez_Munoz.vcf`: tarjeta de contacto descargable
- `.gitignore`: exclusiones de archivos temporales y dependencias locales

## Ver en local
Abre `index.html` en el navegador o sirve la carpeta con `npx serve`.

## Registrar y subir cambios
El repositorio ya está inicializado. Para registrar cambios y subir la rama `main`:

```bash
git status
git add <archivos-modificados>
git commit -m "Describe el cambio realizado"
git push origin main
```

## Ajustes rápidos
- Densidad de líneas: `DENSITY` en `portfolio.js`
- Colores: variables en `:root` de `styles.css`
- Barra de tecnologías: lista `.marquee` en `index.html` y estilos en `styles.css`.
- Datos de contacto: sección de contacto en `index.html` y tarjeta `William_Perez_Munoz.vcf`.

## Accesibilidad y movimiento
- Respeta `prefers-reduced-motion` para desactivar las animaciones.
- El botón de pausa controla el fondo, las figuras, los anillos y la barra de tecnologías.
- Las animaciones se pausan cuando la pestaña deja de estar visible.
- Incluye un enlace para saltar al contenido y avisos de resultados al filtrar proyectos.
