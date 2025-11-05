# Metalúrgica en General - Portafolio de Trabajos

Sitio web interactivo que muestra los trabajos realizados en metalúrgica y estructuras metálicas por **Vicente Toledo**.

## Características

- **Carrusel de imágenes responsivo**: Visualiza 5 trabajos destacados en un carrusel elegante y funcional
- **Navegación intuitiva**: Botones de flechas izquierda y derecha para navegar entre imágenes
- **Indicadores visuales**: Puntos interactivos en la parte inferior para saltar a cualquier imagen
- **Navegación por teclado**: Usa las flechas del teclado (← →) para cambiar de imagen
- **Diseño moderno**: Interfaz oscura y profesional con colores dorados que destacan
- **Totalmente responsivo**: Se adapta perfectamente a dispositivos móviles, tablets y escritorio

## Estructura del Proyecto

```
metalurgica-portfolio/
├── index.html          # Archivo principal con HTML, CSS y JavaScript
├── images/             # Carpeta con las 5 imágenes del carrusel
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   └── 5.png
└── README.md           # Este archivo
```

## Cómo usar

### Localmente

1. Descarga o clona este repositorio
2. Abre el archivo `index.html` en tu navegador web
3. ¡Disfruta del carrusel!

### En GitHub Pages

1. Sube este repositorio a GitHub
2. Ve a **Settings** → **Pages**
3. Selecciona la rama `main` como fuente
4. Tu sitio estará disponible en `https://tu-usuario.github.io/metalurgica-portfolio/`

## Controles

| Control | Acción |
|---------|--------|
| Botón izquierdo (←) | Imagen anterior |
| Botón derecho (→) | Imagen siguiente |
| Puntos indicadores | Ir a una imagen específica |
| Flechas del teclado | Navegar con ← y → |

## Personalización

### Cambiar colores

Edita el archivo `index.html` y busca la sección `<style>`. Modifica estos valores:

- `#b8860b` - Color dorado (títulos y acentos)
- `#ffffff` - Color blanco (texto principal)
- `#1a1a1a` - Color gris oscuro (fondo)

### Agregar más imágenes

1. Coloca las nuevas imágenes en la carpeta `images/`
2. Abre `index.html` y busca la sección `<!-- carousel-item -->`
3. Añade un nuevo bloque:

```html
<div class="carousel-item">
    <img src="images/6.png" alt="Descripción del trabajo">
</div>
```

4. Agrega un nuevo indicador:

```html
<span class="indicator" data-index="5"></span>
```

5. Actualiza la variable `totalItems` en el JavaScript:

```javascript
const totalItems = 6; // Cambiar según la cantidad de imágenes
```

## Requisitos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Conexión a internet (para servir desde GitHub Pages)

## Compatibilidad

- ✅ Chrome/Chromium
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Dispositivos móviles (iOS y Android)

## Licencia

Este proyecto es de uso personal para mostrar trabajos de metalúrgica.

## Contacto

**Vicente Toledo**  
Especialista en trabajos de metalúrgica y estructuras metálicas

---

*Creado con HTML5, CSS3 y JavaScript vanilla*
