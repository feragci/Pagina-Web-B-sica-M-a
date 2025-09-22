# Dragon Ball Z Website ⚡

Una página web dedicada al universo de Dragon Ball Z con contenido multimedia, información detallada de personajes y navegación interactiva.

## 📋 Descripción

Este proyecto es una página web estática desarrollada con HTML5 y CSS3 que presenta información completa sobre Dragon Ball Z. Incluye secciones sobre la historia, personajes principales, villanos icónicos, y contenido multimedia como videos, audios y una tabla informativa de transformaciones.

## ✨ Características Principales

- **🎨 Fondo Personalizado** - Imagen de fondo con transparencia ajustable
- **📌 Header Sticky** - Logo de Dragon Ball Z siempre visible
- **🧭 Índice Navegable** - Enlaces internos y externos organizados
- **🎬 Contenido Multimedia** - Videos de YouTube, audio y video local
- **📊 Tabla de Datos** - Información de personajes y transformaciones
- **🖼️ Galería de Personajes** - Imágenes circulares con información
- **📖 Glosario Interactivo** - Definiciones detalladas
- **🎯 Navegación Suave** - Enlaces de ancla para mejor UX

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica con elementos multimedia
- **CSS3** - Estilos avanzados con pseudo-elementos
- **Elementos Multimedia**:
  - `<video>` con controles nativos
  - `<audio>` integrado
  - `<iframe>` para YouTube
- **Navegación** - Anclas internas y enlaces externos

## 📁 Estructura del Proyecto

```
├── PaginaWeb HTML/
│   ├── Pagina Web MIA de Clase.html     # Página principal
│   ├── Pagina Web MIA de Clase CSS.css  # Hoja de estilos
│   ├── pagina 2 de HTML.html           # Página secundaria
│   │
│   └── Imagenes/                       # Recursos multimedia
       ├── bolasimg.png                 # Fondo de pantalla
       ├── Dragon_Ball_Z_logo.svg.png   # Logo principal
       ├── goku-dragon-ball-guru.jpg    # Imagen de Goku
       ├── 1366_2000.jpeg              # Imagen de Vegeta
       ├── dfm75yk-piccolo.jpg          # Imagen de Piccolo
       ├── Kamehameha voz original.mp3  # Audio Kamehameha
       └── DRAGON BALL Sparking.mp4     # Video trailer
```

## 🎯 Secciones de la Web

### 1. **Header con Logo Sticky**
```html
<div id="imagencabecera">
    <img src="Dragon_Ball_Z_logo.svg.png" width="500px"/>
</div>
```

### 2. **Índice Navegable**
- Historia de Dragon Ball
- Sagas Principales (Saiyanos, Freezer, Cell, Buu)
- Personajes Principales
- Villanos Icónicos
- Series y Adaptaciones

### 3. **Contenido Multimedia**
- **Video de YouTube** embebido sobre la historia
- **Audio del Kamehameha** original en español
- **Video local** del trailer de Sparking Zero

### 4. **Información de Personajes**
- Goku con fondo azul/naranja
- Vegeta con fondo dorado/azul
- Piccolo con fondo verde

### 5. **Elementos Informativos**
- **Glosario** con definiciones
- **Lista jerárquica** de personajes
- **Tabla de transformaciones**

## 🚀 Instalación y Uso

### Requisitos
- Navegador web moderno
- Archivos multimedia locales
- Conexión a internet (para YouTube)

### Instalación
```bash
# Descargar todos los archivos manteniendo la estructura
# Asegurar que las rutas de imágenes sean correctas

# Abrir directamente en navegador
open Pagina\ Web\ MIA\ de\ Clase.html

# O usando servidor local
python -m http.server 8000
```

## 🎨 Características de Diseño

### Fondo con Transparencia
```css
body::before {
    content: "";
    position: fixed;
    background-image: url(Imagenes/bolasimg.png);
    background-size: cover;
    opacity: 0.8;
    z-index: -1;
}
```

### Header Sticky
```css
#imagencabecera {
    position: sticky;
    top: 30px;
    z-index: 1;
}
```

### Imágenes Circulares
```css
.fotos {
    border-radius: 100px;
    border: solid black 2px;
}
```

### Paleta de Colores
- **Azul** (`blue`) - Secciones principales
- **Naranja** (`rgb(231, 134, 69)`) - Contenido secundario
- **Dorado** (`gold`) - Vegeta
- **Verde** (`rgb(36, 77, 36)`) - Piccolo
- **Naranja-Rojo** (`orangered`) - Goku

## 📊 Contenido Destacado

### Tabla de Transformaciones
| Personaje | Transformación | Saga |
|-----------|----------------|------|
| Goku | Ultra Instinto | Torneo del Poder |
| Vegeta | Super Saiyan Blue | Resurrección de Freezer |
| Gohan | Místico | Majin Buu |

### Glosario Incluido
- **Goku** - Protagonista Saiyan
- **Super Saiyan** - Transformación legendaria
- **Esferas del Dragón** - Objetos mágicos

### Enlaces Externos
- [Wiki de Dragon Ball](https://dragonball.fandom.com/es/wiki/)
- [Página oficial](https://es.dragon-ball-official.com/)
- Videos y contenido multimedia

## 🎬 Elementos Multimedia

### Video de YouTube Embebido
```html
<iframe width="500" height="285" 
        src="https://www.youtube.com/embed/Obh0h85SicE">
</iframe>
```

### Audio Local
```html
<audio src="Imagenes/Kamehameha voz original latino.mp3" controls>
</audio>
```

### Video Local con Controles
```html
<video controls width="500" height="315" muted>
    <source src="Imagenes/DRAGON BALL Sparking.mp4">
</video>
```

## 🔧 Personalización

### Cambiar Fondo
```css
body::before {
    background-image: url(nueva-imagen.png);
    opacity: 0.6; /* Ajustar transparencia */
}
```

### Añadir Nuevos Personajes
```html
<div id="fondo[personaje]1">
    <div id="fondo[personaje]2">
        <h2>Nombre</h2>
        <img class="fotos" src="imagen.jpg" width="200">
        <p>Descripción del personaje</p>
    </div>
</div>
```

### Personalizar Colores
```css
#fondo[personaje]1 {
    background-color: [color-principal];
    padding: 10px;
    margin: 10px;
}

#fondo[personaje]2 {
    background-color: [color-secundario];
    padding: 10px;
    margin: 10px;
}
```

## 🌐 Navegación y UX

### Enlaces de Ancla
```html
<a href="#Agradecimientos">Agradecimientos ㊝</a>
<a href="#TituloPrincipal">Vuelta al inicio</a>
```

### Enlaces Externos con Target
```html
<a href="https://dragonball.fandom.com/es/wiki/Son_Goku" 
   target="_blank">Son Goku</a>
```

## 📱 Consideraciones Responsive

### Elementos Fijos
- **Position sticky** para header
- **Z-index** para superposiciones
- **Margin auto** para centrado

### Mejoras Sugeridas
```css
@media (max-width: 768px) {
    #imagencabecera img {
        width: 100%;
        max-width: 300px;
    }
    
    .fotos {
        width: 150px;
    }
    
    table {
        width: 100%;
        font-size: 12px;
    }
}
```

## 🎯 Funcionalidades Únicas

### Lista Jerárquica
```html
<ul>
    <li>Saiyan</li>
    <ul>
        <li>Goku</li>
        <li>Vegeta</li>
        <li>Broly</li>
    </ul>
</ul>
```

### Glosario con Definiciones
```html
<dl>
    <dt><u>Goku</u></dt>
    <dd>El protagonista principal, un Saiyan...</dd>
</dl>
```

### Tabla con Colspan
```html
<foot>
    <tr>
        <th colspan="2">Mejores Guerreros</th>
        <td>Universo 7</td>
    </tr>
</foot>
```

## 🚀 Mejoras Futuras

### Funcionalidades Propuestas
- **JavaScript interactivo** para animaciones
- **Galería modal** para imágenes
- **Reproductor de música** continua
- **Quiz interactivo** sobre Dragon Ball
- **Timeline de sagas** animado

### Optimizaciones Técnicas
- **Lazy loading** para multimedia
- **WebP/AVIF** para imágenes optimizadas
- **Service Worker** para cache offline
- **CSS Grid** para layouts avanzados

## 📄 Archivos Incluidos

1. **HTML Principal** - Contenido completo de la web
2. **CSS Personalizado** - Estilos únicos con colores temáticos
3. **Página Secundaria** - Enlace externo a información oficial
4. **Assets Multimedia** - Imágenes, videos y audios

## 🤝 Créditos y Agradecimientos

> "Muchas gracias a mi profesor Germán"

### Referencias Utilizadas
- **Akira Toriyama** - Creador de Dragon Ball
- **Dragon Ball Wiki** - Información detallada
- **BANDAI NAMCO** - Trailers y contenido oficial

## 📄 Licencia

Este proyecto es de uso educativo y respeta los derechos de autor de Dragon Ball Z.

---

**Desarrollado con el poder de un Super Saiyan** ⚡💛

*¡El poder se encuentra en el interior!* 🐉
