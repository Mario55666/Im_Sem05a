# Readme - Veridicción · Actividad Semiótica de la Imagen

## 📋 Descripción general

Aplicación web educativa interactiva diseñada para la asignatura **Semiótica de la Imagen** (UTP, Semana 5). Permite a los estudiantes analizar el afiche publicitario de **Tropicana** aplicando el **Cuadro de la Veridicción** de Algirdas Julien Greimas, con el objetivo de develar la retórica visual del *healthwashing* (lavado de salud) en productos ultraprocesados.

---

## 🎯 Objetivo pedagógico

> Analizar la retórica visual de un anuncio donde el producto *parece saludable pero no lo es*, identificando las relaciones lógicas entre lo que la imagen muestra y lo que el producto realmente es mediante el Cuadro de la Veridicción.

---

## 🧠 Marco teórico

El **Cuadro de la Veridicción** (Greimas) articula cuatro categorías semióticas a partir de dos ejes:

| Categoría | Eje «Ser» | Eje «Parecer» | Definición aplicada |
|-----------|-----------|---------------|---------------------|
| **Verdad** | ✅ Es | ✅ Parece | Coincidencia entre realidad y apariencia |
| **Mentira** | ❌ No es | ✅ Parece | Apariencia engañosa (caso del afiche) |
| **Secreto** | ✅ Es | ❌ No parece | Realidad oculta deliberadamente |
| **Falsedad** | ❌ No es | ❌ No parece | Coincidencia en la negación |

---

## 🧩 Estructura de la actividad

La actividad consta de **10 pantallas progresivas**:

| Pantalla | Contenido | Tipo de respuesta |
|----------|-----------|-------------------|
| 01 | Registro del equipo | Texto (nombres) |
| 02 | Observación visual inicial | Texto abierto (≥40 caracteres) |
| 03 | Eje del **Parecer** | Selección múltiple (Mentira) |
| 04 | Eje del **Ser** | Selección múltiple (Mentira) |
| 05 | Análisis de la paleta cromática | Selección múltiple |
| 06 | Figura aspiracional del consumidor | Selección múltiple |
| 07 | Veredicto semiótico | Selección múltiple (Eufemismo visual) |
| 08 | Análisis crítico (omisiones + público) | Texto abierto |
| 09 | Reflexión grupal sobre rediseño ético | Texto abierto |
| 10 | Síntesis ética final | Texto abierto |

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|------------|-----|
| HTML5 | Estructura semántica |
| CSS3 | Diseño responsive, animaciones, modo impresión |
| JavaScript (Vanilla) | Estado de la aplicación, navegación, validaciones, generación de resúmenes |
| PWA (manifest.webmanifest) | Instalación como aplicación |
| Fonts Google (Fraunces, DM Sans, JetBrains Mono) | Tipografía editorial y técnica |

---

## ✨ Características principales

- ✅ **Progreso visual** con barra e indicadores de pantalla
- ✅ **Validación de respuestas** con retroalimentación inmediata
- ✅ **Cuadro interactivo de la Veridicción** (mini-cuadros explicativos en cada pregunta)
- ✅ **Hotspots interactivos** sobre la imagen con tooltips explicativos
- ✅ **Modal de ampliación** de imagen
- ✅ **Resumen final** con todas las respuestas del equipo
- ✅ **Exportación** a TXT / CSV y compatibilidad con impresión PDF
- ✅ **PWA ready** (instalable como aplicación)

---

## 📁 Estructura del proyecto

```
veridiccion-activity/
├── index.html          # Aplicación principal (todo en un solo archivo)
├── manifest.webmanifest # Configuración PWA
├── README.md           # Este archivo
└── [iconos]            # (opcional, puede estar embebido como data-uri)
```

> ⚠️ La imagen del afiche está embebida como `data:image/jpeg;base64,...` en el HTML, por lo que el proyecto es completamente autónomo.

---

## 🚀 Instalación y uso

### Local (sin servidor)
```bash
# Clonar o descargar el repositorio
cd veridiccion-activity

# Abrir index.html en cualquier navegador moderno
```

### Con servidor local (recomendado para PWA)
```bash
# Usando Python 3
python -m http.server 8000

# Usando Node.js (http-server)
npx http-server -p 8000

# Luego acceder a http://localhost:8000
```

---

## 📱 PWA

La aplicación es instalable como aplicación de escritorio o móvil:

- **Manifest**: `manifest.webmanifest`
- **Icono**: Generado como SVG data-uri para autosuficiencia
- **Offline**: El archivo se abre sin conexión si ya está cacheado (navegador moderno)

---

## 🖨️ Impresión / PDF

Al imprimir (Ctrl+P / Cmd+P):
- Se ocultan automáticamente: navegación, botones, hotspots, tooltips
- Se muestra exclusivamente el **resumen final** con todas las respuestas
- Formato optimizado para papel A4

---

## 🎨 Créditos

| Rol | Nombre |
|-----|--------|
| **Docente** | Mg. Mario Quiroz |
| **Curso** | Semiótica de la Imagen |
| **Institución** | Universidad Tecnológica del Perú (UTP) |
| **Año** | 2026 - Semana 5 |

---

## 📄 Licencia

Material educativo de uso académico. Libre para fines pedagógicos.