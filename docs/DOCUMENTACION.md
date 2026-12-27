# HTML Components — Documentación completa (Getting Started → Problemas y soluciones)

> Manual de autoservicio para usar el catálogo de referencia **HTML Components**, buscar etiquetas HTML5, copiar snippets y resolver problemas sin soporte externo.

- **Sitio web (Vercel):** <https://html-components-a.vercel.app/>
- **Página de ayuda interactiva:** <https://html-components-a.vercel.app/ayuda.html>
- **Repositorio:** <https://github.com/Lott-Campuzano/HTML-components>

---

## 1. Descripción y arquitectura

**HTML Components** reúne los elementos y atributos de HTML5 organizados por categoría con buscador en tiempo real y modales de ejemplo.

```text
HTML-components/
├── index.html          # Catálogo principal con búsqueda y modales Bootstrap
├── ayuda.html          # Centro de ayuda offline-safe (autoservicio)
├── estilos.css         # Estilos de tarjetas, insignia HTML5 y ayuda (.hc-help-*)
├── help.js             # Filtro progresivo de ayuda.html
├── icon.svg            # Insignia HTML5
└── docs/
    └── DOCUMENTACION.md# Este manual completo
```

---

## 2. Getting Started (Inicio rápido)

### Requisitos

- Navegador moderno (Chrome, Firefox, Edge, Safari).
- Sin build ni instalación de paquetes.

### Ejecutar localmente

```bash
# 1. Clonar el repositorio
git clone https://github.com/Lott-Campuzano/HTML-components.git
cd HTML-components

# 2. Servir localmente
python3 -m http.server 4173
```

Abre `http://localhost:4173/index.html` o `http://localhost:4173/ayuda.html`.

---

## 3. Guía de uso rápido

1. **Buscar etiqueta:** escribe el nombre de un elemento (ej. `header`, `form`, `dialog`, `table`) en la barra superior y pulsa `Enter` o **Buscar**.
2. **Restaurar lista:** borra el texto del buscador para volver a mostrar todos los botones.
3. **Ver ejemplo:** haz clic en cualquier etiqueta para abrir su modal con descripción, atributos y snippet HTML listo para copiar.

---

## 4. Problemas comunes y soluciones (sin necesidad de soporte)

### 1. Los modales de etiquetas no abren en `index.html`
- **Causa:** Sin acceso a internet o extensión bloqueadora que impide cargar Bootstrap JS desde CDN.
- **Solución:** Comprueba conexión a internet y recarga la página; verifica `F12 → Console` por errores de red.

### 2. Después de buscar, los demás botones no vuelven a aparecer
- **Causa:** Queda texto residual (ej. un espacio) en el campo `#searchInput`.
- **Solución:** Selecciona y borra completamente el contenido del buscador (`Ctrl+A` → `Supr`) para disparar el reinicio automático.

### 3. El snippet copiado no se renderiza igual en mi proyecto
- **Causa:** Faltan estilos base o cierre de etiquetas padre (`<table>`, `<form>`, `<select>`).
- **Solución:** Asegura que tu documento inicie con `<!DOCTYPE html>` y valida que todas las etiquetas de apertura tengan su cierre correspondiente.

### 4. El aspecto de `index.html` cambia sin conexión
- **Causa:** `index.html` usa Bootstrap 5 por CDN; `ayuda.html` incluye estilos propios en `estilos.css` para mantenerse legible incluso offline.
- **Solución:** Con conexión, recarga `index.html` para cargar el stylesheet completo de Bootstrap.

### Checklist de autodiagnóstico (5 pasos)
1. ¿Abriste el sitio desde `http://localhost:4173` o `https://html-components-a.vercel.app/`?
2. ¿Tienes conexión para cargar Bootstrap 5 en `index.html`?
3. ¿Vaciaste por completo el buscador si un elemento parece oculto?
4. ¿Validaste que tu documento destino use `<!DOCTYPE html>`?
5. ¿Revisaste `F12 → Console` por bloqueos de CDN o scripts?

---

## 5. Contacto oficial (únicos medios)

| Canal | Enlace / Dirección | Qué incluir |
| --- | --- | --- |
| **GitHub Issue** | <https://github.com/Lott-Campuzano/HTML-components/issues/new> | Etiqueta HTML afectada, navegador y descripción del error o mejora |
| **Correo electrónico** | [lott-campuzano@proton.me](mailto:lott-campuzano@proton.me) | Asunto `[HTML-components] ...` |

---

Hecho con <3 por [Lott Campuzano](https://lott-campuzano.vercel.app/)
